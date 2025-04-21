
# 📘 Documentação Técnica - `funcao_valida_datas_nota_cab`

Esta função em PL/pgSQL foi criada para garantir a consistência das datas nos documentos fiscais da tabela `nota_cab`. Abaixo estão descritas as regras de negócio aplicadas, bem como o código completo da função para versionamento em GitHub.

---

## 📌 Informações Gerais

- **Nome da função:** `funcao_valida_datas_nota_cab`
- **Schema:** `public`
- **Tipo:** Trigger Function
- **Data de criação/revisão:** 20/04/2025
- **Banco de dados:** PostgreSQL 14+

---

## 🔍 Regras de Validação

A função valida os seguintes cenários:

1. **Data de emissão (`notcab_dhemi`)**
   - ❌ Não pode ser maior que a data atual.

2. **Datas de saída/entrada (`notcab_dhsaient`)**
   - ❌ Não podem ser anteriores à data de emissão.

3. **Data de cancelamento (`notcab_dt_cancelamento`)**
   - ❌ Não pode ser anterior à emissão.
   - ❌ Não pode ser maior que a data atual.
   - ❌ Não pode existir se já houver entrega ou coleta informada.

4. **Data de entrega (`notcab_dt_entrega`)**
   - ❌ Não pode ser anterior à emissão.
   - ❌ Não pode ser maior que a data atual.

5. **Data de coleta (`notcab_dt_coleta`)**
   - ❌ Não pode ser anterior à emissão.
   - ❌ Não pode ser maior que a data atual.
   - ❌ Não pode ser maior que a data de entrega.

---

## 💾 Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_datas_nota_cab()
RETURNS trigger AS
$$
BEGIN
    IF NEW.notcab_dhemi::DATE > CURRENT_DATE THEN
        RAISE EXCEPTION 
            'Data de emissão (%) não pode ser maior que a data atual (%)', 
            NEW.notcab_dhemi::DATE, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dhsaient IS NOT NULL AND NEW.notcab_dhsaient < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de saída/entrada (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dhsaient, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de cancelamento (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dt_cancelamento, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_entrega < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de entrega (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dt_entrega, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_coleta < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de coleta (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dt_coleta, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de cancelamento (%) não pode ser maior que a data atual (%)', 
            NEW.notcab_dt_cancelamento, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_entrega > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de entrega (%) não pode ser maior que a data atual (%)', 
            NEW.notcab_dt_entrega, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_coleta > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de coleta (%) não pode ser maior que a data atual (%)', 
            NEW.notcab_dt_coleta, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND 
       NEW.notcab_dt_entrega IS NOT NULL AND 
       NEW.notcab_dt_coleta > NEW.notcab_dt_entrega THEN
        RAISE EXCEPTION 'A data de coleta (%) não pode ser maior que a data de entrega (%)',
            NEW.notcab_dt_coleta, NEW.notcab_dt_entrega;
    END IF;

    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_cancelamento IS NOT NULL THEN
        RAISE EXCEPTION 'Não é permitido informar a data de cancelamento (%) quando a data de entrega (%) está preenchida',
            NEW.notcab_dt_cancelamento, NEW.notcab_dt_entrega;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_cancelamento IS NOT NULL THEN
        RAISE EXCEPTION 'Não é permitido informar a data de cancelamento (%) quando a data de coleta (%) está preenchida',
            NEW.notcab_dt_cancelamento, NEW.notcab_dt_coleta;
    END IF;

    RETURN NEW;
END;
$$
LANGUAGE plpgsql
VOLATILE
COST 100;
```

---

## 🧪 Sugestão de Testes

- Inserir nota com data de emissão futura → Deve falhar.
- Inserir data de coleta anterior à emissão → Deve falhar.
- Informar entrega e depois tentar cancelar → Deve falhar.
- Inserir todos os campos com datas válidas → Deve funcionar.

---

## 🧠 Observações

- Ideal para ser aplicada via trigger em `nota_cab`.
- Reutilizável em múltiplos contextos fiscais.
- Pode ser expandida para aceitar parametrização futura via configuração.

