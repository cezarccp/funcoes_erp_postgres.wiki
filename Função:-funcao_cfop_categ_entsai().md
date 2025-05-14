# 📄 Função: funcao_cfop_categ_entsai

**Objetivo:**  
A função `funcao_cfop_categ_entsai` categoriza registros de CFOP de entrada e saída na tabela `cfopcat`, definindo automaticamente o tipo de nota fiscal (`cfopcat_tpnf`) e o destino da operação (`cfopcat_iddest`) com base no primeiro dígito de `cfopcat_codigo`.

---

## Regras de Negócio

- Dígitos **1**, **2** ou **3** → `cfopcat_tpnf = '0'` (Entrada)  
- Dígitos **5**, **6** ou **7** → `cfopcat_tpnf = '1'` (Saída)  
- Dígitos **1** ou **5** → `cfopcat_iddest = '1'` (Interna)  
- Dígitos **2** ou **6** → `cfopcat_iddest = '2'` (Interestadual)  
- Dígitos **3** ou **7** → `cfopcat_iddest = '3'` (Exterior)  

---

## Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_cfop_categ_entsai()
RETURNS trigger AS $BODY$
BEGIN
    IF substring(NEW.cfopcat_codigo,1,1) IN ('1','2','3') THEN
        NEW.cfopcat_tpnf := '0';
    ELSIF substring(NEW.cfopcat_codigo,1,1) IN ('5','6','7') THEN
        NEW.cfopcat_tpnf := '1';
    END IF;

    IF substring(NEW.cfopcat_codigo,1,1) IN ('1','5') THEN
        NEW.cfopcat_iddest := '1';
    ELSIF substring(NEW.cfopcat_codigo,1,1) IN ('2','6') THEN
        NEW.cfopcat_iddest := '2';
    ELSIF substring(NEW.cfopcat_codigo,1,1) IN ('3','7') THEN
        NEW.cfopcat_iddest := '3';
    END IF;

    RETURN NEW;
END;
$BODY$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## Trigger Associada

```sql
CREATE TRIGGER trig_cfop_categ_entsai
BEFORE INSERT OR UPDATE ON public.cfopcat
FOR EACH ROW
EXECUTE FUNCTION public.funcao_cfop_categ_entsai();
```

---

## Metadados

- **Função:** funcao_cfop_categ_entsai  
- **Versão:** 1.0  
- **Última revisão:** 14/05/2025 20:40
