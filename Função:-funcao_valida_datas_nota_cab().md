# 📄 Função: funcao_valida_datas_nota_cab

**Objetivo:**  
Validar coerência das datas em `nota_cab`, assegurando emissão válida, ordem e compatibilidade entre saída/entrada, entrega, coleta e cancelamento.

---

## 1. Descrição Completa

Verifica que:
- `notcab_dhemi` não seja nulo, inválido (< '0001-01-02') ou futuro;  
- Não haja preenchimento de datas de saída/entrada (`notcab_dhsaient`), entrega (`notcab_dt_entrega`), coleta (`notcab_dt_coleta`) ou cancelamento (`notcab_dt_cancelamento`) sem emissão;  
- Datas de saída/entrada, entrega, coleta e cancelamento não sejam anteriores à emissão;  
- Datas de entrega, coleta e cancelamento não sejam futuras;  
- Coleta não ocorra após entrega;  
- Cancelamento não coexistir com coleta ou entrega.

---

## 2. Detalhamento do Funcionamento

1. 📌 **Emissão inválida**: bloqueia qualquer data relacionada se `notcab_dhemi` for nulo ou antes de '0001-01-02'.  
2. 🔍 **Emissão futura**: impede `notcab_dhemi` > CURRENT_DATE.  
3. 🔍 **Datas anteriores**: impede `notcab_dhsaient`, `notcab_dt_entrega`, `notcab_dt_coleta`, `notcab_dt_cancelamento` < `notcab_dhemi`.  
4. 🔍 **Datas futuras**: impede `notcab_dt_entrega`, `notcab_dt_coleta`, `notcab_dt_cancelamento` > CURRENT_DATE.  
5. 🔍 **Coleta vs Entrega**: `notcab_dt_coleta` não pode ser > `notcab_dt_entrega`.  
6. 🔍 **Cancelamento**: não permite preenchimento de `notcab_dt_cancelamento` com `notcab_dt_entrega` ou `notcab_dt_coleta`.

---

## 3. Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION "public"."funcao_valida_datas_nota_cab"()
RETURNS "pg_catalog"."trigger" AS $BODY$
DECLARE
    v_data_emissao_invalida BOOLEAN;
