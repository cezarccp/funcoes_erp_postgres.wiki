
# Função: `funcao_valida_mask_qtd_unidade_nota_det()`

> Validação de regras fiscais e de máscara de quantidade/unidade antes do INSERT na `nota_det`.

**Data de Geração:** 23/04/2025 22:50:06

## Regras Implementadas:
- Verifica se o produto está inativo e bloqueia se a CFOP não for de devolução.
- Valida se a unidade informada na nota (`notdet_ucom`) bate com a unidade configurada.
- Impede uso de valores fracionados para unidades inteiras.
- Impede lançamento com mais casas decimais do que o permitido para unidades fracionadas.

## Código SQL:

```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_mask_qtd_unidade_nota_det()
RETURNS trigger AS
$$
DECLARE
  v_tipuni_id INT;
  v_unid_inteira BOOLEAN;
  v_casas_decimais INT;
  v_qtd_comercial NUMERIC;
  v_decimais_utilizadas INT;
  v_sigla_unidade TEXT;
  v_sigla_input TEXT;
  v_produto_inativo BOOLEAN;
  v_cfop_val_devolucao BOOLEAN;
BEGIN
  IF NEW.notdet_id_produto IS NULL THEN
    RAISE EXCEPTION 'Campo obrigatório ausente: notdet_id_produto.';
  END IF;

  v_qtd_comercial := NEW.notdet_qcom;

  SELECT 
    p.prod_id_tipo_unidade_fat,
    p.inativo
    INTO v_tipuni_id, v_produto_inativo
    FROM public.produto p
   WHERE p.id = NEW.notdet_id_produto;

  IF v_tipuni_id IS NULL THEN
    RAISE EXCEPTION 'Produto ID % sem unidade de faturamento vinculada.', NEW.notdet_id_produto;
  END IF;

  SELECT cfop_val_devolucao
    INTO v_cfop_val_devolucao
    FROM public.trib_cfop
   WHERE cfop_codigo = NEW.notdet_cfop;

  IF v_produto_inativo AND NOT COALESCE(v_cfop_val_devolucao, FALSE) THEN
    RAISE EXCEPTION 'Produto ID % está inativo e a CFOP (%) não é de devolução. Operação bloqueada.',
                    NEW.notdet_id_produto, NEW.notdet_cfop;
  END IF;

  SELECT 
    tipuni_unid_inteira, 
    tipuni_frac_casas_decimais, 
    tipuni_sigla
    INTO v_unid_inteira, v_casas_decimais, v_sigla_unidade
    FROM public.aux_tipo_unidade
   WHERE id = v_tipuni_id;

  v_sigla_input := upper(coalesce(NEW.notdet_ucom, ''));

  IF v_sigla_input <> upper(v_sigla_unidade) THEN
    RAISE EXCEPTION 
      'Unidade informada (%) é incompatível com a configurada para o produto (esperado: %).',
      v_sigla_input, v_sigla_unidade;
  END IF;

  IF v_unid_inteira THEN
    IF v_qtd_comercial IS NULL OR v_qtd_comercial <> trunc(v_qtd_comercial) THEN
      RAISE EXCEPTION 
        'Erro: a quantidade % é inválida para o produto ID % — a unidade "%" exige valor inteiro.',
        to_char(v_qtd_comercial, 'FM999999999.9999'), NEW.notdet_id_produto, v_sigla_unidade;
    END IF;
  ELSE
    v_decimais_utilizadas := COALESCE(
      LENGTH(SPLIT_PART(to_char(v_qtd_comercial, 'FM999999999.999999999'), '.', 2)),0);

    IF v_decimais_utilizadas > v_casas_decimais THEN
      RAISE EXCEPTION 
        'Quantidade % excede o limite de % casas decimais para a unidade "%".',
        to_char(v_qtd_comercial, 'FM999999999.9999'), v_casas_decimais, v_sigla_unidade;
    END IF;
  END IF;

  RETURN NEW;
END;
$$
LANGUAGE plpgsql;
```
