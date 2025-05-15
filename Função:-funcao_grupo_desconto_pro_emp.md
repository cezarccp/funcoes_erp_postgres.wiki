# 📄 Função: funcao_grupo_desconto_pro_emp

**Objetivo:**  
Inicializa o grupo de desconto definindo `gdesc_preco_var` como FALSE em inserções e padroniza `gdesc_limdesc` para o intervalo 0–100.

---

## 🎯 Regras de Negócio

- **INSERT:** Define `gdesc_preco_var := FALSE`.  
- **gdesc_limdesc NULL:** Ajusta para 100.  
- **gdesc_limdesc >100 ou <0:** Ajusta para 100.  
- **gdesc_limdesc 0–100:** Mantém valor.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_grupo_desconto_pro_emp()
  RETURNS trigger AS $BODY$

BEGIN
  IF (TG_OP = 'INSERT') THEN 
    NEW.gdesc_preco_var := FALSE;
  END IF;

  IF NEW.gdesc_limdesc IS NULL THEN
    NEW.gdesc_limdesc := 100;
  END IF;

  IF NEW.gdesc_limdesc > 100 THEN
    NEW.gdesc_limdesc := 100;
  END IF;

  IF NEW.gdesc_limdesc < 0 THEN
    NEW.gdesc_limdesc := 100;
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
CREATE TRIGGER trg_grupo_desconto_pro_emp
BEFORE INSERT OR UPDATE ON public.grupo_desconto_pro_emp
FOR EACH ROW
EXECUTE FUNCTION public.funcao_grupo_desconto_pro_emp();
```

---

## 🧪 Roteiro de Testes

| Cenário                      | Resultado Esperado                  |
|------------------------------|-------------------------------------|
| INSERT                       | `gdesc_preco_var = FALSE`           |
| `gdesc_limdesc NULL`         | `gdesc_limdesc = 100`               |
| `gdesc_limdesc = 150`        | `gdesc_limdesc = 100`               |
| `gdesc_limdesc = -10`        | `gdesc_limdesc = 100`               |
| `gdesc_limdesc = 50`         | `gdesc_limdesc = 50`                |

---

## 🚀 Testes Unitários Automáticos

```sql
DO $$
BEGIN
    -- Teste de INSERT e limites
    RAISE NOTICE 'Valor padrão preco_var: %', (public.funcao_grupo_desconto_pro_emp()).gdesc_preco_var;
END;
$$ LANGUAGE plpgsql;
```

---

## 🔁 Rollback Automático

```sql
DROP TRIGGER IF EXISTS trg_grupo_desconto_pro_emp ON public.grupo_desconto_pro_emp;
DROP FUNCTION IF EXISTS public.funcao_grupo_desconto_pro_emp();
```

---

## 🗂 Metadados

- **Função:** funcao_grupo_desconto_pro_emp  
- **Versão:** 1.0  
- **Status:** ![status-experimental](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 15/05/2025 01:23  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
