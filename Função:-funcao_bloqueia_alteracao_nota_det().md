# Função de Trigger: Bloqueia alteração em nota_det se nota_cab estiver emitida ou cancelada

## 📄 Descrição

Essa função em PL/pgSQL tem como objetivo garantir a integridade das operações fiscais impedindo que uma nota emitida ou cancelada tenha seus itens alterados. Atua sobre a tabela `nota_det` e valida o estado da `nota_cab` correspondente.

## ⚙️ Detalhes Técnicos

- **Tabela alvo da trigger:** `nota_det`
- **Eventos:** `BEFORE INSERT OR UPDATE OR DELETE`
- **Condição de bloqueio:**
  - `nota_cab.notcab_dhemi IS NOT NULL` → nota já emitida
  - `nota_cab.notcab_dt_cancelamento IS NOT NULL` → nota já cancelada

## 📜 Código da função

```sql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_alteracao_nota_det()
RETURNS TRIGGER AS $$
DECLARE
  v_dhemi timestamp;
  v_dt_cancel date;
BEGIN
  -- Pegamos os dados da nota_cab associada
  SELECT notcab_dhemi, notcab_dt_cancelamento
  INTO v_dhemi, v_dt_cancel
  FROM public.nota_cab
  WHERE id = COALESCE(NEW.notdet_id_nota_cab, OLD.notdet_id_nota_cab);

  -- Se emitida ou cancelada, não pode mexer na nota_det!
  IF v_dhemi IS NOT NULL THEN
    RAISE EXCEPTION 'Não é permitido alterar itens (nota_det) após emissão da nota fiscal (nota_cab.dhemi preenchido).';
  ELSIF v_dt_cancel IS NOT NULL THEN
    RAISE EXCEPTION 'Não é permitido alterar itens (nota_det) de uma nota cancelada (nota_cab.dt_cancelamento preenchido).';
  END IF;

  RETURN NEW; -- prossegue normalmente se tudo certo
END;
$$ LANGUAGE plpgsql;
```

## 🔗 Código da Trigger

```sql
CREATE TRIGGER tg_funcao_bloqueia_alteracao_nota_det
BEFORE INSERT OR UPDATE OR DELETE ON public.nota_det
FOR EACH ROW
EXECUTE FUNCTION public.funcao_bloqueia_alteracao_nota_det();
```

## 💬 Observações

- **COALESCE** é utilizado para funcionar corretamente em todos os tipos de eventos (INSERT, UPDATE e DELETE).
- A função é segura e impede qualquer tipo de alteração nos itens se a nota tiver sido emitida ou cancelada.

