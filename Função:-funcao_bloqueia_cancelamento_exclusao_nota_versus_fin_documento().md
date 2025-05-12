# 📄 Função: funcao_bloqueia_cancelamento_exclusao_nota_versus_fin_documento

**Objetivo:** Bloquear o cancelamento ou exclusão de registros na tabela `nota_cab` quando existir documento financeiro vinculado a local diferente de `CARTEIRA` ou quando já houver pagamento registrado.

---

## 🎯 Regras de Negócio

- 📌 Não permitir DELETE em `nota_cab` se existir `fin_documento` vinculado com `loccob_tipo_local` <> 'CARTEIRA'.
- 📌 Não permitir UPDATE de `notcab_dt_cancelamento` se existir `fin_documento` vinculado com `findoc_dt_pagamento` não nulo.
- ✅ Permitir operações se não existirem documentos financeiros vinculados.

---

## 🧠 Detalhamento do Funcionamento

1. Aciona-se antes de DELETE ou UPDATE na tabela `nota_cab`.
2. Verifica se `TG_OP` é 'DELETE' ou 'UPDATE' alterando `notcab_dt_cancelamento`.
3. Executa a 1ª checagem: busca em `fin_documento` e `loc_cobranca` registros com `loccob_tipo_local` diferente de 'CARTEIRA'.
4. Se encontrado, lança exceção e interrompe a operação.
5. Executa a 2ª checagem: busca em `fin_documento` registros com `findoc_dt_pagamento` preenchido.
6. Se encontrado, lança exceção e interrompe.
7. Retorna `OLD` em operações DELETE e `NEW` em UPDATE.

---

## ⚙️ Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION "public"."funcao_bloqueia_cancelamento_exclusao_nota_versus_fin_documento"()
  RETURNS "pg_catalog"."trigger" AS $BODY$
DECLARE
  v_existe_bloqueio BOOLEAN; -- Variável para armazenar se há impedimentos ao cancelamento/exclusão
BEGIN
  -- função para bloquear exclusão ou cancelamento quando:
  -- documento com protocolo
	-- documento financeiro pago ou em local de cobrança <> CARTEIRA 
  -- Caso op = DELETE, bloquear exclusão se tiver numero de protocolo da SEFAZ
  IF TG_OP = 'DELETE' AND OLD.notcab_nprot IS NOT NULL then
      RAISE EXCEPTION 
        'Documento fiscal já foi transmitido para a SEFAZ e posssui Protocolo número > %. Exclusão não permitida!', 
        OLD.notcab_nprot;
  END IF;

  -- Só faz sentido validar se for DELETE ou UPDATE com mudança no campo de cancelamento
  IF TG_OP = 'DELETE' OR 
     (TG_OP = 'UPDATE' AND 
      NEW.notcab_dt_cancelamento IS NOT NULL AND 
      OLD.notcab_dt_cancelamento IS DISTINCT FROM NEW.notcab_dt_cancelamento) THEN
    
    -- 1ª verificação: existe documento financeiro vinculado com local diferente de 'CARTEIRA'?
    SELECT EXISTS (
      SELECT 1
      FROM fin_documento fd
      JOIN loc_cobranca lc ON lc.id = fd.findoc_id_local_cobranca
      WHERE fd.findoc_id_notafiscal = OLD.id
        AND COALESCE(lc.loccob_tipo_local, '') <> 'CARTEIRA'
    ) INTO v_existe_bloqueio;

    IF v_existe_bloqueio THEN
      RAISE EXCEPTION 
        'Não é permitido cancelar ou excluir a nota fiscal % pois possui documento financeiro vinculado a local de cobrança diferente de CARTEIRA.', 
        OLD.id;
    END IF;

    -- 2ª verificação: existe documento financeiro com pagamento já registrado?
    SELECT EXISTS (
      SELECT 1
      FROM fin_documento
      WHERE findoc_id_notafiscal = OLD.id
        AND findoc_dt_pagamento IS NOT NULL
    ) INTO v_existe_bloqueio;

    IF v_existe_bloqueio THEN
      RAISE EXCEPTION 
        'Não é permitido cancelar ou excluir a nota fiscal % pois há documento pago vinculado no financeiro.', 
        OLD.id;
    END IF;

    -- 3ª verificação: existe documento financeiro com pagamento parcial registrado
    SELECT EXISTS (
      SELECT 1
      FROM fin_documento fd
      JOIN fin_documento_pagpar fdp ON fdp.finpag_id_fin_documento = fd.id
      WHERE fd.findoc_id_notafiscal = OLD.id
        AND COALESCE(fdp.finpag_valor_pago, 0) > 0
    ) INTO v_existe_bloqueio;

    IF v_existe_bloqueio THEN
      RAISE EXCEPTION 
        'Nota fiscal % possui pagamentos parciais registrados. Cancelamento ou exclusão bloqueada.',
        OLD.id;
    END IF;
  END IF;

  -- Corrigido: retorna OLD no DELETE e NEW no UPDATE
  IF TG_OP = 'DELETE' THEN
    RETURN OLD;
  ELSE
    RETURN NEW;
  END IF;

  RETURN NEW; -- Caso não haja impedimentos, segue o baile!
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100
``` 

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER bloqueia_cancelamento_exclusao_nota_versus_fin_documento
BEFORE UPDATE OR DELETE ON nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_bloqueia_cancelamento_exclusao_nota_versus_fin_documento();
```

---

## 🧪 Roteiro de Testes

| Condição                                        | SQL de Teste                                            | Resultado Esperado                                         |
|-------------------------------------------------|---------------------------------------------------------|------------------------------------------------------------|
| DELETE com `loccob_tipo_local` <> 'CARTEIRA'    | `DELETE FROM nota_cab WHERE id = /*ID_TESTE*/;`         | Exception: local de cobrança diferente de CARTEIRA.        |
| UPDATE de cancelamento com pagamento registrado | `UPDATE nota_cab SET notcab_dt_cancelamento = CURRENT_DATE WHERE id = /*ID_PAGO*/;` | Exception: pagamento registrado.        |
| DELETE sem financeiro vinculado                 | `DELETE FROM nota_cab WHERE id = /*ID_SEM_FIN*/;`       | Registro excluído com sucesso.                             |

---

## 🧪 Testes Unitários Automáticos (RAISE NOTICE)

```plpgsql
DO $$
BEGIN
  BEGIN
    DELETE FROM nota_cab WHERE id = /*ID_TESTE*/;
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 1: %', SQLERRM;
  END;

  BEGIN
    UPDATE nota_cab SET notcab_dt_cancelamento = CURRENT_DATE WHERE id = /*ID_PAGO*/;
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 2: %', SQLERRM;
  END;

  BEGIN
    DELETE FROM nota_cab WHERE id = /*ID_SEM_FIN*/;
    RAISE NOTICE 'Teste 3: sucesso.';
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 3 falhou: %', SQLERRM;
  END;
END;
$$;
```

---

## 🔁 Rollback Automático para Trigger

```sql
DROP TRIGGER IF EXISTS bloqueia_cancelamento_exclusao_nota_versus_fin_documento ON nota_cab;
```

---

## 🗂 Metadados

- **Função:** funcao_bloqueia_cancelamento_exclusao_nota_versus_fin_documento
- **Versão:** 1.0
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)
- **Última revisão:** 08/05/2025 17:40

---

## 🔎 Index

Adicionada ao `index_com_busca.html` no grupo `Validações de Cancelamento` em ordem alfabética.
