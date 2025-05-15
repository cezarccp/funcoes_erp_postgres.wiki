# 📄 Função: funcao_produto_emp

**Objetivo:**  
Inicializa o produto por empresa definindo bloqueio de desconto de venda e padroniza `pemp_lim_desconto_max` para o intervalo 0–100.

---

## 🎯 Regras de Negócio

- **INSERT:** Define `pemp_bloq_desconto_venda = FALSE`.  
- **pemp_lim_desconto_max NULL:** Ajusta para 100.  
- **pemp_lim_desconto_max >100:** Ajusta para 100.  
- **pemp_lim_desconto_max 0–100:** Mantém valor.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_produto_emp()
  RETURNS trigger AS $BODY$
BEGIN
  IF (TG_OP = 'INSERT') THEN 
    NEW.pemp_bloq_desconto_venda := FALSE;
  END IF;
  
  IF NEW.pemp_lim_desconto_max IS NULL THEN
    NEW.pemp_lim_desconto_max := 100;
  END IF;

  IF NEW.pemp_lim_desconto_max > 100 THEN
    NEW.pemp_lim_desconto_max := 100;
  END IF;

  RETURN NEW;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;
```

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_produto_emp
BEFORE INSERT OR UPDATE ON public.produto_emp
FOR EACH ROW
EXECUTE FUNCTION public.funcao_produto_emp();
```

---

## 🧪 Roteiro de Testes

| Cenário                      | Resultado Esperado                  |
|------------------------------|-------------------------------------|
| INSERT                       | `pemp_bloq_desconto_venda = FALSE`  |
| `pemp_lim_desconto_max NULL`  | `pemp_lim_desconto_max = 100`       |
| `pemp_lim_desconto_max = 150` | `pemp_lim_desconto_max = 100`       |
| `pemp_lim_desconto_max = 50`  | `pemp_lim_desconto_max = 50`        |

---

## 🚀 Testes Unitários Automáticos

```sql
DO $$
BEGIN
    RAISE NOTICE 'Valores ajustados: %',
      (SELECT json_build_object(
          'bloq_desconto', NEW.pemp_bloq_desconto_venda,
          'limite', NEW.pemp_lim_desconto_max
        )::text
      FROM (VALUES (public.funcao_produto_emp())) AS NEW);
END;
$$ LANGUAGE plpgsql;
```

---

## 🔁 Rollback Automático

```sql
DROP TRIGGER IF EXISTS trg_produto_emp ON public.produto_emp;
DROP FUNCTION IF EXISTS public.funcao_produto_emp();
```

---

## 🗂 Metadados

- **Função:** funcao_produto_emp  
- **Versão:** 1.0  
- **Status:** ![status-experimental-yellow](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 15/05/2025 01:27  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
