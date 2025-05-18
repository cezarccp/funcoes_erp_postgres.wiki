# 📄 Função: funcao_manud_bd_derruba_conexoes_antigas

**Objetivo:**  
Encerrar conexões ativas no banco atual cujo tempo de duração excede o valor em minutos passado como parâmetro, liberando recursos para manutenção e administração.

---

## 🎯 Regras de Negócio

- ❌ Não derrubar a conexão atual (`pg_backend_pid()`).
- ❌ Considerar apenas sessões do mesmo banco.
- ✅ Para cada sessão que exceder o intervalo, emitir `NOTICE` e finalizar com `pg_terminate_backend`.

---

## 🧠 Detalhamento do Funcionamento

1. Recebe `minutos` (int4) e cria `tempo_limite` via `make_interval(mins => minutos)`.
2. Varre `pg_stat_activity`, filtrando pelo banco corrente, PID diferente do atual e tempo de conexão maior que `tempo_limite`.
3. Para cada registro, lança um `NOTICE` com PID, usuário e data de conexão, e chama `pg_terminate_backend(r.pid)`.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_manud_bd_derruba_conexoes_antigas(minutos int4)
  RETURNS void AS $$
DECLARE
    r RECORD;
    tempo_limite INTERVAL := make_interval(mins => minutos);
BEGIN
    FOR r IN 
        SELECT pid, usename, backend_start
        FROM pg_stat_activity
        WHERE datname = current_database()
          AND pid <> pg_backend_pid()
          AND now() - backend_start > tempo_limite
    LOOP
        RAISE NOTICE 'Encerrando PID % do usuário % conectado desde %', r.pid, r.usename, r.backend_start;
        PERFORM pg_terminate_backend(r.pid);
    END LOOP;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;

ALTER FUNCTION public.funcao_manud_bd_derruba_conexoes_antigas(int4) OWNER TO postgres;

COMMENT ON FUNCTION public.funcao_manud_bd_derruba_conexoes_antigas(int4)
  IS 'Função para derrubar conexões no banco com tempo de duração maior que os minutos passados por parâmetro
exemplo: SELECT funcao_manud_bd_derruba_conexoes_antigas(30);
18/05/2025: testado e funcionando';
```

---

## 🧪 Roteiro de Testes

| Condição                                      | Ação Esperada                                     | Exemplo SQL                                               |
|-----------------------------------------------|---------------------------------------------------|-----------------------------------------------------------|
| Todas conexões (exceto atual)                 | NOTICE e encerramento de sessões                  | `SELECT funcao_manud_bd_derruba_conexoes_antigas(0);`     |
| Nenhuma acima de 60 min                       | Sem NOTICE, sem encerramento                      | `SELECT funcao_manud_bd_derruba_conexoes_antigas(60);`    |
| Chamadas subsequentes sem conexões antigas    | Sem erros, sem NOTICEs                            | Repetir o SELECT anterior                                 |
| Manter sessão atual ativa                     | Conexão não deve ser encerrada                    | Verificar com `pg_backend_pid()` antes e depois           |

---

## 🔁 Rollback

```sql
DROP FUNCTION IF EXISTS public.funcao_manud_bd_derruba_conexoes_antigas(int4);
```

---

## 🗂 Metadados

- **Função:** funcao_manud_bd_derruba_conexoes_antigas  
- **Versão:** 1.0  
- **Status:** ![badge](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 18/05/2025 18:26  

---

## 🔎 Index

```html
<li><a href="documentacao_funcao_manud_bd_derruba_conexoes_antigas.html" target="_blank">funcao_manud_bd_derruba_conexoes_antigas</a></li>
```
