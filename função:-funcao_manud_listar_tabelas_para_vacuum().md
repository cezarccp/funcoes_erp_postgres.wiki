
# Documentação Técnica - funcao_manud_listar_tabelas_para_vacuum

## Função Estratégica para Auditoria de Necessidade de VACUUM

---

## 📄 Descrição

Lista tabelas com alta porcentagem de registros mortos, indicando necessidade de manutenção (VACUUM), com alertas visuais automáticos (🟢 OK, 🟠 ALERTA, 🔴 CRÍTICO).

---

## 🛠️ Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_manud_listar_tabelas_para_vacuum(p_percentual_alerta numeric DEFAULT 10)
RETURNS TABLE(schema_tabela text, nome_tabela text, registros_vivos int8, registros_mortos int8, percentual_mortos numeric, tamanho_total text, alerta_visual text) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        n.nspname::TEXT,
        c.relname::TEXT,
        COALESCE(s.n_live_tup, 0)::BIGINT,
        COALESCE(s.n_dead_tup, 0)::BIGINT,
        CASE 
            WHEN COALESCE(s.n_live_tup, 0) = 0 THEN 0
            ELSE ROUND((s.n_dead_tup::numeric / (s.n_live_tup + s.n_dead_tup)) * 100, 2)
        END::NUMERIC(5,2),
        pg_size_pretty(pg_total_relation_size(c.oid))::TEXT,
        CASE 
            WHEN COALESCE(s.n_live_tup + s.n_dead_tup, 0) = 0 THEN '🟢 OK'
            WHEN (s.n_dead_tup::numeric / (s.n_live_tup + s.n_dead_tup)) * 100 >= 30 THEN '🔴 CRÍTICO'
            WHEN (s.n_dead_tup::numeric / (s.n_live_tup + s.n_dead_tup)) * 100 >= 10 THEN '🟠 ALERTA'
            ELSE '🟢 OK'
        END::TEXT
    FROM 
        pg_class c
    INNER JOIN 
        pg_namespace n ON n.oid = c.relnamespace
    LEFT JOIN 
        pg_stat_user_tables s ON s.relid = c.oid
    WHERE 
        c.relkind = 'r'
        AND n.nspname NOT IN ('pg_catalog', 'information_schema')
        AND COALESCE(s.n_dead_tup, 0) > 0
        AND (
            CASE 
                WHEN COALESCE(s.n_live_tup, 0) = 0 THEN 0
                ELSE (s.n_dead_tup::numeric / (s.n_live_tup + s.n_dead_tup)) * 100
            END
        ) >= p_percentual_alerta
    ORDER BY percentual_mortos DESC;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100 ROWS 1000;
```

---

## 🔍 Exemplos de Teste

```sql
-- Listar tabelas com mortos acima de 10%
SELECT * FROM public.funcao_listar_tabelas_para_vacuum();

-- Listar tabelas com mortos acima de 5%
SELECT * FROM public.funcao_listar_tabelas_para_vacuum(5);
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 27/04/2025 21:40  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
