# Função: funcao_log_alteracao_notcab_cnf

**Objetivo:**  
Registrar em log alterações ou exclusões do campo `notcab_cnf` na tabela `nota_cab`, armazenando ID da nota, data da ocorrência, valor anterior da CNF e ação (UPDATE ou DELETE).

---

## 1. Descrição Completa

Esta função de auditoria dispara sempre que ocorre um UPDATE modificando `notcab_cnf` ou um DELETE na tabela `nota_cab`. Caso o valor antigo de `notcab_cnf` não seja nulo, insere um registro em `nota_chave_nfe_log` com os seguintes campos:

- `notlogchv_id_nota_cab`: ID da nota fiscal.
- `notlogchv_data_oco`: Timestamp da ocorrência.
- `notlogchv_cnf`: Valor anterior da CNF.
- `notlogchv_acao`: Operação executada (TG_OP).

---

## 2. Detalhamento do Funcionamento

1. Trigger dispara **após** UPDATE ou DELETE em `nota_cab`.  
2. **UPDATE**: se `NEW.notcab_cnf` ≠ `OLD.notcab_cnf` e `OLD.notcab_cnf` não é nulo, grava log.  
3. **DELETE**: se `OLD.notcab_cnf` não é nulo, grava log.  
4. Insere no log os valores definidos acima.  

---

## 3. Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION public.funcao_log_alteracao_notcab_cnf()
  RETURNS trigger AS $$
BEGIN
  -- 29/04/2025 - Cezar
  IF TG_OP = 'UPDATE'
     AND NEW.notcab_cnf IS DISTINCT FROM OLD.notcab_cnf
     AND OLD.notcab_cnf IS NOT NULL THEN
    INSERT INTO public.nota_chave_nfe_log (
      notlogchv_id_nota_cab,
      notlogchv_data_oco,
      notlogchv_cnf,
      notlogchv_acao
    ) VALUES (
      NEW.id,
      CURRENT_TIMESTAMP,
      OLD.notcab_cnf,
      TG_OP
    );
  END IF;
  IF TG_OP = 'DELETE'
     AND OLD.notcab_cnf IS NOT NULL THEN
    INSERT INTO public.nota_chave_nfe_log (
      notlogchv_id_nota_cab,
      notlogchv_data_oco,
      notlogchv_cnf,
      notlogchv_acao
    ) VALUES (
      OLD.id,
      CURRENT_TIMESTAMP,
      OLD.notcab_cnf,
      TG_OP
    );
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 4. Triggers Vinculadas

- **Nome:** `trigger_log_alteracao_notcab_cnf`  
  **Tabela:** `nota_cab`  
  **Momento:** AFTER  
  **Evento:** UPDATE, DELETE  
  **Criação:**
  ```sql
  CREATE TRIGGER trigger_log_alteracao_notcab_cnf
  AFTER UPDATE OR DELETE ON nota_cab
  FOR EACH ROW
  EXECUTE FUNCTION public.funcao_log_alteracao_notcab_cnf();
  ```

---

## 5. Roteiro de Testes

1. **Teste UPDATE**  
   ```sql
   UPDATE nota_cab SET notcab_cnf = '000123' WHERE id = 1;
   ```  
   Verificar inserção em `nota_chave_nfe_log` com `notlogchv_id_nota_cab = 1`.

2. **Teste DELETE**  
   ```sql
   DELETE FROM nota_cab WHERE id = 2;
   ```  
   Verificar log para `notlogchv_id_nota_cab = 2`.

### Testes Unitários Automáticos

```plpgsql
DO $$
BEGIN
  -- Teste de update
  UPDATE nota_cab SET notcab_cnf = 'ABC123' WHERE id = 1;
  RAISE NOTICE 'Registros de log após UPDATE: %',
    (SELECT COUNT(*) FROM nota_chave_nfe_log WHERE notlogchv_id_nota_cab = 1);
  -- Teste de delete
  DELETE FROM nota_cab WHERE id = 1;
  RAISE NOTICE 'Registros de log após DELETE: %',
    (SELECT COUNT(*) FROM nota_chave_nfe_log WHERE notlogchv_id_nota_cab = 1);
END;
$$;
```

---

## Rollback Automático para Trigger

```sql
DROP TRIGGER IF EXISTS trigger_log_alteracao_notcab_cnf ON nota_cab;
```

---

## Metadados

- **Função:** funcao_log_alteracao_notcab_cnf  
- **Versão:** 1.0  
- **Status:** crítica ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)  
- **Última revisão:** 08/05/2025 18:00  
