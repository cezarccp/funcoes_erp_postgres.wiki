
# 📄 Função: funcao_gerar_chave_nfe

**Objetivo:** Gerar a chave de acesso para documentos fiscais eletrônicos (NFe/NFCe), assegurando que todas as validações fiscais obrigatórias estejam atendidas antes da geração.

---

## 🎯 Regras de Negócio

- ❌ Modelos válidos: apenas 55 (NFe) ou 65 (NFCe).
- ❌ Não gerar chave se nota estiver cancelada, com protocolo ou data de recebimento preenchidos.
- ❌ Exige campos obrigatórios: `mod`, `tpemis`, `serie`, `nnf`, `dhemi`.
- ❌ Verifica duplicidade: chave já gerada ou sem alterações relevantes não permite nova geração.
- ✅ Código numérico aleatório para modelo 55, fixo para modelo 65.
- ✅ Consulta UF e CNPJ da empresa vinculada.

---

## 🧠 Detalhamento do Funcionamento

1. Valida se a operação é INSERT ou UPDATE.
2. Impede a geração da chave se algum campo obrigatório estiver nulo.
3. Evita reprocessamento se os dados relevantes não tiverem mudado.
4. Ignora modelos diferentes de 55 ou 65, emitindo `RAISE NOTICE`.
5. Verifica se a nota foi cancelada ou já transmitida.
6. Consulta o CNPJ e UF da empresa (`public.empresa`).
7. Consulta o código IBGE da UF (`public.trib_icms`).
8. Extrai o ano e mês da data de emissão.
9. Formata número da nota e gera código numérico conforme o modelo.
10. Chama `funcao_montar_chave_nfe` para obter a chave.
11. Atualiza o campo `notcab_cnf` com a chave gerada.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_gerar_chave_nfe()
RETURNS trigger AS $BODY$
DECLARE
    v_chave_nfe TEXT;
    v_cnpj TEXT;
    v_uf TEXT;
    v_cuf TEXT;
    v_ano_mes TEXT;
    v_numero TEXT;
    v_codigo_numerico TEXT;
