
# Documentação Técnica - funcao_valida_plano_contas_completa

## 🧠 Descrição

Trigger que protege o plano de contas contra exclusões e alterações indevidas, além de impedir duplicidades por nome, código estruturado ou níveis N1-N2-N3.

---

## 💡 Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_plano_contas_completa()
RETURNS trigger AS $$
-- (código omitido por brevidade - igual ao HTML)
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## ⚙️ Exemplo de Trigger

```sql
CREATE TRIGGER tg_valida_plano_contas_completa
BEFORE INSERT OR UPDATE OR DELETE ON public.plano_contas
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_plano_contas_completa();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
