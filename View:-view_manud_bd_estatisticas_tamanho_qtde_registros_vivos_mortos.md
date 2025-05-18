
# Documentação Técnica - view_manud_bd_estatisticas_tamanho_qtde_registros_vivos_mortos

## View de Monitoramento de Tabelas PostgreSQL

---

## 📄 Descrição

Lista todas as tabelas do banco de dados, exibindo a quantidade de registros vivos, registros mortos (aguardando VACUUM) e o tamanho total da tabela (em bytes e formato legível), excluindo schemas internos.

---

## 🛠️ Código da View

```sql
CREATE OR REPLACE VIEW view_manud_bd_estatisticas_tamanho_qtde_registros_vivos_mortos AS
SELECT n.nspname AS schema_tabela,
       c.relname AS nome_tabela,
       COALESCE(s.n_live_tup, 0) AS registros_vivos,
       COALESCE(s.n_dead_tup, 0) AS registros_mortos,
       pg_total_relation_size(c.oid::regclass) AS tamanho_bytes_total,
       pg_size_pretty(pg_total_relation_size(c.oid::regclass)) AS tamanho_legivel
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN pg_stat_user_tables s ON s.relid = c.oid
WHERE c.relkind = 'r' AND (n.nspname NOT IN ('pg_catalog', 'information_schema'))
ORDER BY pg_total_relation_size(c.oid::regclass) DESC;
```

---

## 🔍 Exemplos de Consulta

```sql
-- Listar todas as tabelas
SELECT * FROM view_estatisticas_tamanho_qtde_registros_vivos_mortos_tabelas;

-- Tabelas com mais registros mortos
SELECT * FROM view_estatisticas_tamanho_qtde_registros_vivos_mortos_tabelas WHERE registros_mortos > 1000 ORDER BY registros_mortos DESC;

-- Tabelas maiores primeiro
SELECT * FROM view_estatisticas_tamanho_qtde_registros_vivos_mortos_tabelas ORDER BY tamanho_bytes_total DESC;
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 27/04/2025 21:23  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
