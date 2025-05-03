<!--
  Template versão 1.0.0
  Gerado em: 03/05/2025 14:00
-->
# funcao_finpag_valor_pago  
**Status:** 🟥 crítica  

## 1. Descrição Completa
Função trigger que garante o cálculo do campo `finpag_valor_pago` na tabela `fin_documento_pagpar`, somando os valores individuais de variação, dinheiro, cartão crédito, cartão débito, PIX, cheque e outros. Para operações DELETE, retorna o registro antigo sem alterações.

## 2. Detalhamento do Funcionamento
1. Se a operação for **DELETE**, retorna `OLD`.
2. Para **INSERT** ou **UPDATE**:
   - Calcula `NEW.finpag_valor_pago` como soma de:
     - `finpag_variacao`
     - `finpag_dinheiro`
     - `finpag_cart_credito`
     - `finpag_cart_debito`
     - `finpag_pix`
     - `finpag_cheque`
     - `finpag_outro`
   - Usa `COALESCE(..., 0)` para tratar `NULL`.
   - Retorna `NEW` atualizado.

## 3. Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_finpag_valor_pago()
  RETURNS pg_catalog.trigger AS $BODY$
BEGIN
  IF TG_OP = 'DELETE' THEN
    RETURN OLD;
  END IF;

  NEW.finpag_valor_pago :=
      COALESCE(NEW.finpag_variacao, 0) +
      COALESCE(NEW.finpag_dinheiro, 0) +
      COALESCE(NEW.finpag_cart_credito, 0) +
      COALESCE(NEW.finpag_cart_debito, 0) +
      COALESCE(NEW.finpag_pix, 0) +
      COALESCE(NEW.finpag_cheque, 0) +
      COALESCE(NEW.finpag_outro, 0);

  RETURN NEW;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;
```

## 4. Triggers Vinculadas
- **tg_funcao_finpag_valor_pago** – `BEFORE INSERT OR UPDATE OR DELETE` em `fin_documento_pagpar`

## 5. Roteiro de Testes
- Inserir registro com valores em todas as colunas e validar `finpag_valor_pago`.
- Atualizar indivíduo valor e verificar recalculo.
- Inserir com campos `NULL` e confirmar soma como zero.
- Excluir registro sem erros.

## 6. Testes Unitários Automáticos
```sql
-- Teste 1: Soma simples
DO $$DECLARE rec RECORD;BEGIN
  INSERT INTO fin_documento_pagpar (
    inativo, finpag_id_fin_documento,
    finpag_variacao, finpag_dinheiro,
    finpag_cart_credito, finpag_cart_debito,
    finpag_pix, finpag_cheque,
    finpag_outro
  ) VALUES (
    FALSE, 1,
    5, 10,
    15, 20,
    25, 30,
    35
  ) RETURNING * INTO rec;
  RAISE NOTICE 'Valor Pago Esperado: 140, Calculado: %', rec.finpag_valor_pago;
END;$$;

-- Teste 2: NULLs tratados como zero
DO $$DECLARE rec RECORD;BEGIN
  INSERT INTO fin_documento_pagpar (
    inativo, finpag_id_fin_documento,
    finpag_variacao, finpag_dinheiro
  ) VALUES (
    FALSE, 1,
    NULL, 50
  ) RETURNING * INTO rec;
  RAISE NOTICE 'Valor Pago Esperado: 50, Calculado: %', rec.finpag_valor_pago;
END;$$;
```

## 7. Rollback Automático para Triggers
Em caso de erro, a transação será abortada e revertida automaticamente pelo PostgreSQL.

## 8. Metadados
- **Nome:** funcao_finpag_valor_pago
- **Versão:** 1.0.0
- **Data/Hora:** 03/05/2025 14:00
- **Arquivos:**
  - documentacao_funcao_finpag_valor_pago.html
  - documentacao_funcao_finpag_valor_pago.md