BEGIN
    -- 📌 20/04/2025 - Validada e em funcionamento
    v_data_emissao_invalida := (
        NEW.notcab_dhemi IS NULL OR
        NEW.notcab_dhemi::DATE < DATE '0001-01-02'
    );
    IF v_data_emissao_invalida THEN
        IF NEW.notcab_dhsaient IS NOT NULL THEN
            RAISE EXCEPTION 'Data de saída/entrada não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão está preenchida';
        END IF;
        IF NEW.notcab_dt_entrega IS NOT NULL THEN
            RAISE EXCEPTION 'Data de entrega não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão está preenchida';
        END IF;
        IF NEW.notcab_dt_coleta IS NOT NULL THEN
            RAISE EXCEPTION 'Data de coleta não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão está preenchida';
        END IF;
        IF NEW.notcab_dt_cancelamento IS NOT NULL THEN
            RAISE EXCEPTION 'Data de cancelamento não pode ser informada quando a data de emissão não estiver preenchida'
                USING HINT = 'Verifique se a nota foi emitida ou caso seja uma nota de entrada se a data de emissão está preenchida';
        END IF;
    END IF;
    -- 🔍 Verificação 1: A data de emissão não pode estar no futuro
    IF NEW.notcab_dhemi::DATE > CURRENT_DATE THEN
        RAISE EXCEPTION 
            'Data de emissão (%) não pode ser maior que a data atual (%)', 
            NEW.notcab_dhemi::DATE, CURRENT_DATE;
    END IF;
    -- 🔍 Verificação 2: Datas não podem ser anteriores à emissão
    IF NEW.notcab_dhsaient IS NOT NULL AND NEW.notcab_dhsaient::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de saída/entrada (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dhsaient, NEW.notcab_dhemi::DATE;
    END IF;
    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de cancelamento (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dt_cancelamento, NEW.notcab_dhemi::DATE;
    END IF;
    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_entrega::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de entrega (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dt_entrega, NEW.notcab_dhemi::DATE;
    END IF;
    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_coleta::DATE < NEW.notcab_dhemi::DATE THEN
        RAISE EXCEPTION 'Data de coleta (%) não pode ser anterior à data de emissão (%)', 
            NEW.notcab_dt_coleta, NEW.notcab_dhemi::DATE;
    END IF;
    -- 🔍 Verificação 3: Datas não podem ser futuras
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
    -- 🔍 Verificação 4: Coleta não pode ser posterior à entrega
    IF NEW.notcab_dt_coleta IS NOT NULL AND 
       NEW.notcab_dt_entrega IS NOT NULL AND 
       NEW.notcab_dt_coleta::DATE > NEW.notcab_dt_entrega::DATE THEN
        RAISE EXCEPTION 'A data de coleta (%) não pode ser maior que a data de entrega (%)',
            NEW.notcab_dt_coleta, NEW.notcab_dt_entrega;
    END IF;
    -- 🔍 Verificação 5: Cancelamento incompatível com entrega ou coleta
    IF NEW.notcab_dt_entrega IS NOT NULL AND NEW.notcab_dt_cancelamento IS NOT NULL THEN
        RAISE EXCEPTION 'Não é permitido informar a data de cancelamento (%) quando a data de entrega (%) está preenchida',
            NEW.notcab_dt_cancelamento, NEW.notcab_dt_entrega;
    END IF;
    IF NEW.notcab_dt_coleta IS NOT NULL AND NEW.notcab_dt_cancelamento IS NOT NULL THEN
        RAISE EXCEPTION 'Não é permitido informar a data de cancelamento (%) quando a data de coleta (%) está preenchida',
            NEW.notcab_dt_cancelamento, NEW.notcab_dt_coleta;
    END IF;
    -- ✅ Tudo validado com sucesso
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 4. Triggers Vinculadas

```sql
CREATE TRIGGER valida_datas_nota_cab
BEFORE INSERT OR UPDATE ON nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_datas_nota_cab();
```

---

## 5. Roteiro de Testes

- **Sem emissão**: tenta inserir sem `notcab_dhemi`, mas com outras datas.  
- **Emissão futura**: `notcab_dhemi` > CURRENT_DATE.  
- **Datas anteriores à emissão**: saída/entrada, entrega, coleta e cancelamento antes de `notcab_dhemi`.  
- **Datas futuras**: entrega, coleta e cancelamento após CURRENT_DATE.  
- **Coleta após entrega**.  
- **Cancelamento com entrega ou coleta**.

---

## 6. Testes Unitários Automáticos

```plpgsql
DO $$
BEGIN
  -- Teste sem emissão
  BEGIN
    INSERT INTO nota_cab (notcab_dhsaient, notcab_dt_entrega) 
    VALUES ('2025-05-02', '2025-05-03');
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste Sem Emissão: %', SQLERRM;
  END;
  -- Emissão futura
  BEGIN
    INSERT INTO nota_cab (notcab_dhemi) 
    VALUES (CURRENT_DATE + 1);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste Emissão Futura: %', SQLERRM;
  END;
  -- Coleta após entrega
  BEGIN
    INSERT INTO nota_cab (notcab_dhemi, notcab_dt_coleta, notcab_dt_entrega) 
    VALUES (CURRENT_DATE, CURRENT_DATE + 2, CURRENT_DATE + 1);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste Coleta > Entrega: %', SQLERRM;
  END;
END; $$;
```

---

## 7. Rollback Automático

```sql
DROP TRIGGER IF EXISTS valida_datas_nota_cab ON nota_cab;
```

---

## 🗂 Metadados

- **Nome:** funcao_valida_datas_nota_cab  
- **Versão:** 1.0.1  
- **Data/Hora:** 03/05/2025 10:30  
- **Status:** ![status crítica](https://img.shields.io/badge/status-cr%C3%ADtica-red)  

---

## 🔎 Index (index_com_busca.html)

```html
<li><a href="documentacao_funcao_valida_datas_nota_cab.html" target="_blank">funcao_valida_datas_nota_cab</a></li>
```
