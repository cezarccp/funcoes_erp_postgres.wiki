# 📄 Função: funcao_atualiza_nota_cab_valmerc_liquido

**Trigger:** AFTER INSERT, UPDATE, DELETE em `nota_det`.

---

## 1. Descrição Completa

A trigger **funcao_atualiza_nota_cab_valmerc_liquido** ajusta os campos em `nota_cab`:
- `notcab_valmerc_liquido`
- `notcab_valmerc_bruto`
- `notcab_valor_cobranca`

após mudanças em `nota_det`, garantindo que os totais reflitam corretamente as somas dos detalhes.

---

## 2. Funcionamento

1. **DELETE:** `v_id_nota_cab := OLD.notdet_id_nota_cab`  
2. **UPDATE** com mudança de vínculo:  
   - Recalcula totais da nota antiga (`OLD.notdet_id_nota_cab`)  
   - `v_id_nota_cab := NEW.notdet_id_nota_cab`  
3. **UPDATE** sem mudança ou **INSERT:** `v_id_nota_cab := NEW.notdet_id_nota_cab`  
4. Recalcula em `nota_cab` para `v_id_nota_cab`:
   - `notcab_valmerc_liquido` = `SUM(notdet_totprod_liquido)`  
   - `notcab_valmerc_bruto`   = `SUM(notdet_vprod)`  
   - `notcab_valor_cobranca`  = soma de `notdet_totprod_liquido` filtrada por CFOP operação '+'  
5. Retorna `NULL`.

---

## 3. Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_atualiza_nota_cab_valmerc_liquido()
RETURNS trigger AS $BODY$
DECLARE
  v_id_nota_cab INT;
BEGIN
  IF TG_OP = 'DELETE' THEN
    v_id_nota_cab := OLD.notdet_id_nota_cab;
  ELSIF TG_OP = 'UPDATE' THEN
    IF NEW.notdet_id_nota_cab IS DISTINCT FROM OLD.notdet_id_nota_cab THEN
      UPDATE nota_cab
      SET
        notcab_valmerc_liquido = COALESCE((SELECT SUM(notdet_totprod_liquido)
                                           FROM nota_det
                                           WHERE notdet_id_nota_cab = OLD.notdet_id_nota_cab), 0),
        notcab_valmerc_bruto   = COALESCE((SELECT SUM(notdet_vprod)
                                           FROM nota_det
                                           WHERE notdet_id_nota_cab = OLD.notdet_id_nota_cab), 0),
        notcab_valor_cobranca  = COALESCE((SELECT SUM(nd.notdet_totprod_liquido)
                                           FROM nota_det nd
                                           JOIN trib_cfop cf ON cf.cfop_codigo = nd.notdet_cfop
                                           WHERE nd.notdet_id_nota_cab = OLD.notdet_id_nota_cab
                                             AND cf.cfop_operacao_fat = '+'), 0)
      WHERE id = OLD.notdet_id_nota_cab;
      v_id_nota_cab := NEW.notdet_id_nota_cab;
    ELSE
      v_id_nota_cab := NEW.notdet_id_nota_cab;
    END IF;
  ELSE
    v_id_nota_cab := NEW.notdet_id_nota_cab;
  END IF;

  UPDATE nota_cab
  SET
    notcab_valmerc_liquido = COALESCE((SELECT SUM(notdet_totprod_liquido)
                                       FROM nota_det
                                       WHERE notdet_id_nota_cab = v_id_nota_cab), 0),
    notcab_valmerc_bruto   = COALESCE((SELECT SUM(notdet_vprod)
                                       FROM nota_det
                                       WHERE notdet_id_nota_cab = v_id_nota_cab), 0),
    notcab_valor_cobranca  = COALESCE((SELECT SUM(nd.notdet_totprod_liquido)
                                       FROM nota_det nd
                                       JOIN trib_cfop cf ON cf.cfop_codigo = nd.notdet_cfop
                                       WHERE nd.notdet_id_nota_cab = v_id_nota_cab
                                         AND cf.cfop_operacao_fat = '+'), 0)
  WHERE id = v_id_nota_cab;

  RETURN NULL;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 4. Triggers Vinculadas

```sql
CREATE TRIGGER atualiza_valmerc_liquido
AFTER INSERT OR UPDATE OR DELETE ON public.nota_det
FOR EACH ROW EXECUTE FUNCTION public.funcao_atualiza_nota_cab_valmerc_liquido();
```

---

## 5. Roteiro de Testes

- **DELETE** em `nota_det` → recalcula totais da nota  
- **UPDATE** mudando vínculo → recalcula notas antiga e nova  
- **INSERT** → adiciona ao total da nota  
- Operações sem mudança de vínculo → recalcula nota correta  

---

## 6. Testes Unitários

```plpgsql
DO $$
BEGIN
  -- Cenário INSERT
  INSERT INTO public.nota_det(notdet_id_nota_cab, notdet_totprod_liquido, notdet_vprod, notdet_cfop)
    VALUES (1, 100, 120, '5101');
  -- Validar resultados em nota_cab para id=1
END;
$$;
```

---

## 7. Rollback

```sql
DROP TRIGGER IF EXISTS atualiza_valmerc_liquido ON public.nota_det;
```

---

## 8. Metadados

- **Versão:** 1.0  
- **Data/Hora:** 16/05/2025 09:00  
- **Arquivos:** documentacao_funcao_atualiza_nota_cab_valmerc_liquido.html / .md  
