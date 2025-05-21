# Função: funcao_manud_bd_executar_renome_tabela_bugada_com_dependencias

**Objetivo:** Renomear tabelas bugadas e suas dependências (views, sequences, índices, constraints).

---

## Descrição Completa
Função que identifica tabelas com espaços, acentos ou caracteres não ASCII e as normaliza para snake_case, atualizando objetos dependentes.

## Funcionamento
1. Busca tabelas bugadas.  
2. Normaliza nome via `translate` e `regexp_replace`.  
3. Executa `ALTER TABLE` para renomear.  
4. Renomeia views, sequences, índices e constraints.  
5. Retorna comandos e status.

## Código SQL
```plpgsql
CREATE OR REPLACE FUNCTION "public"."funcao_manud_bd_executar_renome_tabela_bugada_com_dependencias"("schema_nome" text, "executar" bool=false)
  RETURNS TABLE("objeto_tipo" text, "objeto_original" text, "objeto_novo" text, "comando_sql" text, "alerta" text, "executado" bool) AS $BODY$
DECLARE
    palavras_reservadas CONSTANT TEXT[] := ARRAY[
        'select', 'from', 'where', 'insert', 'update', 'delete', 'user',
        'order', 'group', 'by', 'having', 'join', 'left', 'right', 'full',
        'limit', 'offset', 'create', 'table', 'drop', 'alter', 'index'
    ];
    tabela_original TEXT;
    tabela_nova TEXT;
    sql_cmd TEXT;
    alerta TEXT;
    objeto_novo TEXT;
    objeto_original TEXT;
BEGIN
    FOR tabela_original IN
        SELECT table_name
        FROM information_schema.tables
        WHERE table_schema = schema_nome
          AND table_type = 'BASE TABLE'
          AND (
              table_name ~ '\s' OR
              table_name ~ '[áéíóúãõâêôàçÁÉÍÓÚÃÕÂÊÔÀÇ]' OR
              table_name ~ '[^\u0000-\u007F]' OR
              lower(table_name) = ANY(palavras_reservadas)
          )
    LOOP
        tabela_nova := translate(tabela_original,
            'áéíóúãõâêôàçÁÉÍÓÚÃÕÂÊÔÀÇ',
            'aeiouaoaeoacAEIOUAOAEOAC'
        );
        tabela_nova := regexp_replace(tabela_nova, '\s+', '_', 'g');
        tabela_nova := regexp_replace(tabela_nova, '[^\u0000-\u007F]', '', 'g');
        IF lower(tabela_nova) = ANY(palavras_reservadas) THEN
            tabela_nova := 'tbl_' || tabela_nova;
        END IF;
        tabela_nova := regexp_replace(tabela_nova, '^_+|_+$', '', 'g');

        sql_cmd := format('ALTER TABLE %I.%I RENAME TO %I;', schema_nome, tabela_original, tabela_nova);
        IF executar THEN
            EXECUTE sql_cmd;
        END IF;

        objeto_tipo := 'table';
        objeto_original := tabela_original;
        objeto_novo := tabela_nova;
        comando_sql := sql_cmd;
        alerta := '🚧 Tabela renomeada';
        executado := executar;
        RETURN NEXT;

        -- Views
        FOR objeto_original IN
            SELECT table_name
            FROM information_schema.views
            WHERE table_schema = schema_nome
              AND view_definition LIKE '%' || tabela_original || '%'
        LOOP
            objeto_novo := replace(objeto_original, tabela_original, tabela_nova);
            sql_cmd := format('ALTER VIEW %I.%I RENAME TO %I;', schema_nome, objeto_original, objeto_novo);
            IF executar THEN
                EXECUTE sql_cmd;
            END IF;
            objeto_tipo := 'view';
            comando_sql := sql_cmd;
            alerta := '🔄 View renomeada';
            executado := executar;
            RETURN NEXT;
        END LOOP;

        -- Sequences
        FOR objeto_original IN
            SELECT sequence_name
            FROM information_schema.sequences
            WHERE sequence_schema = schema_nome
              AND sequence_name LIKE tabela_original || '%'
        LOOP
            objeto_novo := replace(objeto_original, tabela_original, tabela_nova);
            sql_cmd := format('ALTER SEQUENCE %I.%I RENAME TO %I;', schema_nome, objeto_original, objeto_novo);
            IF executar THEN
                EXECUTE sql_cmd;
            END IF;
            objeto_tipo := 'sequence';
            comando_sql := sql_cmd;
            alerta := '🔁 Sequence renomeada';
            executado := executar;
            RETURN NEXT;
        END LOOP;

        -- Índices
        FOR objeto_original IN
            SELECT indexname
            FROM pg_indexes
            WHERE schemaname = schema_nome
              AND tablename = tabela_nova
        LOOP
            objeto_novo := replace(objeto_original, tabela_original, tabela_nova);
            sql_cmd := format('ALTER INDEX %I.%I RENAME TO %I;', schema_nome, objeto_original, objeto_novo);
            IF executar THEN
                EXECUTE sql_cmd;
            END IF;
            objeto_tipo := 'index';
            comando_sql := sql_cmd;
            alerta := '📈 Índice renomeado';
            executado := executar;
            RETURN NEXT;
        END LOOP;

        -- Constraints
        FOR objeto_original IN
            SELECT constraint_name
            FROM information_schema.table_constraints
            WHERE table_schema = schema_nome
              AND table_name = tabela_nova
        LOOP
            objeto_novo := replace(objeto_original, tabela_original, tabela_nova);
            sql_cmd := format('ALTER TABLE %I.%I RENAME CONSTRAINT %I TO %I;', schema_nome, tabela_nova, objeto_original, objeto_novo);
            IF executar THEN
                EXECUTE sql_cmd;
            END IF;
            objeto_tipo := 'constraint';
            comando_sql := sql_cmd;
            alerta := '🔗 Constraint renomeada';
            executado := executar;
            RETURN NEXT;
        END LOOP;
    END LOOP;
END;
```

## Roteiro de Testes
- Executar com `executar=false` e verificar comandos.  
- Executar com `executar=true` e validar renomeações.  
- Verificar dependências renomeadas.

## Metadados
- **Função:** funcao_manud_bd_executar_renome_tabela_bugada_com_dependencias  
- **Status:** experimental  
- **Data:** 2025-05-21 16:15  
