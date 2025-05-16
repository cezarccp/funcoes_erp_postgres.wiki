
# Funções PostgreSQL - Sincronização e Bloqueio de Nota Fiscal (nota_cab X nota_det)

## :clipboard: Descrição

Este documento contém as funções `funcao_sincroniza_dados_nota_cab_nota_det` e `funcao_bloqueia_movimento_nota_emitida_cancelada`, desenvolvidas para manter integridade e evitar alterações indevidas em notas fiscais emitidas ou canceladas no banco de dados PostgreSQL 12/14.

---

## 🚀 Função: `funcao_sincroniza_dados_nota_cab_nota_det`

```sql
CREATE OR REPLACE FUNCTION public.funcao_sincroniza_dados_nota_cab_nota_det()
RETURNS trigger AS
$BODY$
DECLARE
  v_ja_emitida BOOLEAN;
  v_ja_cancelada BOOLEAN;
BEGIN
  -- Diz pra sessão que estamos sincronizando
  PERFORM set_config('app.sincronizando_nota', 'sim', true);

  -- Verifica se já existe data de emissão ou cancelamento nos detalhes
  SELECT EXISTS (
    SELECT 1 FROM nota_det 
    WHERE notdet_id_nota_cab = NEW.id AND notdet_dt_emissao IS NOT NULL
  ) INTO v_ja_emitida;

  SELECT EXISTS (
    SELECT 1 FROM nota_det 
    WHERE notdet_id_nota_cab = NEW.id AND notdet_dt_cancelamento IS NOT NULL
  ) INTO v_ja_cancelada;

  -- Bloqueia sincronização caso já emitida ou cancelada
  IF v_ja_emitida OR v_ja_cancelada THEN
    RAISE NOTICE 'Nota ID % já foi emitida ou cancelada. Sincronização em nota_det não permitida.', NEW.id;
    RETURN NEW;
  END IF;

  -- Sincroniza os campos relevantes
  IF NEW.notcab_dt_cancelamento IS DISTINCT FROM OLD.notcab_dt_cancelamento THEN
    UPDATE nota_det
    SET notdet_dt_cancelamento = NEW.notcab_dt_cancelamento
    WHERE notdet_id_nota_cab = NEW.id;
  END IF;

  IF NEW.notcab_dhemi IS DISTINCT FROM OLD.notcab_dhemi THEN
    UPDATE nota_det
    SET notdet_dt_emissao = NEW.notcab_dhemi
    WHERE notdet_id_nota_cab = NEW.id;
  END IF;

  IF NEW.notcab_id_pessoa IS DISTINCT FROM OLD.notcab_id_pessoa THEN
    UPDATE nota_det
    SET notdet_id_pessoa = NEW.notcab_id_pessoa
    WHERE notdet_id_nota_cab = NEW.id;
  END IF;

  RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;
```

---

## 🛡️ Função: `funcao_bloqueia_movimento_nota_emitida_cancelada`

```sql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_movimento_nota_emitida_cancelada()
RETURNS trigger AS
$BODY$
DECLARE
    v_dhemi           timestamp;
    v_dt_cancelamento date;
    v_id_nota         INTEGER;
    v_sincronizando   TEXT;
BEGIN
    -- Se a sessão estiver sinalizada como sincronização, pula o bloqueio
    SELECT current_setting('app.sincronizando_nota', true) INTO v_sincronizando;

    IF v_sincronizando = 'sim' THEN
        RETURN NEW;
    END IF;

    -- Identifica qual o ID da nota
    IF TG_OP = 'DELETE' THEN
        v_id_nota := OLD.notdet_id_nota_cab;
    ELSE
        v_id_nota := NEW.notdet_id_nota_cab;
    END IF;

    -- Pega as datas de emissão e cancelamento
    SELECT notcab_dhemi, notcab_dt_cancelamento
      INTO v_dhemi, v_dt_cancelamento
      FROM nota_cab
     WHERE id = v_id_nota;

    -- Se foi emitida ou cancelada, bloqueia a operação
    IF v_dhemi IS NOT NULL OR v_dt_cancelamento IS NOT NULL THEN
        RAISE EXCEPTION 
            'Nota fiscal (ID: %) já foi emitida ou cancelada. Operação não permitida em nota_det.', 
            v_id_nota;
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;
```

---

## 💡 Observações

- A sincronização é identificada por meio da variável de sessão `app.sincronizando_nota`.
- A função bloqueadora é chamada por uma trigger de `nota_det` e impede alterações indevidas.
- Ambas seguem as boas práticas para integridade e segurança dos dados fiscais.

---

## ✍️ Autor

Cezar, com apoio do assistente PostgresGPT 🎩✨