BEGIN
    IF TG_OP IN ('INSERT', 'UPDATE') then 
        if NEW.notcab_mod IS NULL then 
            RAISE EXCEPTION 'Informe um dos modelos de documento válidos: 55 (NFe) ou 65 (NFCe)';
            return new;
        end if; 
        IF (NEW.notcab_tpemis IS NULL OR NEW.notcab_tpemis NOT IN ('1','2','3','4','5','6','7','8','9')) and NEW.notcab_dhemi IS not NULL  THEN
            RAISE EXCEPTION 'Tipo de emissão inválido: %, deve estar entre 1 e 9 conforme padrão SEFAZ', NEW.notcab_tpemis
            USING HINT = 'Valores válidos: 1-Normal, 2-FS, 3-SCAN, 4-DPEC, 5-FSDA, 6-SVC-AN, 7-SVC-RS, 8-offline NFCe, 9-contingência NFCe';
            return new;
        end if; 
        if NEW.notcab_serie IS NULL then 
            RAISE EXCEPTION 'Informe o número de série para o documento';
            return new;
        end if; 
        if NEW.notcab_nnf IS NULL then 
            RAISE EXCEPTION 'Informe o número do documento';
            return new;
        end if; 
        if NEW.notcab_dhemi IS NULL then 
            RAISE NOTICE 'Informe a data de emissão do documento';
            return new;
        end if; 
    END IF;
    IF  NEW.notcab_cnf IS NOT NULL THEN
        RAISE EXCEPTION 'Chave já foi gerada anteriormente não sendo possível gerar nova chave. Geração de chave NFe cancelada para ID %', NEW.id;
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
        RAISE EXCEPTION 'Nota ID % cancelada, chave não será gerada.', NEW.id
        USING HINT = 'Não é possível gerar chave se a nota fiscal estiver cancelada';
        RETURN NEW;
    END IF;

    IF NEW.notcab_dhemi IS NULL OR NEW.notcab_dhemi <= DATE '0001-01-02' THEN
        RAISE EXCEPTION 'Data de emissão inválida para nota ID %, chave não será gerada.', NEW.id
        USING HINT = 'Documento precisa ser emitido primeiro para depois gerar a chave';
        RETURN NEW;
    END IF;

    IF NEW.notcab_nprot IS NOT NULL OR NEW.notcab_dhrecbto IS NOT NULL THEN
        RAISE EXCEPTION 'Nota ID % já transmitida, chave não será alterada.', NEW.id
        USING HINT = 'Nota já foi enviada a SEFAZ, confira o numero de protocolo e a data do recibo';
        RETURN NEW;
    END IF;

    IF NEW.notcab_tpemis IS NULL OR NEW.notcab_tpemis NOT IN ('1','2','3','4','5','6','7','8','9') THEN
        RAISE EXCEPTION 'Tipo de emissão inválido: %, deve estar entre 1 e 9 conforme padrão SEFAZ', NEW.notcab_tpemis
        USING HINT = 'Valores válidos: 1-Normal, 2-FS, 3-SCAN, 4-DPEC, 5-FSDA, 6-SVC-AN, 7-SVC-RS, 8-offline NFCe, 9-contingência NFCe';
    END IF;

    SELECT emp_cnpj, emp_uf
      INTO v_cnpj, v_uf
      FROM public.empresa
     WHERE id = NEW.notcab_id_empresa;

    IF v_cnpj IS NULL OR v_uf IS NULL THEN
        RAISE EXCEPTION 'Empresa inválida ou incompleta: CNPJ ou UF não encontrados (ID: %)', NEW.notcab_id_empresa;
    END IF;

    SELECT icms_codigo_ibge::text
      INTO v_cuf
      FROM public.trib_icms
     WHERE icms_uf = v_uf;

    IF v_cuf IS NULL THEN
        RAISE EXCEPTION 'UF % da empresa não encontrada na tabela trib_icms para obter cUF', v_uf;
    END IF;

    v_ano_mes := TO_CHAR(NEW.notcab_dhemi, 'YYMM');
    v_numero := LPAD(NEW.notcab_nnf::TEXT, 9, '0');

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
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧩 Trigger Associada (exemplo)

```sql
CREATE TRIGGER gerar_chave_nfe
BEFORE INSERT OR UPDATE ON nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_gerar_chave_nfe();
```

- **Nome:** gerar_chave_nfe
- **Tabela:** nota_cab
- **Momento:** BEFORE
- **Evento:** INSERT, UPDATE

---

## 🧪 Roteiro de Testes

| Condição Testada | Ação Esperada | Exemplo SQL |
|------------------|----------------|--------------|
| Modelo inválido | RAISE NOTICE | `INSERT INTO nota_cab (notcab_mod) VALUES ('01');` |
| Chave já existe | RAISE EXCEPTION | `UPDATE nota_cab SET notcab_cnf = '...' WHERE id = 1;` |
| Nota cancelada | RAISE EXCEPTION | `INSERT INTO nota_cab (notcab_dt_cancelamento) VALUES (CURRENT_DATE);` |
| Dados obrigatórios ausentes | RAISE EXCEPTION | `INSERT INTO nota_cab (notcab_mod, notcab_serie) VALUES ('55', NULL);` |

---

## 🧪 Testes Unitários com RAISE NOTICE

```plpgsql
DO $$
BEGIN
  BEGIN
    INSERT INTO nota_cab (notcab_mod, notcab_tpemis, notcab_serie, notcab_nnf, notcab_dhemi)
    VALUES ('55', '1', '1', 123456789, CURRENT_DATE);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste geração: %', SQLERRM;
  END;
END; $$;
```

---

## 🔁 Código de Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS gerar_chave_nfe ON nota_cab;
```

---

## 🗂 Metadados

- **Função:** funcao_gerar_chave_nfe
- **Versão:** 1.0
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)
- **Última revisão:** 02/05/2025

---

## 🔎 Index

Esta função será adicionada no `index_com_busca.html` sob o grupo: `Geração de Documentos`, em ordem alfabética.

---
