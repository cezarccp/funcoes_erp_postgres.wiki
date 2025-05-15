# 📄 Função: funcao_valida_cfop_nota_cab_det

**Objetivo:**  
Valida que o primeiro dígito da CFOP no cabeçalho da nota (nota_cab) corresponda ao dos itens (nota_det), lançando exceção em caso de divergência.

---

## 🎯 Regras de Negócio

- Primeiro dígito de `notdet_cfop` deve igualar primeiro dígito de `NEW.notcab_cfop`.  
- Em divergência, lança exceção exibindo código do produto (`notdet_cprod`) e CFOP divergente.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_valida_cfop_nota_cab_det()
  RETURNS trigger AS $BODY$
DECLARE
  cfop_divergente TEXT;
  cprod_divergente TEXT;
BEGIN
  -- Função para validar se o 1o dígito da CFOP de nota_cab é compatível com o 1o dígito da CFOP dos registros de nota_det
  SELECT notdet_cfop, COALESCE(notdet_cprod, '<<produto_sem_codigo>>')
    INTO cfop_divergente, cprod_divergente
  FROM nota_det
  WHERE notdet_id_nota_cab = NEW.id
    AND substring(notdet_cfop from 1 for 1) IS DISTINCT FROM substring(NEW.notcab_cfop from 1 for 1)
  LIMIT 1;

  IF FOUND THEN
    RAISE EXCEPTION 'CFOP divergente no primeiro dígito do Produto: %, CFOP Item: %',
      cprod_divergente, cfop_divergente
      USING HINT = 'Todos os CFOPs dos itens devem começar com o mesmo dígito da CFOP do cabeçalho da nota (nota_cab)';
  END IF;

  RETURN NEW;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;
```  

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_valida_cfop_nota_cab_det
BEFORE INSERT OR UPDATE ON public.nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_cfop_nota_cab_det();
```

---

## 🧪 Testes

| Cenário               | Resultado Esperado                     |
|-----------------------|-----------------------------------------|
| CFOP divergente       | Exceção com produto e CFOP divergente   |
| CFOP coerente         | INSERT/UPDATE realizado com sucesso     |

---

## 🔁 Rollback Automático

```sql
DROP TRIGGER IF EXISTS trg_valida_cfop_nota_cab_det ON public.nota_cab;
DROP FUNCTION IF EXISTS public.funcao_valida_cfop_nota_cab_det();
```

---

## 🗂 Metadados

- **Função:** funcao_valida_cfop_nota_cab_det  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 15/05/2025 20:42  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
