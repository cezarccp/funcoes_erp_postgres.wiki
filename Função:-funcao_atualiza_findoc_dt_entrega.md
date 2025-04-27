
# Documentação Técnica - funcao_atualiza_findoc_dt_entrega

## Função de Trigger e Exemplos de Teste

---

## 📄 Descrição

Atualiza a data de entrega de mercadorias no documento financeiro (`fin_documento`) baseada na nota fiscal recebida (`nota_cab`).

---

## 🛠️ Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_atualiza_findoc_dt_entrega()
RETURNS trigger AS $$
BEGIN
    UPDATE fin_documento
    SET findoc_dt_entrega_mercadoria = NEW.notcab_dt_entrega
    WHERE findoc_id_notafiscal = NEW.id;

    RAISE NOTICE 'data de entrega atualizada -> %', NEW.notcab_dt_entrega;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🔥 Código da Trigger

```sql
CREATE TRIGGER "tg_funcao_atualiza_findoc_dt_entrega" 
AFTER UPDATE OF "notcab_dt_entrega" ON "public"."nota_cab"
FOR EACH ROW
WHEN ((old.notcab_dt_entrega IS DISTINCT FROM new.notcab_dt_entrega))
EXECUTE PROCEDURE public.funcao_atualiza_findoc_dt_entrega();
```

---

## 🧪 Exemplos de Teste

```sql
-- Exemplo de UPDATE para disparar a trigger
UPDATE nota_cab
SET notcab_dt_entrega = CURRENT_DATE
WHERE id = 123;
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 27/04/2025 19:28  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
