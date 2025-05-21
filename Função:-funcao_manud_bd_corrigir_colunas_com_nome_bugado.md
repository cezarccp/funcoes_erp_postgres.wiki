# 📄 Função: funcao_manud_bd_corrigir_colunas_com_nome_bugado

**Objetivo:** Corrigir automaticamente nomes de colunas que contenham espaços, acentos, caracteres Unicode ou coincidam com palavras reservadas, padronizando-os para snake_case sem acentos e prefixando com "col_" quando necessário.

---

## 🎯 Regras de Negócio

- Colunas com espaços devem trocar espaços por underscores.
- Acentos devem ser normalizados para caracteres ASCII.
- Caracteres não-ASCII (Unicode/emojis) devem ser removidos.
- Nomes coincidentes com palavras reservadas devem receber prefixo "col_".
- Underscores no início ou no fim devem ser removidos.
- Comando ALTER TABLE deve ser gerado para cada coluna.
- Parâmetro executar=false lista comandos sem executar.
- Parâmetro executar=true executa efetivamente as alterações.

---

## 🧠 Detalhamento do Funcionamento

1. Seleciona colunas no schema informado que satisfaçam os critérios de bug de nome.
2. Normaliza acentos usando `translate`.
3. Substitui espaços por `_` com `regexp_replace`.
4. Remove caracteres não ASCII com `regexp_replace`.
5. Prefixa nomes reservados com `col_`.
6. Limpa underscores iniciais e finais.
7. Monta comando `ALTER TABLE ... RENAME COLUMN`.
8. Executa o comando se `executar` for true.
9. Retorna cada comando gerado e status de execução.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION "public"."funcao_manud_bd_corrigir_colunas_com_nome_bugado"("schema_nome" text, "executar" bool=false)
  RETURNS TABLE("comando_sql" text, "coluna_antiga" text, "coluna_nova" text, "tabela" text, "alerta" text, "executado" bool) AS $BODY$
DECLARE
    palavras_reservadas CONSTANT TEXT[] := ARRAY[
        'select', 'from', 'where', 'insert', 'update', 'delete', 'user',
        'order', 'group', 'by', 'having', 'join', 'left', 'right', 'full',
        'limit', 'offset', 'create', 'table', 'drop', 'alter', 'index'
    ];
    col_nome_corrigido TEXT;
    cmd TEXT;
BEGIN
    FOR tabela, coluna_antiga IN
        SELECT table_name, column_name
        FROM information_schema.columns
        WHERE table_schema = schema_nome
          AND (
              column_name ~ '\s' OR
              column_name ~ '[áéíóúãõâêôàçÁÉÍÓÚÃÕÂÊÔÀÇ]' OR
              column_name ~ '[^\u0000-\u007F]' OR
              lower(column_name) = ANY(palavras_reservadas)
          )
    LOOP
        -- Normaliza acentos
        col_nome_corrigido := translate(coluna_antiga,
            'áéíóúãõâêôàçÁÉÍÓÚÃÕÂÊÔÀÇ',
            'aeiouaoaeoacAEIOUAOAEOAC'
        );

        -- Substitui espaços por underscores
        col_nome_corrigido := regexp_replace(col_nome_corrigido, '\s+', '_', 'g');

        -- Remove Unicode/Emojis
        col_nome_corrigido := regexp_replace(col_nome_corrigido, '[^\u0000-\u007F]', '', 'g');

        -- Prefixa palavras reservadas
        IF lower(col_nome_corrigido) = ANY(palavras_reservadas) THEN
            col_nome_corrigido := 'col_' || col_nome_corrigido;
        END IF;

        -- Limpa underscores no início/fim
        col_nome_corrigido := regexp_replace(col_nome_corrigido, '^_+|_+$', '', 'g');

        -- Monta comando
        cmd := format(
            'ALTER TABLE %I.%I RENAME COLUMN %I TO %I;',
            schema_nome, tabela, coluna_antiga, col_nome_corrigido
        );

        -- Executa ou não
        IF executar THEN
            EXECUTE cmd;
        END IF;

        -- Preenchendo os campos do RETURN TABLE
        comando_sql := cmd;
        funcao_manud_bd_corrigir_colunas_com_nome_bugado.coluna_antiga := coluna_antiga;
        coluna_nova := col_nome_corrigido;
        funcao_manud_bd_corrigir_colunas_com_nome_bugado.tabela := tabela;
        alerta := '🚧 Correção sugerida automática';
        executado := executar;

        RETURN NEXT;
    END LOOP;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100
  ROWS 1000;

ALTER FUNCTION "public"."funcao_manud_bd_corrigir_colunas_com_nome_bugado"("schema_nome" text, "executar" bool) OWNER TO "postgres";

COMMENT ON FUNCTION "public"."funcao_manud_bd_corrigir_colunas_com_nome_bugado"("schema_nome" text, "executar" bool) IS 'Função para corrigir colunas com nome bugado
🧪 Testar só exibindo:

SELECT * FROM funcao_manud_bd_corrigir_colunas_com_nome_bugado('public');

⚙️ Testar executando de verdade:

SELECT * FROM funcao_manud_bd_corrigir_colunas_com_nome_bugado('public', TRUE);
19/05/2025: testado e funcionando';
```

---

## 🧩 Trigger Associada

Não se aplica (função não vinculada a trigger).

---

## 🧪 Roteiro de Testes

- **Teste Espaços:** coluna com espaço -> sugestão de renomeação.
- **Teste Acentos:** coluna com acentos -> acentos removidos.
- **Teste Unicode:** coluna com emoji -> emojis removidos.
- **Teste Reservada:** coluna "select" -> prefixo "col_select".
- **Teste Underscores:** coluna "_bug_" -> "bug".
- **Teste Execução:** chamar com executar=true e verificar renomeação.

---

## 🧪 Testes Unitários com RAISE NOTICE

```plpgsql
DO $$
BEGIN
  PERFORM * FROM funcao_manud_bd_corrigir_colunas_com_nome_bugado('public', false);
  RAISE NOTICE 'Comandos sugeridos: %', (
    SELECT array_agg(comando_sql)
    FROM funcao_manud_bd_corrigir_colunas_com_nome_bugado('public', false)
  );
END;
$$;
```

---

## 🔁 Código de Rollback da Trigger

```sql
-- Não se aplica (sem trigger associada)
```

---

## 🗂 Metadados

- **Função:** funcao_manud_bd_corrigir_colunas_com_nome_bugado
- **Versão:** 1.0.0
- **Status:** experimental
- **Data de criação:** 2025-05-21 16:00

---

## 🔎 Index

Esta função será adicionada no `index_com_busca.html` sob o grupo: `Manutenção de BD`, em ordem alfabética.

---
