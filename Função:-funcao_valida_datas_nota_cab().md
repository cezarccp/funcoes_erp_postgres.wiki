# 📄 Função: funcao_valida_datas_nota_cab

**Objetivo:** Garantir integridade das datas fiscais na tabela `nota_cab`, bloqueando inconsistências como datas futuras, inválidas ou conflitos lógicos entre entrega, coleta e cancelamento.

---

## 🎯 Regras de Negócio

- ❌ Nenhuma data pode ser preenchida se a data de emissão for nula ou inválida.
- ❌ Nenhuma data pode ser anterior à emissão.
- ❌ Nenhuma data pode ser futura.
- ❌ Coleta não pode ser posterior à entrega.
- ❌ Cancelamento não pode coexistir com entrega ou coleta.

---

## 🧠 Detalhamento do Funcionamento

1. Valida se `notcab_dhemi` é nula ou inválida.
2. Impede preenchimento de datas complementares se a emissão for inválida.
3. Verifica se as datas são anteriores à emissão.
4. Impede valores futuros.
5. Garante que coleta não venha após entrega.
6. Bloqueia cancelamento quando entrega ou coleta estão preenchidas.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION "public"."funcao_valida_datas_nota_cab"()
  RETURNS "pg_catalog"."trigger" AS $BODY$
DECLARE
    v_data_emissao_invalida BOOLEAN;
BEGIN
    v_data_emissao_invalida := (
        NEW.notcab_dhemi IS NULL OR
        NEW.notcab_dhemi::DATE < DATE '0001-01-02'
    );

    IF v_data_emissao_invalida THEN
        IF NEW.notcab_dhsaient IS NOT NULL THEN
            RAISE EXCEPTION 'Data de saída/entrada não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão esta preenchid';
        END IF;
        IF NEW.notcab_dt_entrega IS NOT NULL THEN
            RAISE EXCEPTION 'Data de entrega não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão esta preenchid';
        END IF;
        IF NEW.notcab_dt_coleta IS NOT NULL THEN
            RAISE EXCEPTION 'Data de coleta não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão esta preenchid';
        END IF;
        IF NEW.notcab_dt_cancelamento IS NOT NULL THEN
            RAISE EXCEPTION 'Data de cancelamento não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão esta preenchid';
        END IF;
    END IF;

    IF NEW.notcab_dhemi::DATE > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de emissão (%) não pode ser maior que a data atual (%)',
            NEW.notcab_dhemi::DATE, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dhsaient IS NOT NULL AND NEW.notcab_dhsaient::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de saída/entrada (%) não pode ser anterior à data de emissão (%)',
            NEW.notcab_dhsaient, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de cancelamento (%) não pode ser anterior à data de emissão (%)',
            NEW.notcab_dt_cancelamento::DATE, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_entrega < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de entrega (%) não pode ser anterior à data de emissão (%)',
            NEW.notcab_dt_entrega, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_coleta::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de coleta (%) não pode ser anterior à data de emissão (%)',
            NEW.notcab_dt_coleta, NEW.notcab_dhemi::DATE;
    END IF;

    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento::DATE > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de cancelamento (%) não pode ser maior que a data atual (%)',
            NEW.notcab_dt_cancelamento, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_entrega::DATE > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de entrega (%) não pode ser maior que a data atual (%)',
            NEW.notcab_dt_entrega, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_coleta::DATE > CURRENT_DATE THEN
        RAISE EXCEPTION 'Data de coleta (%) não pode ser maior que a data atual (%)',
            NEW.notcab_dt_coleta, CURRENT_DATE;
    END IF;

    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_coleta::DATE > NEW.notcab_dt_entrega::DATE THEN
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
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;
    v_data_emissao_invalida BOOLEAN;
BEGIN
    v_data_emissao_invalida := (
        NEW.notcab_dhemi IS NULL OR
        NEW.notcab_dhemi::DATE < DATE '0001-01-02'
    );

    IF v_data_emissao_invalida THEN
        IF NEW.notcab_dhsaient IS NOT NULL THEN
            RAISE EXCEPTION 'Data de saída/entrada não pode ser informada...';
        END IF;
        IF NEW.notcab_dt_entrega IS NOT NULL THEN
            RAISE EXCEPTION 'Data de entrega não pode ser informada...';
        END IF;
        IF NEW.notcab_dt_coleta IS NOT NULL THEN
            RAISE EXCEPTION 'Data de coleta não pode ser informada...';
        END IF;
        IF NEW.notcab_dt_cancelamento IS NOT NULL THEN
            RAISE EXCEPTION 'Data de cancelamento não pode ser informada...';
        END IF;
    END IF;

    -- Demais verificações conforme descritas no HTML
    RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_valida_datas_nota_cab
BEFORE INSERT OR UPDATE ON nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_datas_nota_cab();
```

---

## 🧪 Roteiro de Testes

| Condição Testada | Ação Esperada | Exemplo SQL |
|------------------|----------------|--------------|
| Emissão nula  | RAISE EXCEPTION | `INSERT INTO nota_cab (notcab_dhemi, notcab_dt_entrega) VALUES (NULL, CURRENT_DATE);` |
| Entrega < emissão | RAISE EXCEPTION | `INSERT INTO nota_cab (notcab_dhemi, notcab_dt_entrega) VALUES (CURRENT_DATE, CURRENT_DATE - 1);` |
| Coleta > entrega | RAISE EXCEPTION | `INSERT INTO nota_cab (notcab_dhemi, notcab_dt_coleta, notcab_dt_entrega) VALUES (CURRENT_DATE, CURRENT_DATE + 1, CURRENT_DATE);` |

---

## 🔁 Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS trg_valida_datas_nota_cab ON nota_cab;
```

---

## 🗂 Metadados

- **Função:** funcao_valida_datas_nota_cab
- **Versão:** 1.0
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)
- **Última revisão:** 02/05/2025 18:00

---

## 🔎 Index

Esta função está listada no `index_com_busca.html` sob o grupo: `Validações de Dados`, em ordem alfabética.
