
# Documentação Técnica - funcao_ed_codigo_contabil

## 📘 Descrição

Função de trigger que monta automaticamente o campo `plc_codcta_ed` a partir dos níveis `plc_codcta_n1`, `plc_codcta_n2` e `plc_codcta_n3`.

Ela também define:
- `plc_tipo_conta`: `'S'` (sintética) ou `'A'` (analítica)
- `plc_grau_conta`: 1, 2 ou 3
- `plc_tipo_movimento`: `'+'` para receitas (`N1 = 1`), `'-'` para despesas (`N1 = 2`)

---

## 💡 Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_ed_codigo_contabil()
RETURNS trigger AS $$
BEGIN
  IF NEW.plc_codcta_n1 >= 1 THEN
    NEW.plc_codcta_ed := NEW.plc_codcta_n1::text;
    NEW.plc_tipo_conta := 'S';
    NEW.plc_grau_conta := 1;
  END IF;

  IF NEW.plc_codcta_n2 >= 1 THEN
    NEW.plc_codcta_ed := NEW.plc_codcta_n1::text || '.' || to_char(NEW.plc_codcta_n2, 'FM09');
    NEW.plc_tipo_conta := 'S';
    NEW.plc_grau_conta := 2;
  END IF;

  IF NEW.plc_codcta_n3 >= 1 THEN
    NEW.plc_codcta_ed := NEW.plc_codcta_n1::text || '.' || to_char(NEW.plc_codcta_n2, 'FM09') || '.' || to_char(NEW.plc_codcta_n3, 'FM009');
    NEW.plc_tipo_conta := 'A';
    NEW.plc_grau_conta := 3;
  END IF;

  IF NEW.plc_codcta_n1 = 1 THEN
    NEW.plc_tipo_movimento := '+';
  ELSIF NEW.plc_codcta_n1 = 2 THEN
    NEW.plc_tipo_movimento := '-';
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## ⚙️ Exemplo de Trigger

```sql
CREATE TRIGGER tg_funcao_ed_codigo_contabil
BEFORE INSERT OR UPDATE ON public.plano_contas
FOR EACH ROW
EXECUTE FUNCTION public.funcao_ed_codigo_contabil();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
