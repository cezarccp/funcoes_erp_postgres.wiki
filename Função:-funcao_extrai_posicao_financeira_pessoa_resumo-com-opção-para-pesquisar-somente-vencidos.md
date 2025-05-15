# 📄 Função: funcao_extrai_posicao_financeira_pessoa_resumo

**Objetivo:**  
Recupera o resumo da posição financeira de uma pessoa (e empresa opcional), com totais de documentos, pagamentos, saldo pendente, valores vencidos e a vencer, e quantidade de parcelas em aberto. Passando parametro para pesquisar somente vencidos

---

## 🎯 Parâmetros  
- `p_pessoa_id` (int4): ID da pessoa.  
- `p_empresa_id` (int4, opcional): ID da empresa.  
- `p_somente_vencidos` (bool): Se TRUE, inclui apenas documentos vencidos.

---

## 🧠 Detalhamento do Funcionamento  
1. Une tabelas `fin_documento` e `fin_documento_pagpar` para calcular totais.  
2. Filtra por pessoa, empresa (se fornecida) e vencimento (opcional).  
3. Calcula:
   - `total_documentos`, `total_pago`, `saldo_pendente`.  
   - `valor_vencido` e `valor_a_vencer`.  
   - `qtd_parcelas_em_aberto`.  

---

## ⚙️ Código SQL Completo  
```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_extrai_posicao_financeira_pessoa_resumo(
    p_pessoa_id int4,
    p_empresa_id int4 = NULL::integer,
    p_somente_vencidos bool = false
)
  RETURNS TABLE(
    total_documentos numeric,
    total_pago numeric,
    saldo_pendente numeric,
    valor_vencido numeric,
    valor_a_vencer numeric,
    qtd_parcelas_em_aberto int4
) AS $BODY$
BEGIN
  RETURN QUERY
  SELECT
    SUM(d.findoc_valor_documento) AS total_documentos,
    COALESCE(SUM(pp.finpag_valor_pago), 0) AS total_pago,
    SUM(d.findoc_valor_documento) - COALESCE(SUM(pp.finpag_valor_pago), 0) AS saldo_pendente,
    SUM(
      CASE WHEN d.findoc_dt_vencimento < CURRENT_DATE
           THEN d.findoc_valor_documento - COALESCE(pg.total_pago, 0)
           ELSE 0
      END
    ) AS valor_vencido,
    SUM(
      CASE WHEN d.findoc_dt_vencimento >= CURRENT_DATE
           THEN d.findoc_valor_documento - COALESCE(pg.total_pago, 0)
           ELSE 0
      END
    ) AS valor_a_vencer,
    COUNT(*) FILTER (WHERE d.findoc_valor_documento > COALESCE(pg.total_pago, 0))::INT AS qtd_parcelas_em_aberto
  FROM fin_documento d
  LEFT JOIN (
    SELECT finpag_id_fin_documento, SUM(finpag_valor_pago) AS total_pago
    FROM fin_documento_pagpar
    GROUP BY finpag_id_fin_documento
  ) pg ON pg.finpag_id_fin_documento = d.id
  LEFT JOIN fin_documento_pagpar pp ON pp.finpag_id_fin_documento = d.id
  WHERE d.findoc_id_pessoa = p_pessoa_id
    AND d.inativo = false
    AND (p_empresa_id IS NULL OR d.findoc_id_empresa = p_empresa_id)
    AND (NOT p_somente_vencidos OR d.findoc_dt_vencimento < CURRENT_DATE);
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100
  ROWS 1000;
```  

---

## 🧩 Exemplos de Uso  
```sql
-- Somente pessoa
SELECT * FROM public.funcao_extrai_posicao_financeira_pessoa_resumo(1234);

-- Com empresa e filtro vencidos
SELECT * FROM public.funcao_extrai_posicao_financeira_pessoa_resumo(1234, 10, true);
```  

---

## 🧪 Roteiro de Testes  
- **Sem empresa:** `funcao_extrai_posicao_financeira_pessoa_resumo(1234)`.  
- **Com empresa:** `funcao_extrai_posicao_financeira_pessoa_resumo(1234, 10, false)`.  
- **Somente vencidos:** `funcao_extrai_posicao_financeira_pessoa_resumo(1234, NULL, true)`.

---

## 🔁 Rollback Automático  
```sql
DROP FUNCTION IF EXISTS public.funcao_extrai_posicao_financeira_pessoa_resumo(int4, int4, bool);
```  

---

## 🗂 Metadados  
- **Função:** funcao_extrai_posicao_financeira_pessoa_resumo  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 15/05/2025 01:48  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
