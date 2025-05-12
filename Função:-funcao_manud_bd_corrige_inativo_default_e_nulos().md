# 📄 Função: funcao_manud_bd_corrige_inativo_default_e_nulos

**Objetivo:**
Função utilitária que padroniza colunas booleanas chamadas `inativo` em todas as tabelas do banco, definindo `DEFAULT false` e atualizando valores `NULL` para `false`, assegurando consistência de dados.

---

## 🎯 Regras de Negócio

- Colunas booleanas `inativo` sem default devem receber `DEFAULT false`.
- Valores `NULL` na coluna `inativo` devem ser atualizados para `false`.

---

## 🧠 Detalhamento do Funcionamento

1. Consulta `information_schema.columns` buscando colunas com nome `inativo` e tipo boolean.
2. Filtra apenas colunas sem default ou com default diferente de `false`.
3. Para cada coluna:
   - Executa `ALTER TABLE schema.tabela ALTER COLUMN inativo SET DEFAULT false;`.
   - Executa `UPDATE schema.tabela SET inativo = false WHERE inativo IS NULL;`.
   - Emite `RAISE NOTICE` com os comandos executados.
4. Ao final, exibe confirmação de sucesso.

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_manud_bd_corrige_inativo_default_e_nulos()
RETURNS void AS
$BODY$
DECLARE
    r RECORD;
    comando_alter TEXT;
    comando_update TEXT;
BEGIN
    FOR r IN
        SELECT table_schema, table_name, column_name
        FROM information_schema.columns
        WHERE LOWER(column_name) = 'inativo'
          AND data_type = 'boolean'
          AND table_schema NOT IN ('pg_catalog','information_schema')
          AND is_generated = 'NEVER'
          AND (
              column_default IS NULL OR
              column_default IS DISTINCT FROM 'false' AND
              column_default IS DISTINCT FROM 'false::boolean'
          )
    LOOP
        comando_alter := format(
            'ALTER TABLE %I.%I ALTER COLUMN %I SET DEFAULT false;',
            r.table_schema, r.table_name, r.column_name
        );
        RAISE NOTICE '🔧 Alterando DEFAULT: %', comando_alter;
        EXECUTE comando_alter;

        comando_update := format(
            'UPDATE %I.%I SET %I = false WHERE %I IS NULL;',
            r.table_schema, r.table_name, r.column_name, r.column_name
        );
        RAISE NOTICE '🧹 Atualizando NULLs: %', comando_update;
        EXECUTE comando_update;
    END LOOP;
    RAISE NOTICE '✅ Tudo padronizado: DEFAULT e valores NULL tratados com sucesso!';
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;

-- Execução:
SELECT public.funcao_corrige_inativo_default_e_nulos();
```

---

## 🧩 Triggers Vinculadas

Nenhuma. Esta função não é acionada por trigger.

---

## 🧪 Roteiro de Testes

- **Coluna sem default**:
  ```sql
  ALTER TABLE teste ADD COLUMN inativo boolean;
  SELECT public.funcao_corrige_inativo_default_e_nulos();
  ```
  Verificar `column_default` = `false` em `information_schema.columns`.

- **Valor NULL**:
  ```sql
  INSERT INTO teste(inativo) VALUES (NULL);
  SELECT public.funcao_corrige_inativo_default_e_nulos();
  ```
  Verificar `SELECT inativo FROM teste` retorna `false`.

---

## 🧪 Testes Unitários Automáticos

```plpgsql
DO $$
BEGIN
  -- Teste de default
  ALTER TABLE teste ADD COLUMN inativo boolean;
  PERFORM public.funcao_corrige_inativo_default_e_nulos();
  RAISE NOTICE 'Default definido: %',
    (SELECT column_default FROM information_schema.columns
     WHERE table_name='teste' AND column_name='inativo');

  -- Teste de saneamento
  INSERT INTO teste(inativo) VALUES (NULL);
  PERFORM public.funcao_corrige_inativo_default_e_nulos();
  RAISE NOTICE 'Valor após saneamento: %',
    (SELECT inativo FROM teste LIMIT 1);
END; $$
```

---

## 🔁 Rollback Automático

Para reverter default:

```sql
ALTER TABLE <schema>.<tabela> ALTER COLUMN inativo DROP DEFAULT;
```

---

## 🗂 Metadados

- **Função:** funcao_corrige_inativo_default_e_nulos
- **Versão:** 1.0
- **Status:** ![Experimental](https://img.shields.io/badge/status-experimental-yellow)
- **Gerado em:** 05/05/2025 15:00

---

## 🔎 Index

Esta documentação será adicionada ao `index_com_busca.html` sob o grupo **Utilitários**, em ordem alfabética.
