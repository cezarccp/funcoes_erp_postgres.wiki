# 📘 Função `funcao_gerar_chave_nfe()`

> Gera a chave de acesso da NFe automaticamente ao inserir ou atualizar registros na tabela `nota_cab`.

---

## ✅ Regras de execução

A função só será executada se:

- Os seguintes campos NÃO forem nulos:
  - `notcab_mod`, `notcab_dhemi`, `notcab_tpemis`, `notcab_serie`, `notcab_nnf`
- O campo `notcab_cnf` estiver **vazio** (chave ainda não gerada)
- O modelo da nota (`notcab_mod`) for `55` ou `65`
- A nota **não estiver cancelada** (`notcab_dt_cancelamento` inválida ou nula)
- A nota **ainda não tiver sido transmitida** (`notcab_nprot` e `notcab_dhrecbto` nulos)
- O tipo de emissão (`notcab_tpemis`) for válido (`1` a `9`)
- No caso de `UPDATE`, algum dos campos relevantes tenha sido alterado

---

## 📦 Campos utilizados

| Campo `nota_cab`        | Finalidade                            |
|-------------------------|----------------------------------------|
| `notcab_mod`            | Modelo da nota                         |
| `notcab_dhemi`          | Data/hora de emissão                   |
| `notcab_tpemis`         | Tipo de emissão                        |
| `notcab_serie`          | Série da nota                          |
| `notcab_nnf`            | Número da nota                         |
| `notcab_id_empresa`     | Para obter CNPJ e UF da empresa        |
| `notcab_dt_cancelamento`, `notcab_nprot`, `notcab_dhrecbto` | Validações da nota |

---
## 🧠 Lógica da função

1. Valida os campos obrigatórios
2. Verifica se a chave já existe (`notcab_cnf`)
3. Bloqueia geração se não houver alterações no `UPDATE`
4. Consulta o CNPJ e UF da empresa
5. Busca o código IBGE (`cUF`) da UF na tabela `trib_icms`
6. Gera:
   - Ano/Mês (AAMM)
   - Número da nota com `LPAD` (9 dígitos)
   - Código numérico aleatório (8 dígitos)
7. Chama a função `funcao_montar_chave_nfe(...)`
8. Salva a chave gerada no campo `notcab_cnf`

---


## 🔍 Corpo da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_gerar_chave_nfe()
RETURNS trigger AS
$$
DECLARE
    v_chave_nfe TEXT;
    v_cnpj TEXT;
    v_uf TEXT;
    v_cuf TEXT;
    v_ano_mes TEXT;
    v_numero TEXT;
    v_codigo_numerico TEXT;
