
# Documentação Técnica - view_manud_bd_lista_funcoes_x_triggers_x_tabelas

## View Estratégica para Auditoria de Funções e Triggers

---

## 📄 Descrição

Pesquisa todas as funções prefixadas com `funcao_%` que estão associadas a triggers, exibindo tabela, tipo de disparo e eventos de disparo.

---

## 🛠️ Código da View

```sql
CREATE OR REPLACE VIEW view_manud_bd_lista_funcoes_x_triggers_x_tabelas AS
SELECT p.proname AS nome_funcao,
       tg.tgname AS nome_trigger,
       n.nspname AS schema_tabela,
       c.relname AS nome_tabela,
       CASE
           WHEN (tg.tgtype::integer & 1) <> 0 THEN 'AFTER'
           WHEN (tg.tgtype::integer & 66) = 66 THEN 'INSTEAD OF'
           ELSE 'BEFORE'
       END AS tipo_disparo,
       TRIM(BOTH ',' FROM concat(
           CASE WHEN (tg.tgtype::integer & 4) <> 0 THEN 'INSERT,' ELSE '' END,
           CASE WHEN (tg.tgtype::integer & 8) <> 0 THEN 'DELETE,' ELSE '' END,
           CASE WHEN (tg.tgtype::integer & 16) <> 0 THEN 'UPDATE,' ELSE '' END,
           CASE WHEN (tg.tgtype::integer & 32) <> 0 THEN 'TRUNCATE,' ELSE '' END)) AS eventos_disparo
  FROM pg_proc p
       JOIN pg_trigger tg ON tg.tgfoid = p.oid
       JOIN pg_class c ON tg.tgrelid = c.oid
       JOIN pg_namespace n ON c.relnamespace = n.oid
WHERE p.proname LIKE 'funcao_%' AND NOT tg.tgisinternal
ORDER BY p.proname, n.nspname, c.relname;
```

---

## 🔍 Exemplos de Consulta

```sql
-- Listar todas funções e triggers
SELECT * FROM view_funcoes_em_triggers;

-- Buscar por palavra-chave
SELECT * FROM view_funcoes_em_triggers WHERE nome_funcao ILIKE '%entrega%';
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 27/04/2025 20:18  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
