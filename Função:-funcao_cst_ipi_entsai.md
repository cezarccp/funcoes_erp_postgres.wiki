# 📄 Função: funcao_cst_ipi_entsai

**Objetivo:**  
Define automaticamente o campo `cstipi_entsai` como 'E' (Entrada) ou 'S' (Saída)
com base no valor do código CST de IPI (`cstipi_ipi`): CST ≥ '50' → saída; CST < '50' → entrada.

---

## 🎯 Regras de Negócio

- Se `cstipi_ipi` for NULL, não altera `cstipi_entsai`.  
- CST ≥ '50' → `cstipi_entsai = 'S'`.  
- CST < '50' → `cstipi_entsai = 'E'`.  

---

## ⚙️ Código SQL da Função

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_cst_ipi_entsai()
  RETURNS trigger AS $BODY$
BEGIN
  -- 29/04/2025 - Cezar
  -- Esta função define automaticamente se a operação é de Entrada (E) ou Saída (S)
  -- com base no código CST de IPI:
  -- - CST >= '50' indica operações de SAÍDA
  -- - CST <  '50' indica operações de ENTRADA

  IF NEW.cstipi_ipi IS NOT NULL THEN
    IF NEW.cstipi_ipi >= '50' THEN
      NEW.cstipi_entsai := 'S';
    ELSE
      NEW.cstipi_entsai := 'E';
    END IF;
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
CREATE TRIGGER trg_cst_ipi_entsai
BEFORE INSERT OR UPDATE ON public.cst_ipi
FOR EACH ROW
EXECUTE FUNCTION public.funcao_cst_ipi_entsai();
```

---

## 🧪 Roteiro de Testes

| Condição                            | Ação Esperada                               |
|-------------------------------------|----------------------------------------------|
| `cstipi_ipi = NULL`                 | Não altera `cstipi_entsai`                  |
| `cstipi_ipi < '50'` (e.g., '49')    | `cstipi_entsai = 'E'`                       |
| `cstipi_ipi ≥ '50'` (e.g., '50')    | `cstipi_entsai = 'S'`                       |
| `cstipi_ipi = '99'`                 | `cstipi_entsai = 'S'`                       |

---

## 🔁 Rollback Automático para Trigger

```sql
DROP TRIGGER IF EXISTS trg_cst_ipi_entsai ON public.cst_ipi;
```

---

## 🗂 Metadados

- **Função:** funcao_cst_ipi_entsai  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 14/05/2025  

---

## 🔎 Index

Esta função será adicionada ao `index_com_busca.html` sob o grupo **Funções**, em ordem alfabética.
