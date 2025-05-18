# 📄 Função: funcao_manud_bd_lista_conexoes_ativas

**Objetivo:**  
Retornar conexões ativas no banco atual (exceto a sessão corrente), exibindo informações detalhadas de cada conexão.

---

## 🎯 Regras de Negócio

- ❌ Não retornar a conexão da sessão atual.  
- ✅ Exibir apenas registros de `pg_stat_activity` do banco corrente.  
- ✅ Limitar o tamanho da coluna `query` para 1000 caracteres.  

---

## 🧠 Detalhamento do Funcionamento

1. Sem parâmetros de entrada.  
2. Utiliza `RETURN QUERY` com `SELECT` em `pg_stat_activity`, aplicando filtros de banco e PID.  
3. Formata colunas de tempo com `to_char(..., 'HH24:MI:SS')`.  
4. Monta o conjunto de colunas conforme especificado no `RETURNS TABLE`.  

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_manud_bd_lista_conexoes_ativas()
  RETURNS TABLE(
    pid int4,
    banco text,
    usuario text,
    application_name text,
    ip_cliente inet,
    conectado_deste timestamptz,
    tempo_conectado text,
    status text,
    wait_event_type text,
    wait_event text,
    query_start timestamptz,
    duracao_query text,
    query text
  ) AS $$
BEGIN
  RETURN QUERY
  SELECT 
    a.pid,
    a.datname::text,
    a.usename::text,
    a.application_name,
    a.client_addr,
    a.backend_start,
    to_char(now() - a.backend_start, 'HH24:MI:SS'),
    a.state,
    a.wait_event_type,
    a.wait_event,
    a.query_start,
    to_char(now() - a.query_start, 'HH24:MI:SS'),
    left(a.query, 1000)
  FROM pg_stat_activity a
  WHERE a.datname = current_database()
    AND a.pid <> pg_backend_pid();
END;
$$ LANGUAGE plpgsql VOLATILE SECURITY DEFINER COST 100 ROWS 1000;

ALTER FUNCTION public.funcao_manud_bd_lista_conexoes_ativas() OWNER TO postgres;

COMMENT ON FUNCTION public.funcao_manud_bd_lista_conexoes_ativas() IS
  'Lista conexões ativas no banco (exceto a atual).
Exemplo: SELECT * FROM funcao_manud_bd_lista_conexoes_ativas();';
```

---

## 🧪 Roteiro de Testes

| Ação                                          | Resultado Esperado                                                        |
|-----------------------------------------------|---------------------------------------------------------------------------|
| `SELECT * FROM funcao_manud_bd_lista_conexoes_ativas();` | Retorna todas conexões, exceto a atual, com colunas e formatos definidos. |
| Sessão atual                                  | Não deve aparecer no resultado.                                           |
| Ambientes com N conexões                      | Deve retornar exatamente N-1 linhas.                                      |
| Consulta longa (>1000 chars)                  | `query` aparece truncada em 1000 caracteres.                              |

---

## 🔁 Rollback

```sql
DROP FUNCTION IF EXISTS public.funcao_manud_bd_lista_conexoes_ativas();
```

---

## 🗂 Metadados

- **Função:** funcao_manud_bd_lista_conexoes_ativas  
- **Versão:** 1.0  
- **Status:** ![status](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 18/05/2025 18:45  

---

## 🔎 Index

```html
<li><a href="documentacao_funcao_manud_bd_lista_conexoes_ativas.html" target="_blank">funcao_manud_bd_lista_conexoes_ativas</a></li>
```