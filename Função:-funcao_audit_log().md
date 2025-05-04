# 📄 Função: funcao_audit_log
---
## 🎯 Descrição Completa
Trigger que registra em JSONB todas as operações DML (INSERT, UPDATE, DELETE) em tabelas, incluindo usuário da aplicação (via temp_usuario), nome da tabela, consulta executada, timestamp e IP do cliente.
Usa como função auxiliar para identificar o nome do usuário logado no ERP: funcao_registrar_sessao()

---
## 🧩 Detalhamento do Funcionamento
- Recupera session_id de current_setting('app.session_id').
- Busca usuario_atual e sistema em temp_usuario e remove o registro.
- Determina tipo de operação (I, U, D) e identifica id do registro.
- Monta JSONB com valores antigos e/ou novos para cada coluna (exceto bytea).
- Insere registro em audit_log com metadados completos.
---
## ⚙️ Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_audit_log()
RETURNS pg_catalog.trigger AS $BODY$
DECLARE
    Registro JSONB;
    UsuarioBD VARCHAR(50);
    col RECORD;
    f_tg_op CONSTANT text := substring(tg_op,1,1);
    usuario_atual TEXT;
    session_id TEXT;
    sistema TEXT;
    is_new_row BOOLEAN;
    f_id_pg_table INT;
BEGIN
    UsuarioBD := current_user;
    SELECT current_setting('app.session_id', true) INTO session_id;
    SELECT usuario, usuario_sistema INTO usuario_atual, sistema FROM temp_usuario WHERE usuario_uuid = session_id;
    DELETE FROM temp_usuario WHERE usuario_uuid = session_id;

    IF usuario_atual IS NULL OR usuario_atual = '' THEN
        usuario_atual := 'DIRETO PELO BANCO';
    END IF;
    IF sistema IS NULL OR sistema = '' THEN
        sistema := current_setting('application_name');
    END IF;

    is_new_row := (f_tg_op = 'D');
    f_id_pg_table := CASE
        WHEN f_tg_op = 'I' THEN NEW.id
        WHEN f_tg_op = 'U' THEN OLD.id
        WHEN f_tg_op = 'D' THEN OLD.id
    END;

    IF TG_OP = 'INSERT' THEN
        Registro := jsonb_build_object();
        FOR col IN SELECT column_name, data_type FROM information_schema.columns WHERE table_name = TG_TABLE_NAME LOOP
            IF col.data_type <> 'bytea' THEN
                Registro := Registro || jsonb_build_object(col.column_name, to_jsonb(NEW)::jsonb->col.column_name);
            END IF;
        END LOOP;
        INSERT INTO audit_log(operacao, pg_table, query, data_hora_utc, pg_username, pg_application_name, user_sistema, is_new_row, id_pg_table, ip_terminal, row_log_new)
        VALUES (f_tg_op, TG_TABLE_NAME, current_query(), CURRENT_TIMESTAMP, UsuarioBD, sistema, usuario_atual, is_new_row, f_id_pg_table, inet_client_addr(), Registro);
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        Registro := jsonb_build_object();
        FOR col IN SELECT column_name, data_type FROM information_schema.columns WHERE table_name = TG_TABLE_NAME LOOP
            IF col.data_type <> 'bytea' AND (to_jsonb(NEW)::jsonb->col.column_name) IS DISTINCT FROM (to_jsonb(OLD)::jsonb->col.column_name) THEN
                Registro := Registro || jsonb_build_object(col.column_name, jsonb_build_object('A', to_jsonb(OLD)::jsonb->col.column_name, 'N', to_jsonb(NEW)::jsonb->col.column_name));
            END IF;
        END LOOP;
        INSERT INTO audit_log(operacao, pg_table, query, data_hora_utc, pg_username, pg_application_name, user_sistema, is_new_row, id_pg_table, ip_terminal, row_log_new)
        VALUES (f_tg_op, TG_TABLE_NAME, current_query(), CURRENT_TIMESTAMP, UsuarioBD, sistema, usuario_atual, is_new_row, f_id_pg_table, inet_client_addr(), Registro);
        RETURN NEW;
    ELSE
        Registro := jsonb_build_object();
        FOR col IN SELECT column_name, data_type FROM information_schema.columns WHERE table_name = TG_TABLE_NAME LOOP
            IF col.data_type <> 'bytea' THEN
                Registro := Registro || jsonb_build_object(col.column_name, to_jsonb(OLD)::jsonb->col.column_name);
            END IF;
        END LOOP;
        INSERT INTO audit_log(operacao, pg_table, query, data_hora_utc, pg_username, pg_application_name, user_sistema, is_new_row, id_pg_table, ip_terminal, row_log_new)
        VALUES (f_tg_op, TG_TABLE_NAME, current_query(), CURRENT_TIMESTAMP, UsuarioBD, sistema, usuario_atual, is_new_row, f_id_pg_table, inet_client_addr(), Registro);
        RETURN OLD;
    END IF;
END;
$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
```
---
## 🧪 Gatilhos de Disparo
- `CREATE TRIGGER trg_audit_log_<tabela> AFTER INSERT OR UPDATE OR DELETE ON <tabela> FOR EACH ROW EXECUTE FUNCTION public.funcao_audit_log();`
---
## 🧪 Roteiro de Testes
- Inserir, atualizar e deletar em tabela alvo.
- Conferir entradas no audit_log com JSONB e metadados.
- Verificar ip_terminal e timestamp.
---
## 🧪 Testes Unitários Automáticos
```sql
-- Teste INSERT
INSERT INTO cliente(nome) VALUES('Teste');
-- Teste UPDATE
UPDATE cliente SET nome='Novo' WHERE id=<id>;
-- Teste DELETE
DELETE FROM cliente WHERE id=<id>;
```
