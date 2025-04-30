
# Documentação Técnica - funcao_cfop_entsai

## Determinação de Tipo e Destino Fiscal com base no CFOP

```sql
CREATE OR REPLACE FUNCTION public.funcao_cfop_entsai()
RETURNS trigger AS $$
BEGIN
  IF NEW.cfop_codigo IS NULL THEN
    RETURN NEW;
  END IF;

  IF substring(NEW.cfop_codigo, 1, 1) IN ('1', '2', '3') THEN
    NEW.cfop_tpnf := '0';
  ELSIF substring(NEW.cfop_codigo, 1, 1) IN ('5', '6', '7') THEN
    NEW.cfop_tpnf := '1';
  END IF;

  IF substring(NEW.cfop_codigo, 1, 1) IN ('1', '5') THEN
    NEW.cfop_iddest := '1';
  ELSIF substring(NEW.cfop_codigo, 1, 1) IN ('2', '6') THEN
    NEW.cfop_iddest := '2';
  ELSIF substring(NEW.cfop_codigo, 1, 1) IN ('3', '7') THEN
    NEW.cfop_iddest := '3';
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```