BEGIN
    IF (
        TG_OP IN ('INSERT', 'UPDATE') AND (
            NEW.notcab_mod IS NULL OR
            NEW.notcab_dhemi IS NULL OR
            NEW.notcab_tpemis IS NULL OR
            NEW.notcab_serie IS NULL OR
            NEW.notcab_nnf IS NULL 
        )
    ) THEN
        RAISE NOTICE 'Campos obrigatórios não preenchidos. Geração de chave NFe cancelada para ID %', NEW.id;
        RETURN NEW;
    END IF;

    IF NEW.notcab_cnf IS NOT NULL THEN
        RAISE NOTICE 'Chave já foi gerada anteriormente não sendo possível gerar nova chave. Geração de chave NFe cancelada para ID %', NEW.id;
        RETURN NEW;
    END IF;

    IF TG_OP = 'UPDATE' AND
       NEW.notcab_mod = OLD.notcab_mod AND
       NEW.notcab_dt_cancelamento IS NOT DISTINCT FROM OLD.notcab_dt_cancelamento AND
       NEW.notcab_dhemi IS NOT DISTINCT FROM OLD.notcab_dhemi AND
       NEW.notcab_nprot IS NOT DISTINCT FROM OLD.notcab_nprot AND
       NEW.notcab_tpemis = OLD.notcab_tpemis AND
       NEW.notcab_serie = OLD.notcab_serie AND
       NEW.notcab_nnf = OLD.notcab_nnf AND
       NEW.notcab_dhrecbto IS NOT DISTINCT FROM OLD.notcab_dhrecbto THEN

        RAISE NOTICE 'Nenhuma informação relevante alterada. Chave NFe não será recalculada para ID %', NEW.id;
        RETURN NEW;
    END IF;

    IF NEW.notcab_mod NOT IN ('55', '65') THEN
        RAISE NOTICE 'Modelo de NFe inválido para geração de chave: %', NEW.notcab_mod
        USING HINT = 'São aceitos somente os modelos 55 (NFe) e 65 (NFCe)';
        RETURN NEW;
    END IF;

    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento > DATE '0001-01-01' THEN
        RAISE NOTICE 'Nota ID % cancelada, chave não será gerada.', NEW.id
        USING HINT = 'Não é possível gerar chave se a nota fiscal estiver cancelada';
        RETURN NEW;
    END IF;

    IF NEW.notcab_dhemi IS NULL OR NEW.notcab_dhemi <= DATE '0001-01-02' THEN
        RAISE NOTICE 'Data de emissão inválida para nota ID %, chave não será gerada.', NEW.id
        USING HINT = 'Documento precisa ser emitido primeiro para depois gerar a chave';
        RETURN NEW;
    END IF;

    IF NEW.notcab_nprot IS NOT NULL OR NEW.notcab_dhrecbto IS NOT NULL THEN
        RAISE NOTICE 'Nota ID % já transmitida, chave não será alterada.', NEW.id
        USING HINT = 'Nota já foi enviada a SEFAZ, confira o numero de protocolo e a data do recibo';
        RETURN NEW;
    END IF;

    IF NEW.notcab_tpemis IS NULL OR NEW.notcab_tpemis NOT IN ('1','2','3','4','5','6','7','8','9') THEN
        RAISE EXCEPTION 'Tipo de emissão inválido: %, deve estar entre 1 e 9 conforme padrão SEFAZ', NEW.notcab_tpemis
        USING HINT = 'Valores válidos: 1-Normal até 9-Contingência NFCe';
    END IF;

    SELECT emp_cnpj, emp_uf INTO v_cnpj, v_uf
    FROM public.empresa
    WHERE id = NEW.notcab_id_empresa;

    IF v_cnpj IS NULL OR v_uf IS NULL THEN
        RAISE EXCEPTION 'Empresa inválida ou incompleta: CNPJ ou UF não encontrados (ID: %)', NEW.notcab_id_empresa;
    END IF;

    SELECT icms_codigo_ibge::text INTO v_cuf
    FROM public.trib_icms
    WHERE icms_uf = v_uf;

    IF v_cuf IS NULL THEN
        RAISE EXCEPTION 'UF % da empresa não encontrada na tabela trib_icms para obter cUF', v_uf;
    END IF;

    v_ano_mes := TO_CHAR(NEW.notcab_dhemi, 'YYMM');
    v_numero := LPAD(NEW.notcab_nnf::TEXT, 9, '0');
    -- 10. Gerar código numérico aleatório de 8 dígitos se modelo 55 e fixo 00000001 se 65
    IF NEW.notcab_mod = '55' THEN
        v_codigo_numerico := LPAD((FLOOR(random() * 100000000))::TEXT, 8, '0');
       ELSE
        v_codigo_numerico := '00000001';
    END IF;

    v_chave_nfe := public.funcao_montar_chave_nfe(
        v_cuf,
        v_ano_mes,
        v_cnpj,
        NEW.notcab_mod,
        NEW.notcab_serie,
        v_numero,
        NEW.notcab_tpemis,
        v_codigo_numerico
    );

    NEW.notcab_cnf := v_chave_nfe;

    RAISE NOTICE 'Chave NFe gerada com sucesso para ID %: %', NEW.id, v_chave_nfe;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## 🧪 Exemplo de trigger

```sql
CREATE TRIGGER trg_gerar_chave_nfe
BEFORE INSERT OR UPDATE ON public.nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_gerar_chave_nfe();
```
## 🛠️ Dependência

Essa função depende da `public.funcao_montar_chave_nfe(...)` já existente no sistema, que realiza a montagem da chave segundo o layout oficial da SEFAZ.

---

## 📦 Armazenamento

A chave NFe gerada é salva no campo:

```sql
nota_cab.notcab_cnf
```

Esse campo deve ser `varchar(44)` ou maior para armazenar a chave completa.

---
---

📅 **Última atualização:** 21/04/2025  
👨‍💻 **Autor:** Cezar  
🐘 **Compatível com PostgreSQL 12 a 14**
