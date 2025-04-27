
# Documentação Técnica - funcao_atualiza_findoc_dt_cancelamento

## Função de Trigger e Exemplos de Teste

---

## 📄 Descrição

Atualiza a data de cancelamento e o status de ativo/inativo no documento financeiro (`fin_documento`) baseado na atualização da nota fiscal (`nota_cab`).

---

## 🛠️ Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_atualiza_findoc_dt_cancelamento()
RETURNS trigger AS $$
BEGIN
    IF NEW.notcab_dt_cancelamento IS DISTINCT FROM OLD.notcab_dt_cancelamento THEN
        UPDATE fin_documento
        SET findoc_dt_cancelamento = NEW.notcab_dt_cancelamento,
            inativo = CASE 
                          WHEN NEW.notcab_dt_cancelamento IS NULL OR NEW.notcab_dt_cancelamento = '0001-01-01' 
                          THEN FALSE 
                          ELSE TRUE 
                      END
        WHERE findoc_id_notafiscal = NEW.id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🔥 Código da Trigger

```sql
CREATE TRIGGER "tg_funcao_atualiza_findoc_dt_cancelamento" 
AFTER UPDATE OF "notcab_dt_cancelamento" ON "public"."nota_cab"
FOR EACH ROW
WHEN ((old.notcab_dt_cancelamento IS DISTINCT FROM new.notcab_dt_cancelamento))
EXECUTE PROCEDURE public.funcao_atualiza_findoc_dt_cancelamento();
```

---

## 🧪 Exemplos de Teste

```sql
-- Exemplo de UPDATE para disparar a trigger
UPDATE nota_cab
SET notcab_dt_cancelamento = CURRENT_DATE
WHERE id = 123;

-- Exemplo de remoção de cancelamento
UPDATE nota_cab
SET notcab_dt_cancelamento = NULL
WHERE id = 123;
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 27/04/2025 19:58  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
