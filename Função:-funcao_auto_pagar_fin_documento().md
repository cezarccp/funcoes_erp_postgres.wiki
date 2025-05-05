# funcao_auto_pagar_fin_documento

**Versão:** 1.0.0  
**Data:** 05/05/2025 19:30  
![Status: experimental](https://img.shields.io/badge/status-experimental-yellow)

## 1. Descrição Completa

A função `funcao_auto_pagar_fin_documento` tem como objetivo dar baixa automática na tabela `fin_documento` quando a soma dos valores pagos (`finpag_valor_pago`) for maior ou igual ao valor total do documento (`findoc_valor_documento`). Atualiza a coluna `findoc_dt_pagamento` com a data atual apenas uma vez, evitando sobrescrita caso já exista uma data.

## 2. Detalhamento do Funcionamento

1. Determina o `id` do documento pelo `NEW` ou `OLD`, conforme evento `TG_OP` (INSERT/UPDATE/DELETE).  
2. Calcula a soma de todos os pagamentos já registrados na `fin_documento_pagpar`.  
3. Obtém o valor total do documento na `fin_documento`.  
4. Se a soma de pagamentos for ≥ valor do documento, atualiza `findoc_dt_pagamento` para `CURRENT_DATE`, somente se ainda estiver `NULL`.  
5. (Opcional) Pode reverter a data caso a soma passe a ser menor, comentado no código-fonte.

## 3. Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION public.funcao_auto_pagar_fin_documento()
  RETURNS trigger
  LANGUAGE plpgsql
  VOLATILE
  COST 100
AS $$
DECLARE
  v_valor_pago    NUMERIC(12,2);
  v_doc_valor     NUMERIC(12,2);
  v_doc_id        INTEGER;
BEGIN
  IF TG_OP = 'DELETE' THEN
    v_doc_id := OLD.finpag_id_fin_documento;
  ELSE
    v_doc_id := NEW.finpag_id_fin_documento;
  END IF;

  SELECT COALESCE(SUM(finpag_valor_pago), 0)
    INTO v_valor_pago
  FROM fin_documento_pagpar
  WHERE finpag_id_fin_documento = v_doc_id;

  SELECT findoc_valor_documento
    INTO v_doc_valor
  FROM fin_documento
  WHERE id = v_doc_id;

  IF v_valor_pago >= v_doc_valor THEN
    UPDATE fin_documento
      SET findoc_dt_pagamento = CURRENT_DATE
    WHERE id = v_doc_id
      AND findoc_dt_pagamento IS NULL;
  ELSE
    UPDATE fin_documento
      SET findoc_dt_pagamento = NULL
    WHERE id = v_doc_id
      AND findoc_dt_pagamento IS NOT NULL;
  END IF;

  RETURN NEW;
END;
$$;
```