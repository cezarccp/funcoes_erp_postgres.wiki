
# Função: `funcao_bloqueia_cancelamento_exclusao_nota_versus_fin_documento()`

## 📌 Descrição

Esta função impede o **cancelamento** ou **exclusão** de um registro na tabela `nota_cab` caso existam registros financeiros vinculados na tabela `fin_documento` que atendam às seguintes condições:

- O `loccob_tipo_local` do local de cobrança relacionado **não seja `'CARTEIRA'`**
- O documento financeiro tenha `findoc_dt_pagamento` **preenchido**

---

## 📄 SQL - Criação da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_cancelamento_exclusao_nota_versus_fin_documento()
RETURNS trigger AS $$
DECLARE
  v_existe_bloqueio BOOLEAN;
BEGIN
  IF TG_OP = 'DELETE' OR (TG_OP = 'UPDATE' AND NEW.notcab_dt_cancelamento IS NOT NULL AND OLD.notcab_dt_cancelamento IS DISTINCT FROM NEW.notcab_dt_cancelamento) THEN
    
    SELECT EXISTS (
      SELECT 1
      FROM fin_documento fd
      JOIN loc_cobranca lc ON lc.id = fd.findoc_id_local_cobranca
      WHERE fd.findoc_id_notafiscal = OLD.id
        AND COALESCE(lc.loccob_tipo_local, '') <> 'CARTEIRA'
    ) INTO v_existe_bloqueio;

    IF v_existe_bloqueio THEN
      RAISE EXCEPTION 'Não é permitido cancelar ou excluir a nota fiscal % pois possui documento financeiro vinculado a local de cobrança diferente de CARTEIRA.', OLD.id;
    END IF;

    SELECT EXISTS (
      SELECT 1
      FROM fin_documento
      WHERE findoc_id_notafiscal = OLD.id
        AND findoc_dt_pagamento IS NOT NULL
    ) INTO v_existe_bloqueio;

    IF v_existe_bloqueio THEN
      RAISE EXCEPTION 'Não é permitido cancelar ou excluir a nota fiscal % pois há pagamento registrado em documento financeiro vinculado.', OLD.id;
    END IF;

  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## ⚙️ SQL - Criação da Trigger

```sql
CREATE TRIGGER tg_bloqueia_cancelamento_ou_exclusao
BEFORE UPDATE OR DELETE ON public.nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_bloqueia_cancelamento_exclusao_nota();
```

---

_Gerado em: 22/04/2025 01:36_