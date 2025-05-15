# 📄 Função: funcao_valida_valor_meta

**Objetivo:**  
Valida o campo `colabmet_valmeta`, garantindo que não seja nulo nem negativo; lança exceção caso contrário.

---

## 🎯 Regras de Negócio

- **NULL ou negativo:** Lança exceção `"O valor da meta não pode ser nulo ou negativo."`.  
- **Valor ≥ 0:** Permite a operação.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_valida_valor_meta()
  RETURNS trigger AS $BODY$
BEGIN
    -- Função trigger para validar se o valor da meta não é negativo
    -- Verifica se o valor é nulo ou negativo
    IF NEW.colabmet_valmeta IS NULL OR NEW.colabmet_valmeta < 0 THEN
        RAISE EXCEPTION 'O valor da meta não pode ser nulo ou negativo.';
    END IF;

    RETURN NEW; -- Retorna o novo registro para seguir com a operação
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;
```

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_valida_valor_meta
BEFORE INSERT OR UPDATE ON public.colaborador_meta
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_valor_meta();
```

---

## 🧪 Roteiro de Testes

| Cenário             | Ação Esperada                                     |
|---------------------|----------------------------------------------------|
| `colabmet_valmeta = NULL` | Exceção de valor nulo                          |
| `colabmet_valmeta = -5`   | Exceção de valor negativo                      |
| `colabmet_valmeta = 0`    | Inserção permitida                             |
| `colabmet_valmeta = 50`   | Inserção permitida                             |

---

## 🚀 Testes Unitários Automáticos

```sql
DO $$
BEGIN
    -- Teste NULL
    BEGIN
        INSERT INTO public.colaborador_meta(colabmet_valmeta) VALUES(NULL);
    EXCEPTION WHEN OTHERS THEN
        RAISE NOTICE 'Teste NULL: %', SQLERRM;
    END;
    -- Teste negativo
    BEGIN
        INSERT INTO public.colaborador_meta(colabmet_valmeta) VALUES(-5);
    EXCEPTION WHEN OTHERS THEN
        RAISE NOTICE 'Teste Negativo: %', SQLERRM;
    END;
    -- Teste válido
    BEGIN
        INSERT INTO public.colaborador_meta(colabmet_valmeta) VALUES(100);
        RAISE NOTICE 'Teste Válido: Sucesso';
    END;
END;
$$ LANGUAGE plpgsql;
```

---

## 🔁 Rollback Automático

```sql
DROP TRIGGER IF EXISTS trg_valida_valor_meta ON public.colaborador_meta;
DROP FUNCTION IF EXISTS public.funcao_valida_valor_meta();
```

---

## 🗂 Metadados

- **Função:** funcao_valida_valor_meta  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 15/05/2025 01:44  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
