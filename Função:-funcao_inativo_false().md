
# Documentação Técnica - funcao_inativo_false

## 🔎 Descrição

Função de trigger que define automaticamente o campo `inativo` como `false` em operações de INSERT.

---

## 💡 Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_inativo_false()
RETURNS trigger AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.inativo := false;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## ⚙️ Exemplo de Trigger

```sql
CREATE TRIGGER tg_funcao_inativo_false
BEFORE INSERT ON public.sua_tabela
FOR EACH ROW
EXECUTE FUNCTION public.funcao_inativo_false();
```

---

## 📌 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
