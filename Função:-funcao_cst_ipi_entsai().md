
# Documentação Técnica - funcao_cst_ipi_entsai

## 📘 Descrição

Esta função trigger define automaticamente o campo `cstipi_entsai` com base no código CST IPI (`cstipi_ipi`):

- CST >= '50' → define como `'S'` (Saída)
- CST < '50' → define como `'E'` (Entrada)

---

## 💡 Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_cst_ipi_entsai()
RETURNS trigger AS $$
BEGIN
  IF NEW.cstipi_ipi IS NOT NULL THEN
    IF NEW.cstipi_ipi >= '50' THEN
      NEW.cstipi_entsai := 'S';
    ELSE
      NEW.cstipi_entsai := 'E';
    END IF;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧪 Exemplo de Trigger

```sql
CREATE TRIGGER tg_define_entsai
BEFORE INSERT OR UPDATE ON public.item_fiscal
FOR EACH ROW
EXECUTE FUNCTION public.funcao_cst_ipi_entsai();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
