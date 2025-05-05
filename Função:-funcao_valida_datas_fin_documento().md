<!-- Markdown: documentacao_funcao_valida_datas_fin_documento.md -->
# 📄 Função: funcao_valida_datas_fin_documento

**Versão:** 1.0  
**Data/Hora da Geração:** 05/05/2025 17:30  
**Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)

## 1. Descrição Completa
Esta função PL/pgSQL valida a coerência temporal das diversas datas do documento financeiro na tabela `fin_documento`, garantindo integridade em processos de emissão, vencimento, pagamento, cancelamento, entrega, cobranças, conciliação, contabilização, renegociação, autorização de pagamento e repasse. Seu uso prático assegura relatórios consistentes e evita inconsistências em auditorias.

## 2. Detalhamento do Funcionamento
1. Trigger **BEFORE INSERT OR UPDATE** dispara a função.  
2. Valida que `findoc_dt_emissao` não ultrapasse `current_date`.  
3. Se presente, verifica que `findoc_dt_emissao` ≤ `findoc_dt_vencimento`.  
4. Se `findoc_dt_pagamento` informado, assegura: ≥ `findoc_dt_emissao` e ≤ `current_date`.  
5. Se `findoc_dt_cancelamento` informado, valida: ≥ `findoc_dt_emissao`, não coexistir com pagamento ou entrega de mercadoria, e não superar `current_date`.  
6. Para os campos `findoc_dt_envio_cobranca`, `findoc_dt_conciliacao`, `findoc_dt_contabilizado`, `findoc_dt_renegociacao`, `findoc_dt_autorizacao_pgto`, `findoc_dt_entrega_mercadoria` e `findoc_dt_repasse`, valida que não ocorram antes da emissão.  
7. Em cada violação, emite `RAISE EXCEPTION` com mensagem dinâmica e dica (`USING HINT`).

## 3. Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_datas_fin_documento()
RETURNS trigger AS $BODY$
BEGIN
  -- Emissão deve ser no máximo hoje
  IF NEW.findoc_dt_emissao IS NOT NULL AND
     NEW.findoc_dt_emissao > current_date THEN
    RAISE EXCEPTION 'Data de Emissão (%) não pode ser no futuro!', NEW.findoc_dt_emissao
      USING HINT = 'Verifique se o campo data de emissão (findoc_dt_emissao) está correta. A data não pode ultrapassar a data atual.';
  END IF;

  -- Emissão antes ou igual ao vencimento
  IF NEW.findoc_dt_emissao IS NOT NULL AND
     NEW.findoc_dt_vencimento IS NOT NULL AND
     NEW.findoc_dt_emissao > NEW.findoc_dt_vencimento THEN
    RAISE EXCEPTION 'Data de Emissão (%) não pode ser maior que a Data de Vencimento (%)!',
      NEW.findoc_dt_emissao, NEW.findoc_dt_vencimento
      USING HINT = 'Verifique emissão e vencimento. A emissão deve ocorrer antes ou no mesmo dia do vencimento.';
  END IF;

  -- Pagamento não antes da emissão
  IF NEW.findoc_dt_pagamento IS NOT NULL AND
     NEW.findoc_dt_pagamento < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Pagamento (%) não pode ser anterior à Emissão (%)!',
      NEW.findoc_dt_pagamento, NEW.findoc_dt_emissao
      USING HINT = 'Pagamento deve ocorrer no dia da emissão ou depois.';
  END IF;

  -- Pagamento não futuro
  IF NEW.findoc_dt_pagamento IS NOT NULL AND
     NEW.findoc_dt_pagamento > current_date THEN
    RAISE EXCEPTION 'Data de Pagamento (%) não pode ser no futuro!', NEW.findoc_dt_pagamento
      USING HINT = 'Pagamento não pode ser maior que a data atual.';
  END IF;

  -- Cancelamento não anterior à emissão
  IF NEW.findoc_dt_cancelamento IS NOT NULL AND
     NEW.findoc_dt_cancelamento < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Cancelamento (%) não pode ser anterior à Emissão (%)!',
      NEW.findoc_dt_cancelamento, NEW.findoc_dt_emissao
      USING HINT = 'Cancelamento deve ocorrer no dia da emissão ou depois.';
  END IF;

  -- Cancelamento não após pagamento
  IF NEW.findoc_dt_cancelamento IS NOT NULL AND
     NEW.findoc_dt_pagamento IS NOT NULL THEN
    RAISE EXCEPTION 'Documento já foi pago em %, não pode ser cancelado!', NEW.findoc_dt_pagamento
      USING HINT = 'Cancele o pagamento antes de cancelar o documento.';
  END IF;

  -- Cancelamento não após entrega
  IF NEW.findoc_dt_cancelamento IS NOT NULL AND
     NEW.findoc_dt_entrega_mercadoria IS NOT NULL THEN
    RAISE EXCEPTION 'Mercadoria entregue em %, não pode cancelar documento!', NEW.findoc_dt_entrega_mercadoria
      USING HINT = 'Cancele a data de entrega antes de cancelar o documento.';
  END IF;

  -- Outras datas não podem ser anteriores à emissão
  IF NEW.findoc_dt_envio_cobranca IS NOT NULL AND
     NEW.findoc_dt_envio_cobranca < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Envio para Cobrança (%) não pode ser anterior à Emissão (%)!',
      NEW.findoc_dt_envio_cobranca, NEW.findoc_dt_emissao;
  END IF;

  IF NEW.findoc_dt_conciliacao IS NOT NULL AND
     NEW.findoc_dt_conciliacao < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Conciliação (%) não pode ser anterior à Emissão (%)!',
      NEW.findoc_dt_conciliacao, NEW.findoc_dt_emissao;
  END IF;

  IF NEW.findoc_dt_contabilizado IS NOT NULL AND
     NEW.findoc_dt_contabilizado < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Contabilização (%) não pode ser anterior à Emissão (%)!',
      NEW.findoc_dt_contabilizado, NEW.findoc_dt_emissao;
  END IF;

  IF NEW.findoc_dt_renegociacao IS NOT NULL AND
     NEW.findoc_dt_renegociacao < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Renegociação (%) não pode ser anterior à Emissão (%)!', NEW.findoc_dt_renegociacao, NEW.findoc_dt_emissao;
  END IF;

  IF NEW.findoc_dt_autorizacao_pgto IS NOT NULL AND
     NEW.findoc_dt_autorizacao_pgto < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Autorização de Pagamento (%) não pode ser anterior à Emissão (%)!', NEW.findoc_dt_autorizacao_pgto, NEW.findoc_dt_emissao;
  END IF;

  IF NEW.findoc_dt_entrega_mercadoria IS NOT NULL AND
     NEW.findoc_dt_entrega_mercadoria < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Entrega da Mercadoria (%) não pode ser anterior à Emissão (%)!', NEW.findoc_dt_entrega_mercadoria, NEW.findoc_dt_emissao;
  END IF;

  IF NEW.findoc_dt_repasse IS NOT NULL AND
     NEW.findoc_dt_repasse < NEW.findoc_dt_emissao THEN
    RAISE EXCEPTION 'Data de Repasse (%) não pode ser anterior à Emissão (%)!', NEW.findoc_dt_repasse, NEW.findoc_dt_emissao;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

