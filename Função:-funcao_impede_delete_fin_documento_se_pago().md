# funcao_impede_delete_fin_documento_se_pago

![status-crítica](https://img.shields.io/badge/status-crítica-red)

**Versão:** 1.0.0  
**Gerado em:** 05/05/2025 18:00  

## 1. Descrição Completa

A função PL/pgSQL `funcao_impede_delete_fin_documento_se_pago` atua como um gatilho (`trigger function`) para impedir a exclusão de registros na tabela `fin_documento` que já tenham sido pagos. Antes de realizar o `DELETE`, ela verifica se a coluna `findoc_dt_pagamento` do registro possui uma data de pagamento. Caso positivo, a função lança uma exceção, abortando a operação e garantindo a integridade dos dados financeiros.

## 2. Detalhamento do Funcionamento

1. Gatilho executado antes da operação `DELETE` em cada linha.  
2. Verifica se `OLD.findoc_dt_pagamento IS NOT NULL`.  
3. Se verdadeiro, dispara `RAISE EXCEPTION` com mensagem que inclui `OLD.id` e `OLD.findoc_dt_pagamento` e fornece dica de estorno.  
4. Se falso, retorna `OLD`, permitindo o `DELETE`.

## 3. Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION public.funcao_impede_delete_fin_documento_se_pago()
  RETURNS trigger AS
$BODY$
BEGIN
  IF OLD.findoc_dt_pagamento IS NOT NULL THEN
    RAISE EXCEPTION 'Documento ID % já foi pago em %, não pode ser deletado!',
      OLD.id, OLD.findoc_dt_pagamento
      USING HINT = 'Estorne ou remova o pagamento antes de excluir o documento.';
  END IF;
  RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

## 4. Triggers Vinculadas

- **Nome:** `trg_impede_delete_fin_documento_se_pago`  
- **Tabela:** `public.fin_documento`  
- **Evento:** `BEFORE DELETE`  

```sql
CREATE TRIGGER trg_impede_delete_fin_documento_se_pago
  BEFORE DELETE ON public.fin_documento
  FOR EACH ROW EXECUTE FUNCTION public.funcao_impede_delete_fin_documento_se_pago();
```

## 5. Roteiro de Testes

- **Documento não pago:** inserir registro sem data de pagamento; executar `DELETE` e verificar que é removido.  
- **Documento pago:** inserir registro com `CURRENT_DATE` em `findoc_dt_pagamento`; executar `DELETE` e verificar exceção.  
- **Exceção e dica:** confirmar mensagem de erro com ID, data e sugestão de estorno.

## 6. Testes Unitários Automáticos

```sql
DO $$
BEGIN
  -- Teste: documento não pago
  INSERT INTO public.fin_documento(id, findoc_dt_pagamento) VALUES (1, NULL);
  DELETE FROM public.fin_documento WHERE id = 1;
  RAISE NOTICE 'Teste 1 (não pago) passou.';
EXCEPTION WHEN OTHERS THEN
  RAISE NOTICE 'Teste 1 falhou: %', SQLERRM;
END $$;

DO $$
BEGIN
  -- Teste: documento pago
  INSERT INTO public.fin_documento(id, findoc_dt_pagamento) VALUES (2, CURRENT_DATE);
  DELETE FROM public.fin_documento WHERE id = 2;
  RAISE NOTICE 'Teste 2 falhou: exclusão permitida.';
EXCEPTION WHEN OTHERS THEN
  RAISE NOTICE 'Teste 2 (pago) passou: %', SQLERRM;
END $$;
```

## 7. Rollback Automático para Triggers

Como a exceção é lançada antes do `DELETE`, a operação é abortada e faz rollback apenas da tentativa de exclusão, mantendo o registro intacto.

---

**Arquivos gerados:**  
- `documentacao_funcao_impede_delete_fin_documento_se_pago.html`  
- `documentacao_funcao_impede_delete_fin_documento_se_pago.md`
