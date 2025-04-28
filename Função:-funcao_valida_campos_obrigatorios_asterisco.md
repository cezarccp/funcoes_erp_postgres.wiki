
# Documentação Técnica - funcao_valida_campos_obrigatorios_asterisco

## Validação Dinâmica Baseada em Comentários (*)

---

## 📄 Descrição

Função trigger que valida dinamicamente todos os campos obrigatórios de uma tabela, baseando-se no comentário da coluna que contém `(*)`. Caso encontre valores nulos ou vazios, gera uma mensagem de erro consolidada.

---

## 🛠️ Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_campos_obrigatorios_asterisco()
RETURNS trigger AS
$$
DECLARE
    v_coluna TEXT;
    v_comentario TEXT;
    v_erro TEXT := '';
    v_valor TEXT;
BEGIN
    FOR v_coluna, v_comentario IN
        SELECT c.column_name,
               COALESCE(d.description, '')
        FROM information_schema.columns c
        LEFT JOIN pg_catalog.pg_description d
          ON d.objsubid = c.ordinal_position
         AND d.objoid = (
             SELECT oid FROM pg_class
             WHERE relname = TG_TABLE_NAME
               AND relnamespace = (
                   SELECT oid FROM pg_namespace WHERE nspname = TG_TABLE_SCHEMA
               )
         )
        WHERE c.table_schema = TG_TABLE_SCHEMA
          AND c.table_name = TG_TABLE_NAME
    LOOP
        IF position('(*)' IN v_comentario) > 0 THEN
            EXECUTE format('SELECT ($1).%I::text', v_coluna) INTO v_valor USING NEW;
            IF v_valor IS NULL OR trim(v_valor) = '' THEN
                v_erro := v_erro || format('Campo obrigatório "%s" (%s) não preenchido. ', v_coluna, regexp_replace(v_comentario, '\(\*\)', '', 'g'));
            END IF;
        END IF;
    END LOOP;

    IF v_erro <> '' THEN
        RAISE EXCEPTION '%', v_erro;
    END IF;

    RETURN NEW;
END;
$$
LANGUAGE plpgsql
VOLATILE
COST 100;
```

---

## 🔍 Exemplos de Teste

```sql
-- Criação de trigger usando a função
CREATE TRIGGER trigger_valida_obrigatorios
BEFORE INSERT OR UPDATE ON sua_tabela
FOR EACH ROW
EXECUTE PROCEDURE public.funcao_valida_campos_obrigatorios_asterisco();

-- Tentativa sem preencher campos obrigatórios (Erro esperado)
INSERT INTO sua_tabela (...) VALUES (...);

-- Tentativa preenchendo tudo corretamente
INSERT INTO sua_tabela (...) VALUES (...);
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 28/04/2025 00:24  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
