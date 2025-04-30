
# Documentação Técnica - funcao_proibi_update

## 🛡️ Descrição

Função de trigger que **proíbe alterações** (UPDATE) em registros de tabelas críticas do sistema, como parametrizações, tabelas de controle e definições.

---

## 💡 Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_proibi_update()
RETURNS trigger AS $$
BEGIN
    RAISE EXCEPTION 'Não é permitida alteração de registros nesta tabela.'
        USING HINT = 'Esta tabela possui relacionamentos cruciais. Alterar dados pode comprometer o funcionamento do sistema!';
    RETURN OLD;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## ⚙️ Exemplo de Trigger

```sql
CREATE TRIGGER tg_funcao_proibi_update
BEFORE UPDATE ON public.tabela_configuracao
FOR EACH ROW
EXECUTE FUNCTION public.funcao_proibi_update();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
