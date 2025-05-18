# 📄 Função: funcao_manud_bd_deletar_temp_usuario_antigos

**Objetivo:**  
Remover registros da tabela `temp_usuario` com mais de 1 mês e exibir quantidade deletada.

---

## 🎯 Regras de Negócio

- ❌ Não atua em registros com menos de 1 mês.  
- ✅ Deleta registros onde `usuario_data_insert < NOW() - INTERVAL '1 month'`.  
- ✅ Emite `NOTICE` indicando quantos registros foram removidos e o horário atual.  

---

## 🧠 Detalhamento do Funcionamento

1. Realiza `DELETE FROM public.temp_usuario` nos registros antigos (>= 1 mês).  
2. Captura número de linhas deletadas via `GET DIAGNOSTICS qtd_deletados = ROW_COUNT`.  
3. Emite `NOTICE '% registros deletados às %', qtd_deletados, now()`.  

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_manud_bd_deletar_temp_usuario_antigos()
  RETURNS void AS $$
DECLARE
  qtd_deletados INTEGER;
BEGIN
  DELETE FROM public.temp_usuario
  WHERE usuario_data_insert < NOW() - INTERVAL '1 month';

  GET DIAGNOSTICS qtd_deletados = ROW_COUNT;
  RAISE NOTICE '% registros deletados às %', qtd_deletados, now();
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;

ALTER FUNCTION public.funcao_manud_bd_deletar_temp_usuario_antigos() OWNER TO postgres;

COMMENT ON FUNCTION public.funcao_manud_bd_deletar_temp_usuario_antigos() IS
  'Finalidade:
- Limpar registros da tabela temp_usuario com mais de 1 mês
12/05/2025: testado e funcionando';
```

---

## 🧪 Roteiro de Testes

| Condição                         | Ação Esperada                                  | Exemplo SQL                                      |
|----------------------------------|------------------------------------------------|--------------------------------------------------|
| Registros > 1 mês                | Remoção e `NOTICE` com quantidade              | `SELECT funcao_manud_bd_deletar_temp_usuario_antigos();` |
| Apenas registros recentes        | Nenhum registro removido                       | Mesmo `SELECT`                                   |
| Múltiplas execuções              | Idempotência, sem erro                         | Mesmo `SELECT`                                   |

---

## 🔁 Rollback Automático

```sql
DROP FUNCTION IF EXISTS public.funcao_manud_bd_deletar_temp_usuario_antigos();
```

---

## 🗂 Metadados

- **Função:** funcao_manud_bd_deletar_temp_usuario_antigos  
- **Versão:** 1.0  
- **Status:** ![status](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 18/05/2025 18:40  

---

## 🔎 Index

```html
<li><a href="documentacao_funcao_manud_bd_deletar_temp_usuario_antigos.html" target="_blank">funcao_manud_bd_deletar_temp_usuario_antigos</a></li>
```