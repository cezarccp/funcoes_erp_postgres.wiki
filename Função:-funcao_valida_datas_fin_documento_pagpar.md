<!-- Nome do arquivo: documentacao_funcao_funcao_valida_datas_fin_documento_pagpar.md -->

# Função: `funcao_valida_datas_fin_documento_pagpar`

![status-crítica](https://img.shields.io/badge/status-cr%C3%ADtica-red)

## 1. Descrição Completa
Esta função PL/pgSQL valida as datas inseridas na tabela `fin_documento_pagpar`, assegurando a coerência temporal entre:
- Data de pagamento (`finpag_dt_pagamento`)
- Data de contabilização (`finpag_dt_contabilizado`)
- Data de conciliação (`finpag_dt_conciliacao`)
- Data de emissão do documento original (`fin_documento.findoc_dt_emissao`)

Além disso, impede lançamentos parciais caso o documento já esteja totalmente pago.

## 2. Detalhamento do Funcionamento
1. **Regra 0**: Verifica se `finpag_dt_pagamento` não é nula; caso contrário, gera erro.
2. **Regra 1**: Se informada, garante que `finpag_dt_contabilizado >= finpag_dt_pagamento`.
3. **Regra 2**: Se informada, garante que `finpag_dt_conciliacao >= finpag_dt_pagamento`.
4. **Regra 3**: Garante que `finpag_dt_pagamento >= findoc_dt_emissao` do documento pai.
5. **Regra 4**: No **INSERT**, caso `findoc_dt_pagamento` já esteja preenchida (documento quitado), impede novo lançamento de parcela.

## 3. Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_datas_fin_documento_pagpar()
  RETURNS TRIGGER
  LANGUAGE plpgsql
AS $$
DECLARE
  v_dt_emissao   DATE;
  v_dt_pagamento DATE;
BEGIN
  -- 🚨 Regra 0: Data de pagamento é obrigatória!
  IF NEW.finpag_dt_pagamento IS NULL THEN
    RAISE EXCEPTION 'Data de pagamento não pode ser nula!';
  END IF;

  -- ✅ Regra 1: dt_contabilizado >= dt_pagamento
  IF NEW.finpag_dt_contabilizado IS NOT NULL
     AND NEW.finpag_dt_contabilizado < NEW.finpag_dt_pagamento THEN
    RAISE EXCEPTION
      'Data de contabilização (%) não pode ser menor que a data de pagamento (%)!',
      NEW.finpag_dt_contabilizado, NEW.finpag_dt_pagamento;
  END IF;

  -- ✅ Regra 2: dt_conciliacao >= dt_pagamento
  IF NEW.finpag_dt_conciliacao IS NOT NULL
     AND NEW.finpag_dt_conciliacao < NEW.finpag_dt_pagamento THEN
    RAISE EXCEPTION
      'Data de conciliação (%) não pode ser menor que a data de pagamento (%)!',
      NEW.finpag_dt_conciliacao, NEW.finpag_dt_pagamento;
  END IF;

  -- ✅ Regra 3: dt_pagamento >= dt_emissao do documento
  SELECT findoc_dt_emissao, findoc_dt_pagamento
    INTO v_dt_emissao, v_dt_pagamento
  FROM fin_documento
  WHERE id = NEW.finpag_id_fin_documento;

  IF v_dt_emissao IS NOT NULL
     AND NEW.finpag_dt_pagamento < v_dt_emissao THEN
    RAISE EXCEPTION
      'Data de pagamento (%) não pode ser menor que a data de emissão do documento (%)!',
      NEW.finpag_dt_pagamento, v_dt_emissao;
  END IF;

  -- ✅ Regra 4: não permitir parcelas se documento já quitado
  IF TG_OP = 'INSERT' AND v_dt_pagamento IS NOT NULL THEN
    RAISE EXCEPTION
      'Documento já está totalmente pago; não é possível lançar pagamentos parciais.';
  END IF;

  RETURN NEW;
END;
$$;
```

## 4. Triggers Vinculadas
```sql
CREATE TRIGGER valida_datas_fin_documento_pagpar
  BEFORE INSERT OR UPDATE
  ON fin_documento_pagpar
  FOR EACH ROW
  EXECUTE FUNCTION public.funcao_valida_datas_fin_documento_pagpar();
```

## 5. Roteiro de Testes
- **Teste 1 (Regra 0):**  
  ```sql
  INSERT INTO fin_documento_pagpar (finpag_id_fin_documento, finpag_dt_pagamento) 
    VALUES (1, NULL);
  -- Esperado: EXCEPTION 'Data de pagamento não pode ser nula!'
  ```
- **Teste 2 (Regra 1):**  
  ```sql
  INSERT INTO fin_documento_pagpar (…), finpag_dt_pagamento, finpag_dt_contabilizado) 
    VALUES (1, '2025-05-05', '2025-05-04');
  -- Esperado: EXCEPTION referente à contabilização anterior ao pagamento
  ```
- **Teste 3 (Regra 2):**  
  ```sql
  INSERT INTO fin_documento_pagpar (…, finpag_dt_pagamento, finpag_dt_conciliacao) 
    VALUES (1, '2025-05-05', '2025-05-04');
  -- Esperado: EXCEPTION referente à conciliação anterior ao pagamento
  ```
- **Teste 4 (Regra 3):**  
  ```sql
  -- Supondo que findoc_dt_emissao = '2025-05-06'
  INSERT INTO fin_documento_pagpar (…, finpag_dt_pagamento) 
    VALUES (1, '2025-05-05');
  -- Esperado: EXCEPTION referente à data de pagamento antes da emissão
  ```
- **Teste 5 (Regra 4):**  
  ```sql
  -- Supondo que findoc_dt_pagamento já está preenchido
  INSERT INTO fin_documento_pagpar (finpag_id_fin_documento, finpag_dt_pagamento) 
    VALUES (1, '2025-05-07');
  -- Esperado: EXCEPTION 'Documento já está totalmente pago...'
  ```

## 6. Testes Unitários Automáticos
```plpgsql
DO $$
BEGIN
  BEGIN
    INSERT INTO fin_documento_pagpar (finpag_id_fin_documento, finpag_dt_pagamento)
      VALUES (1, NULL);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste NULL: %', SQLERRM;
  END;

  BEGIN
    INSERT INTO fin_documento_pagpar (finpag_id_fin_documento, finpag_dt_pagamento, finpag_dt_contabilizado)
      VALUES (1, '2025-05-05', '2025-05-04');
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste contábil: %', SQLERRM;
  END;

  -- Adicione outros blocos conforme necessário
END;
$$;
```

## 7. Rollback Automático para Triggers
```sql
DROP TRIGGER IF EXISTS valida_datas_fin_documento_pagpar
  ON fin_documento_pagpar;
```

## 8. Exportação em PDF
- Layout idêntico ao HTML  
- **Arquivo:** `documentacao_funcao_funcao_valida_datas_fin_documento_pagpar.pdf`

## 9. Nome dos Arquivos
- **Markdown:** `documentacao_funcao_funcao_valida_datas_fin_documento_pagpar.md`
- **HTML:** `documentacao_funcao_funcao_valida_datas_fin_documento_pagpar.html`

## 10. Metadados
- **Função:** `funcao_valida_datas_fin_documento_pagpar`  
- **Versão:** 1.0  
- **Última revisão:** 05/05/2025 20:00  

## 11. Marcação de Status por Função
Função classificada como **Crítica** — não deve ser desativada nem modificada sem ampla validação.

## 12. Atualização do `index_com_busca.html`
Será inserida em **Validações de Dados**, em ordem alfabética, com link relativo:
```html
<li><a href="documentacao_funcao_funcao_valida_datas_fin_documento_pagpar.html">
  funcao_valida_datas_fin_documento_pagpar
</a></li>
```