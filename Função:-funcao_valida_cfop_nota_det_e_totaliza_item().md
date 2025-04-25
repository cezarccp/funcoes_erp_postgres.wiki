# Função: funcao_valida_cfop_nota_det_e_totaliza_item

Esta função é um gatilho (trigger) para validar e ajustar os dados fiscais de um item da nota fiscal (nota_det) com base na CFOP.

## Objetivo:
- Validar CFOP informada
- Preencher campos automáticos (como `notdet_indtot`, `notdet_totitem_liquido`, etc)
- Verificar se a CFOP está inativa ou vencida
- Calcular totais brutos, líquidos e reversões fiscais

## Detalhes:
- Protege contra execução em DELETE com `TG_OP`
- Usa `COALESCE` para evitar erros com NULL
- Usa `funcao_inverte_se_positivo()` para tratamento de reversões
- Totalmente compatível com PostgreSQL 12 a 14

## Código
```sql

CREATE OR REPLACE FUNCTION public.funcao_valida_cfop_nota_det_e_totaliza_item()
RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
  v_cab_cfop TEXT;
  v_movimenta_estoque BOOLEAN;
  v_gera_cobranca BOOLEAN;
  v_id_pessoa INTEGER;
  v_operacao_fat TEXT;
  v_inativo BOOLEAN;
  v_dt_fim DATE;
BEGIN
  -- Proteção para DELETE: não executa nada
  IF TG_OP = 'DELETE' THEN
    RETURN OLD;
  END IF;

  -- 1. Valida CFOP informado
  IF NEW.notdet_cfop IS NULL THEN
    RAISE EXCEPTION 'CFOP no detalhe (notdet_cfop) não pode ser nulo!'
      USING HINT = 'É obrigatório informar a CFOP para o item';
  END IF;

  -- 2. Busca dados da CFOP
  SELECT 
    cfop_movimenta_estoque,
    cfop_gera_cobranca,
    cfop_operacao_fat,
    inativo,
    cfop_dt_fim
  INTO 
    v_movimenta_estoque,
    v_gera_cobranca,
    v_operacao_fat,
    v_inativo,
    v_dt_fim
  FROM public.trib_cfop
  WHERE cfop_codigo = NEW.notdet_cfop;

  IF NOT FOUND THEN
    RAISE EXCEPTION 'CFOP "%" informado no detalhe não existe.', NEW.notdet_cfop
      USING HINT = 'Verifique se a CFOP informada é válida na SEFAZ ou cadastre-a em trib_cfop.';
  END IF;

  -- 3. CFOP inativo?
  IF v_inativo THEN
    RAISE EXCEPTION 'CFOP % está inativo.', NEW.notdet_cfop
      USING HINT = 'Revise o cadastro da CFOP na trib_cfop.';
  END IF;

  -- 4. CFOP vencida?
  IF v_dt_fim IS NOT NULL AND v_dt_fim < CURRENT_DATE THEN
    RAISE EXCEPTION 'CFOP % está vencida em %.', NEW.notdet_cfop, to_char(v_dt_fim, 'DD/MM/YYYY')
      USING HINT = 'Verifique se a CFOP ainda é válida pela SEFAZ.';
  END IF;

  -- 5. Atualiza campos baseados na CFOP
  NEW.notdet_cfop_movimenta_estoque := v_movimenta_estoque;
  NEW.notdet_indtot := v_gera_cobranca;

  -- 6. Pega CFOP do cabeçalho + ID da pessoa
  SELECT notcab_cfop, notcab_id_pessoa
    INTO v_cab_cfop, v_id_pessoa
    FROM public.nota_cab
   WHERE id = NEW.notdet_id_nota_cab;

  -- 7. Valida primeiro dígito da CFOP (cab x det)
  IF v_cab_cfop IS NOT NULL THEN
    IF LEFT(NEW.notdet_cfop, 1) <> LEFT(v_cab_cfop, 1) THEN
      RAISE EXCEPTION 
        'CFOP inválido! Primeiro dígito do detalhe (%) difere do cabeçalho (%).',
        LEFT(NEW.notdet_cfop, 1),
        LEFT(v_cab_cfop, 1)
        USING HINT = 'CFOP do item deve ter o mesmo tipo de operação (entrada/saída) da nota.';
    END IF;
  END IF;

  -- 8. Atualiza pessoa no detalhe
  NEW.notdet_id_pessoa := v_id_pessoa;

  -- 9. Cálculo do valor bruto do produto
  IF NEW.notdet_qcom IS NOT NULL AND NEW.notdet_vuncom IS NOT NULL THEN
    NEW.notdet_vprod := NEW.notdet_qcom * NEW.notdet_vuncom;
  END IF;

  -- 10. Total líquido do item (produto + acessórios - desconto)
  NEW.notdet_totitem_liquido := 
      COALESCE(NEW.notdet_vprod, 0) +
      COALESCE(NEW.notdet_vfrete, 0) +
      COALESCE(NEW.notdet_vseg, 0) +
      COALESCE(NEW.notdet_voutro, 0) -
      COALESCE(NEW.notdet_vdesc, 0);

  -- 11. Total líquido só do produto
  NEW.notdet_totprod_liquido := 
      COALESCE(NEW.notdet_vprod, 0) -
      COALESCE(NEW.notdet_vdesc, 0);

  -- 12. Total bruto (sem descontos)
  NEW.notdet_totitem_bruto := 
      COALESCE(NEW.notdet_vprod, 0) +
      COALESCE(NEW.notdet_vfrete, 0) +
      COALESCE(NEW.notdet_vseg, 0) +
      COALESCE(NEW.notdet_voutro, 0);

  -- 13. Reversão fiscal: se CFOP indica operação de estorno
  IF v_operacao_fat = '-' THEN
    NEW.notdet_qcom := funcao_inverte_se_positivo(NEW.notdet_qcom);
    NEW.notdet_vuncom := funcao_inverte_se_positivo(NEW.notdet_vuncom);
    NEW.notdet_vprod := funcao_inverte_se_positivo(NEW.notdet_vprod);
    NEW.notdet_vfrete := funcao_inverte_se_positivo(NEW.notdet_vfrete);
    NEW.notdet_vseg := funcao_inverte_se_positivo(NEW.notdet_vseg);
    NEW.notdet_vdesc := funcao_inverte_se_positivo(NEW.notdet_vdesc);
    NEW.notdet_voutro := funcao_inverte_se_positivo(NEW.notdet_voutro);
    NEW.notdet_totitem_liquido := funcao_inverte_se_positivo(NEW.notdet_totitem_liquido);
    NEW.notdet_totitem_bruto := funcao_inverte_se_positivo(NEW.notdet_totitem_bruto);
    NEW.notdet_desc_zfm_icms := funcao_inverte_se_positivo(NEW.notdet_desc_zfm_icms);
    NEW.notdet_desc_zfm_pis := funcao_inverte_se_positivo(NEW.notdet_desc_zfm_pis);
    NEW.notdet_desc_zfm_cofins := funcao_inverte_se_positivo(NEW.notdet_desc_zfm_cofins);
    NEW.notdet_totprod_liquido := funcao_inverte_se_positivo(NEW.notdet_totprod_liquido);
  ELSE
    NEW.notdet_qcom := ABS(COALESCE(NEW.notdet_qcom, 0));
    NEW.notdet_vuncom := ABS(COALESCE(NEW.notdet_vuncom, 0));
    NEW.notdet_vprod := ABS(COALESCE(NEW.notdet_vprod, 0));
    NEW.notdet_vfrete := ABS(COALESCE(NEW.notdet_vfrete, 0));
    NEW.notdet_vseg := ABS(COALESCE(NEW.notdet_vseg, 0));
    NEW.notdet_vdesc := ABS(COALESCE(NEW.notdet_vdesc, 0));
    NEW.notdet_voutro := ABS(COALESCE(NEW.notdet_voutro, 0));
    NEW.notdet_totitem_liquido := ABS(COALESCE(NEW.notdet_totitem_liquido, 0));
    NEW.notdet_totitem_bruto := ABS(COALESCE(NEW.notdet_totitem_bruto, 0));
    NEW.notdet_desc_zfm_icms := ABS(COALESCE(NEW.notdet_desc_zfm_icms, 0));
    NEW.notdet_desc_zfm_pis := ABS(COALESCE(NEW.notdet_desc_zfm_pis, 0));
    NEW.notdet_desc_zfm_cofins := ABS(COALESCE(NEW.notdet_desc_zfm_cofins, 0));
    NEW.notdet_totprod_liquido := ABS(COALESCE(NEW.notdet_totprod_liquido, 0));
  END IF;

  RETURN NEW;
END;
$$;

```
