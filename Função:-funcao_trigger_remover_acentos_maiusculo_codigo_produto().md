
# Documentação Técnica - funcao_trigger_remover_acentos_maiusculo_codigo_produto

## ✨ Descrição

Função de trigger para remover acentos e aplicar letras maiúsculas automaticamente nos campos `prod_codigo` e `prod_cod_ant`.

---

## 💡 Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_trigger_remover_acentos_maiusculo_codigo_produto()
RETURNS trigger AS $$
BEGIN
  IF NEW.prod_codigo IS NOT NULL THEN
    NEW.prod_codigo := funcao_remover_acentos_maiusculo(NEW.prod_codigo);
  END IF;

  IF NEW.prod_cod_ant IS NOT NULL THEN
    NEW.prod_cod_ant := funcao_remover_acentos_maiusculo(NEW.prod_cod_ant);
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## ⚙️ Exemplo de Trigger

```sql
CREATE TRIGGER tg_padroniza_codigo_produto
BEFORE INSERT OR UPDATE ON public.produto
FOR EACH ROW
EXECUTE FUNCTION public.funcao_trigger_remover_acentos_maiusculo_codigo_produto();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
