
# Documentação Técnica - funcao_valida_duplicidade_canal_venda

## 🧠 Objetivo

Evitar a duplicidade de nomes na tabela `canal_venda` durante operações de INSERT ou UPDATE.

---

## 💡 Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_duplicidade_canal_venda()
RETURNS trigger AS $$
DECLARE
    v_id_existente INTEGER;
BEGIN
    IF NEW.nome IS NOT NULL THEN
        SELECT id INTO v_id_existente
        FROM public.canal_venda
        WHERE nome = NEW.nome
          AND id IS DISTINCT FROM NEW.id
        LIMIT 1;

        IF FOUND THEN
            RAISE EXCEPTION 
                'Já existe um canal de venda com o nome: "%" e ID: %', NEW.nome, v_id_existente
                USING HINT = 'Escolha um nome diferente ou edite o canal já existente com esse nome!';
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
