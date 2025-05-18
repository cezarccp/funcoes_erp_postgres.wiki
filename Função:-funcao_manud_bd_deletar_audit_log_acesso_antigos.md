# 📄 Função: funcao_manud_bd_deletar_audit_log_acesso_antigos

**Objetivo:**  
Remover registros da tabela `audit_log_acesso` com mais de 3 meses e exibir quantidade deletada.

---

## 🎯 Regras de Negócio

- ❌ Não atua em registros com menos de 3 meses.  
- ✅ Deleta registros em `logaces_entrada` ou `logaces_saida` anteriores a `NOW() - INTERVAL '3 month'`.  
- ✅ Emite `NOTICE` indicando quantos registros foram removidos e o horário atual.  

---

## 🧠 Detalhamento do Funcionamento

1. Realiza `DELETE` nos logs antigos (>= 3 meses).  
2. Captura número de linhas deletadas via `GET DIAGNOSTICS qtd_deletados = ROW_COUNT`.  
3. Emite `NOTICE '% registros deletados às %', qtd_deletados, now()`.  

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_manud_bd_deletar_audit_log_acesso_antigos()
  RETURNS void AS $$
DECLARE
  qtd_deletados INTEGER;
BEGIN
  DELETE FROM public.audit_log_acesso
  WHERE logaces_entrada < NOW() - INTERVAL '3 month'
     OR logaces_saida < NOW() - INTERVAL '3 month';

  GET DIAGNOSTICS qtd_deletados = ROW_COUNT;
  RAISE NOTICE '% registros deletados às %', qtd_deletados, now();
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;

ALTER FUNCTION public.funcao_manud_bd_deletar_audit_log_acesso_antigos() OWNER TO postgres;

COMMENT ON FUNCTION public.funcao_manud_bd_deletar_audit_log_acesso_antigos() IS
  'Finalidade:
- Limpar logs de acesso e ações com mais de 3 meses da tabela audit_log_acesso
12/05/2025: testado e funcionando';
```

---

## 🧪 Roteiro de Testes

| Condição                         | Ação Esperada                                  | Exemplo SQL                                      |
|----------------------------------|------------------------------------------------|--------------------------------------------------|
| Logs > 3 meses                   | Registros removidos e `NOTICE` com quantidade  | `SELECT funcao_manud_bd_deletar_audit_log_acesso_antigos();` |
| Apenas logs recentes             | Nenhum registro removido                       | Mesmo `SELECT`                                   |
| Múltiplas execuções              | Idempotência, sem erro                         | Mesmo `SELECT`                                   |

---

## 🔁 Rollback

```sql
DROP FUNCTION IF EXISTS public.funcao_manud_bd_deletar_audit_log_acesso_antigos();
```

---

## 🗂 Metadados

- **Função:** funcao_manud_bd_deletar_audit_log_acesso_antigos  
- **Versão:** 1.0  
- **Status:** ![status](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 18/05/2025 18:30  

---

## 🔎 Index

```html
<li><a href="documentacao_funcao_manud_bd_deletar_audit_log_acesso_antigos.html" target="_blank">funcao_manud_bd_deletar_audit_log_acesso_antigos</a></li>
```