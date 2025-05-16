# 📄 Função: funcao_bloqueia_movimento_nota_emitida_cancelada

![status-crítica](https://img.shields.io/badge/status-cr%C3%ADtica-red)

**Objetivo:**  
Bloquear operações em `nota_det` quando a nota fiscal correspondente já foi emitida ou cancelada, exceto durante sincronização oficial.

---

## 1. Descrição Completa

Bloqueia INSERT, UPDATE ou DELETE em `nota_det` se `nota_cab.notcab_dhemi` ou `nota_cab.notcab_dt_cancelamento` estiverem preenchidos, ignorando bloqueio quando `app.sincronizando_nota = 'sim'`.

---

## 2. Detalhamento do Funcionamento

1. Lê `app.sincronizando_nota`; permite operação se for 'sim'.  
2. Define `v_id_nota` conforme `TG_OP`.  
3. Consulta datas de emissão (`notcab_dhemi`) e cancelamento (`notcab_dt_cancelamento`).  
4. Se alguma data existir, levanta exceção e bloqueia.

---

## 3. Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_movimento_nota_emitida_cancelada()
  RETURNS trigger AS $BODY$
DECLARE
    v_dhemi           timestamp;
    v_dt_cancelamento date;
    v_id_nota         INTEGER;
    v_sincronizando   TEXT;
BEGIN
    SELECT current_setting('app.sincronizando_nota', true)
      INTO v_sincronizando;
    IF v_sincronizando = 'sim' THEN
        RETURN NEW;
    END IF;

    IF TG_OP = 'DELETE' THEN
        v_id_nota := OLD.notdet_id_nota_cab;
    ELSE
        v_id_nota := NEW.notdet_id_nota_cab;
    END IF;

    SELECT notcab_dhemi, notcab_dt_cancelamento
      INTO v_dhemi, v_dt_cancelamento
      FROM nota_cab
     WHERE id = v_id_nota;

    IF v_dhemi IS NOT NULL OR v_dt_cancelamento IS NOT NULL THEN
        RAISE EXCEPTION
          'Nota fiscal (ID: %) já foi emitida ou cancelada. Operação não permitida em nota_det.',
          v_id_nota;
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 4. Gatilhos Vinculados

```sql
CREATE TRIGGER bloqueia_movimento_emitido_cancelado
BEFORE INSERT OR UPDATE OR DELETE ON nota_det
FOR EACH ROW
EXECUTE FUNCTION public.funcao_bloqueia_movimento_nota_emitida_cancelada();
```

---

## 5. Roteiro de Testes

- **Sincronização:**  
  ```sql
  PERFORM set_config('app.sincronizando_nota','sim',true);
  INSERT INTO nota_det(...);
  ```
- **Emissão:**  
  ```sql
  UPDATE nota_cab SET notcab_dhemi = NOW() WHERE id = X;
  INSERT INTO nota_det(...);
  ```
- **Cancelamento:**  
  ```sql
  UPDATE nota_cab SET notcab_dt_cancelamento = CURRENT_DATE WHERE id = X;
  DELETE FROM nota_det WHERE ...;
  ```
- **Operação normal:**  
  Sem datas, a operação deve ocorrer.

