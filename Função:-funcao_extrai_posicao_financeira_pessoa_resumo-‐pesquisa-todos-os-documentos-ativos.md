# 📄 Função: funcao_extrai_posicao_financeira_pessoa_resumo

**Objetivo:**  
Retorna o resumo da posição financeira de uma pessoa, contemplando totais de documentos, pagamentos, saldo pendente, valores vencidos e a vencer, e quantidade de parcelas em aberto.

---

## 🎯 Parâmetros  
- `p_pessoa_id` (int4): ID da pessoa.  

---

## 🧠 Detalhamento do Funcionamento  
1. Recebe `p_pessoa_id` para consulta.  
2. Realiza agregações em `fin_documento` e `fin_documento_pagpar`.  
3. Calcula:
   - `total_documentos`, `total_pago`, `saldo_pendente`.
   - `valor_vencido`, `valor_a_vencer`.
   - `qtd_parcelas_em_aberto`.  
4. Filtra apenas documentos com `inativo = false`.  

---

## ⚙️ Código SQL Completo  
```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_extrai_posicao_financeira_pessoa_resumo(
    p_pessoa_id int4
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
    AND d.inativo = false;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100
  ROWS 1000;
```  

---

## 🧪 Roteiro de Testes  
- **Sem documentos:** Deve retornar zeros em todos os campos.  
- **Pagamentos totais:** `saldo_pendente` = 0.  
- **Documentos vencidos:** `valor_vencido` > 0.  
- **Parcelas em aberto:** `qtd_parcelas_em_aberto` corresponde ao número de documentos não quitados.  

---

## 🔁 Rollback Automático  
```sql
DROP FUNCTION IF EXISTS public.funcao_extrai_posicao_financeira_pessoa_resumo(int4);
```  

---

## 🗂 Metadados  
- **Função:** funcao_extrai_posicao_financeira_pessoa_resumo  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 15/05/2025 01:52  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
