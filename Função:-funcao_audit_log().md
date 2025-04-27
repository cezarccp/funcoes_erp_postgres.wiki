## Descrição

Audita operações de INSERT, UPDATE e DELETE em tabelas monitoradas, gravando detalhes em JSONB na tabela audit_log.

`audit_log`
## Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_audit_log()
RETURNS trigger AS $$
DECLARE
    Registro JSONB;
    UsuarioBD VARCHAR(50);
    col RECORD;
    f_tg_op CONSTANT TEXT := substring(TG_OP,1,1);
    usuario_atual TEXT;
    session_id TEXT;
    sistema TEXT;
    is_new_row BOOLEAN;
    f_id_pg_table INT;
BEGIN
    UsuarioBD := current_user;
    SELECT current_setting('app.session_id', true) INTO session_id;
    SELECT usuario INTO usuario_atual FROM temp_usuario WHERE usuario_uuid = session_id;
    SELECT usuario_sistema INTO sistema FROM temp_usuario WHERE usuario_uuid = session_id;
    DELETE FROM temp_usuario WHERE usuario_uuid = session_id;

    IF usuario_atual IS NULL OR usuario_atual = '' THEN
        usuario_atual := 'DIRETO PELO BANCO';
    END IF;

    IF sistema IS NULL OR sistema = '' THEN
        sistema := current_setting('application_name');
    END IF;

    is_new_row := CASE WHEN f_tg_op = 'D' THEN TRUE ELSE FALSE END;

    f_id_pg_table := CASE
                        WHEN f_tg_op = 'I' THEN NEW.id
                        WHEN f_tg_op = 'D' THEN OLD.id
                        WHEN f_tg_op = 'U' THEN OLD.id
                     END;

    IF TG_OP = 'INSERT' THEN
        Registro := jsonb_build_object();
        FOR col IN SELECT column_name, data_type FROM information_schema.columns WHERE table_name = TG_TABLE_NAME LOOP
            IF col.data_type NOT IN ('bytea') THEN
                Registro := Registro || jsonb_build_object(col.column_name, to_jsonb(NEW)::jsonb->col.column_name);
            END IF;
        END LOOP;
        INSERT INTO audit_log(operacao, pg_table, query, data_hora_utc, pg_username, pg_application_name, user_sistema, is_new_row, id_pg_table, ip_terminal, row_log_new)
        VALUES (f_tg_op, TG_TABLE_NAME, current_query(), CURRENT_TIMESTAMP, UsuarioBD, sistema, usuario_atual, is_new_row, f_id_pg_table, (SELECT inet_client_addr()), Registro);
        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN
        Registro := jsonb_build_object();
        FOR col IN SELECT column_name, data_type FROM information_schema.columns WHERE table_name = TG_TABLE_NAME LOOP
            IF col.data_type NOT IN ('bytea') AND (to_jsonb(NEW)::jsonb->col.column_name IS DISTINCT FROM to_jsonb(OLD)::jsonb->col.column_name) THEN
                Registro := Registro || jsonb_build_object(col.column_name, jsonb_build_object('A', to_jsonb(OLD)::jsonb->col.column_name, 'N', to_jsonb(NEW)::jsonb->col.column_name));
            END IF;
        END LOOP;
        INSERT INTO audit_log(operacao, pg_table, query, data_hora_utc, pg_username, pg_application_name, user_sistema, is_new_row, id_pg_table, ip_terminal, row_log_new)
        VALUES (f_tg_op, TG_TABLE_NAME, current_query(), CURRENT_TIMESTAMP, UsuarioBD, sistema, usuario_atual, is_new_row, f_id_pg_table, (SELECT inet_client_addr()), Registro);
        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        Registro := jsonb_build_object();
        FOR col IN SELECT column_name, data_type FROM information_schema.columns WHERE table_name = TG_TABLE_NAME LOOP
            IF col.data_type NOT IN ('bytea') THEN
                Registro := Registro || jsonb_build_object(col.column_name, to_jsonb(OLD)::jsonb->col.column_name);
            END IF;
        END LOOP;
        INSERT INTO audit_log(operacao, pg_table, query, data_hora_utc, pg_username, pg_application_name, user_sistema, is_new_row, id_pg_table, ip_terminal, row_log_new)
        VALUES (f_tg_op, TG_TABLE_NAME, current_query(), CURRENT_TIMESTAMP, UsuarioBD, sistema, usuario_atual, is_new_row, f_id_pg_table, (SELECT inet_client_addr()), Registro);
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```
## Notas

- Utiliza temp_usuario para capturar contexto de sessão.
- Armazena IP do cliente via inet_client_addr().
- Audita INSERT, UPDATE e DELETE.
- Detalha apenas colunas modificadas no UPDATE.

`temp_usuario`
`inet_client_addr()`