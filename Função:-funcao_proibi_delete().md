
# Documentação Técnica - funcao_proibi_delete

## 🛡️ Descrição

Função de trigger que **proíbe a exclusão de registros** em tabelas críticas do sistema. Ideal para proteger dados com vínculo fiscal, contábil, histórico ou de produção.

---

## 💡 Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_proibi_delete()
RETURNS trigger AS $$
BEGIN
    RAISE EXCEPTION 'Não é permitida a exclusão de registros nesta tabela.'
        USING HINT = 'Esta tabela possui relacionamentos cruciais. Excluir dados pode comprometer o funcionamento do sistema!';
    RETURN OLD;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🔗 Exemplo de Trigger

```sql
CREATE TRIGGER tg_funcao_proibi_delete
BEFORE DELETE ON public.tabela_critica
FOR EACH ROW
EXECUTE FUNCTION public.funcao_proibi_delete();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
