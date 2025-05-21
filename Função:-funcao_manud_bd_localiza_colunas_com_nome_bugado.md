# 📄 Função: funcao_manud_bd_localiza_colunas_com_nome_bugado

**Objetivo:** Localizar colunas com nomes que possam causar problemas no PostgreSQL, como espaços, acentos, palavras reservadas e caracteres Unicode, retornando descrição do alerta.

---

## 1. Descrição Completa
Função que busca em `information_schema.columns` todas as colunas no schema informado cujo nome:
- Começa ou termina com espaço
- Contém espaço no meio
- Contém acentos ou cedilha
- É igual a palavra reservada do SQL
- Contém caracteres Unicode (ex.: emojis)

---

## 2. Funcionamento
1. Define constantes com palavras reservadas.  
2. Realiza `SELECT` com filtros regex em `column_name`.  
3. Utiliza `CASE` para atribuir tipo de alerta.  
4. Retorna `tabela`, `coluna` e `alerta`, ordenados.

---

## 3. Código SQL Completo
```plpgsql
CREATE OR REPLACE FUNCTION "public"."funcao_manud_bd_localiza_colunas_com_nome_bugado"("schema_nome" text)
  RETURNS TABLE("tabela" text, "coluna" text, "alerta" text) AS $BODY$
DECLARE
    palavras_reservadas CONSTANT TEXT[] := ARRAY[
        'select', 'from', 'where', 'insert', 'update', 'delete', 'user',
        'order', 'group', 'by', 'having', 'join', 'left', 'right', 'full',
        'limit', 'offset', 'create', 'table', 'drop', 'alter', 'index'
    ];
BEGIN
    RETURN QUERY
    SELECT 
        c.table_name::TEXT,
        c.column_name::TEXT,
        CASE 
            WHEN c.column_name ~ '^\s' THEN '🧼 Começa com espaço'
            WHEN c.column_name ~ '\s$' THEN '💣 Termina com espaço'
            WHEN c.column_name ~ '\s' THEN '🧟‍♂️ Contém espaço no meio'
            WHEN c.column_name ~ '[áéíóúãõâêôàçÁÉÍÓÚÃÕÂÊÔÀÇ]' THEN '🪲 Contém acento ou cedilha'
            WHEN lower(c.column_name) = ANY(palavras_reservadas) THEN '⚠️ Palavra reservada do SQL'
            WHEN c.column_name ~ '[^\u0000-\u007F]' THEN '🤯 Contém emoji ou símbolo Unicode'
            ELSE '🧐 Sem bug visível, mas suspeita...'
        END AS alerta
    FROM 
        information_schema.columns c
    WHERE 
        c.table_schema = schema_nome
        AND (
            c.column_name ~ '^\s' OR
            c.column_name ~ '\s$' OR
            c.column_name ~ '\s' OR
            c.column_name ~ '[áéíóúãõâêôàçÁÉÍÓÚÃÕÂÊÔÀÇ]' OR
            lower(c.column_name) = ANY(palavras_reservadas) OR
            c.column_name ~ '[^\u0000-\u007F]'
        )
    ORDER BY 
        c.table_name, c.column_name;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100
  ROWS 1000;
```

---

## 4. Triggers Vinculadas
Não se aplica (função não vinculada a trigger).

---

## 5. Roteiro de Testes
- **Espaço inicial:** coluna `" nome"` → alerta 🧼  
- **Espaço final:** coluna `"nome "` → alerta 💣  
- **Espaço no meio:** coluna `"nom e"` → alerta 🧟‍♂️  
- **Acento:** coluna `"nomeá"` → alerta 🪲  
- **Reservada:** coluna `"select"` → alerta ⚠️  
- **Unicode:** coluna `"nome😊"` → alerta 🤯  
- **Suspeita:** coluna `"nome_ok"` → alerta 🧐  

---

## 🗂 Metadados
- **Função:** funcao_manud_bd_localiza_colunas_com_nome_bugado  
- **Versão:** 1.0.0  
- **Status:** experimental  
- **Data/Hora:** 2025-05-21 16:20  

---

## 🔎 Atualização de Índice
Será adicionada no `index_com_busca.html` no grupo **Manutenção de BD**, em ordem alfabética.

---
