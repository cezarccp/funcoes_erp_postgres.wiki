
# Documentação Técnica - funcao_valida_duplicidade_colaborador_meta

## 🧠 Objetivo

Evitar que um colaborador tenha mais de uma meta cadastrada no mesmo ano e mês.

---

## 💡 Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_duplicidade_colaborador_meta()
RETURNS trigger AS $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM public.colaborador_meta
        WHERE colabmet_colaborador_id = NEW.colabmet_colaborador_id
          AND colabmet_ano = NEW.colabmet_ano
          AND colabmet_mes = NEW.colabmet_mes
          AND id != NEW.id
    ) THEN
        RAISE EXCEPTION 'Já existe uma meta cadastrada para este colaborador no ano e mês informados.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
