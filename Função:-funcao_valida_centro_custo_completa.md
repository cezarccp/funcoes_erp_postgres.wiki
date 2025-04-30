
# Documentação Técnica - funcao_valida_centro_custo_completa

## 🧠 Objetivo

Garantir integridade dos dados em `fin_centro_custo`, protegendo centros de custo fixos e evitando nomes duplicados.

---

## 🔐 Regras Aplicadas

- **DELETE** → Bloqueado se `custo_fixo = true`
- **UPDATE** → Bloqueado se `custo_fixo = true`
- **INSERT/UPDATE** → Valida nome duplicado

---

## 💡 Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_centro_custo_completa()
RETURNS trigger AS $$
DECLARE
    v_id_existente INTEGER;
BEGIN
    IF TG_OP = 'DELETE' THEN
        IF OLD.custo_fixo THEN
            RAISE EXCEPTION 
                'Não é permitido excluir centros de custo fixos (ID: %)', OLD.id
                USING HINT = 'Centros de custo fixos são usados em relatórios e não podem ser excluídos.';
        END IF;
        RETURN OLD;
    END IF;

    IF TG_OP = 'UPDATE' THEN
        IF OLD.custo_fixo THEN
            RAISE EXCEPTION 
                'Não é permitido alterar centros de custo fixos (ID: %)', OLD.id
                USING HINT = 'Centros de custo fixos são usados em relatórios e não podem ser alterados.';
        END IF;
    END IF;

    IF (TG_OP = 'INSERT' OR TG_OP = 'UPDATE') AND NEW.nome IS NOT NULL THEN
        SELECT id INTO v_id_existente
        FROM public.fin_centro_custo
        WHERE nome = NEW.nome AND id IS DISTINCT FROM NEW.id
        LIMIT 1;

        IF FOUND THEN
            RAISE EXCEPTION 
                'Já existe um centro de custo com o nome: "%" e ID: %', NEW.nome, v_id_existente
                USING HINT = 'Escolha outro nome ou edite o registro existente.';
        END IF;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