## 4. Triggers Vinculadas
```sql
CREATE TRIGGER trg_valida_datas_fin_documento
BEFORE INSERT OR UPDATE ON fin_documento
FOR EACH ROW EXECUTE FUNCTION public.funcao_valida_datas_fin_documento();
```

## 5. Roteiro de Testes
1. **Emissão futura**
```sql
INSERT INTO fin_documento(findoc_dt_emissao)
VALUES (CURRENT_DATE + INTERVAL '1 day');
```
2. **Emissão > Vencimento**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_vencimento)
VALUES (CURRENT_DATE + INTERVAL '2 day', CURRENT_DATE + INTERVAL '1 day');
```
3. **Pagamento antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_pagamento)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
4. **Pagamento futuro**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_pagamento)
VALUES (CURRENT_DATE, CURRENT_DATE + INTERVAL '1 day');
```
5. **Cancelamento antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_cancelamento)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
6. **Cancelamento com pagamento existente**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_pagamento, findoc_dt_cancelamento)
VALUES (CURRENT_DATE, CURRENT_DATE, CURRENT_DATE);
```
7. **Cancelamento com entrega existente**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_entrega_mercadoria, findoc_dt_cancelamento)
VALUES (CURRENT_DATE, CURRENT_DATE, CURRENT_DATE);
```
8. **Envio cobrança antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_envio_cobranca)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
9. **Conciliação antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_conciliacao)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
10. **Contabilização antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_contabilizado)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
11. **Renegociação antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_renegociacao)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
12. **Autorização pgto antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_autorizacao_pgto)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
13. **Entrega mercadoria antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_entrega_mercadoria)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```
14. **Repasse antes da emissão**
```sql
INSERT INTO fin_documento(findoc_dt_emissao, findoc_dt_repasse)
VALUES (CURRENT_DATE, CURRENT_DATE - INTERVAL '1 day');
```

## 6. Testes Unitários Automáticos
```plpgsql
DO $$
BEGIN
  -- Teste Emissão Futura
  BEGIN
    INSERT INTO fin_documento(findoc_dt_emissao)
      VALUES (CURRENT_DATE + INTERVAL '1 day');
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste Emissão Futura: %', SQLERRM;
  END;
  -- (Demais testes conforme roteiro acima)
END;
$$;
```

## 7. Rollback Automático para Trigger
```sql
DROP TRIGGER IF EXISTS trg_valida_datas_fin_documento ON fin_documento;
DROP FUNCTION IF EXISTS public.funcao_valida_datas_fin_documento();
```

## 8. Nome dos Arquivos
- `documentacao_funcao_valida_datas_fin_documento.md`
- `documentacao_funcao_valida_datas_fin_documento.html`


