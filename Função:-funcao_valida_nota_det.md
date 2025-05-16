# 📄 Função: funcao_valida_nota_det

**Trigger**: BEFORE INSERT, UPDATE, DELETE em `nota_det`.

---

## 1. Descrição Completa

Trigger `funcao_valida_nota_det` valida:
- Em DELETE retorna `OLD`
- Existence de `nota_cab` e `v_id_pessoa`
- Campos obrigatórios: `notdet_id_produto`, `notdet_id_loc_estq`
- Local de estoque ativo
- Unidade de faturamento do produto
- Produto inativo somente se CFOP devolução
- Sigla de unidade coerente
- Quantidade compatível com unidade (inteira/decimais)

---

## 2. Funcionamento

1. Se DELETE: retorna `OLD`.  
2. Busca e valida `nota_cab.notcab_id_pessoa`.  
3. Verifica `notdet_id_produto` e `notdet_id_loc_estq`.  
4. Confirma `loc_estq` ativo.  
5. Carrega tipo de unidade e flag `inativo`.  
6. Verifica CFOP de devolução.  
7. Obtém configuração de unidade.  
8. Compara sigla informada.  
9. Valida quantidade.  
10. Retorna `NEW`.

---

## 3. Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_valida_nota_det()
  RETURNS trigger AS $BODY$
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
  v_loc_estq_inativo BOOLEAN;
  v_id_pessoa INT;
BEGIN
  IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;

  SELECT nc.notcab_id_pessoa INTO v_id_pessoa
    FROM public.nota_cab nc WHERE nc.id = NEW.notdet_id_nota_cab;
  IF NOT FOUND THEN RAISE EXCEPTION USING MESSAGE = format('ID %L do nota_cab não localizado', NEW.notdet_id_nota_cab), HINT = 'verifique nota_cab'; END IF;

  IF NEW.notdet_id_produto IS NULL THEN RAISE EXCEPTION USING MESSAGE = 'Campo obrigatório ausente: ID Produto.'; END IF;
  IF NEW.notdet_id_loc_estq IS NULL THEN RAISE EXCEPTION USING MESSAGE = 'Campo obrigatório ausente: ID Local de Estocagem.'; END IF;

  PERFORM 1 FROM public.loc_estq WHERE id = NEW.notdet_id_loc_estq AND NOT inativo;
  IF NOT FOUND THEN RAISE EXCEPTION USING MESSAGE = format('Local de Estoque ID %L não cadastrado OU inativo', NEW.notdet_id_loc_estq), HINT = 'verifique loc_estq'; END IF;

  v_qtd_comercial := NEW.notdet_qcom;

  SELECT p.prod_id_tipo_unidade_fat, p.inativo INTO v_tipuni_id, v_produto_inativo
    FROM public.produto p WHERE p.id = NEW.notdet_id_produto;
  IF v_tipuni_id IS NULL THEN RAISE EXCEPTION USING MESSAGE = format('Produto ID %L sem unidade de faturamento vinculada.', NEW.notdet_id_produto); END IF;

  SELECT cf.cfop_val_devolucao INTO v_cfop_val_devolucao
    FROM public.trib_cfop cf WHERE cf.cfop_codigo = NEW.notdet_cfop;
  IF v_produto_inativo AND NOT COALESCE(v_cfop_val_devolucao, FALSE) THEN
    RAISE EXCEPTION USING MESSAGE = format('Produto ID %L está inativo e a CFOP (%L) não é de devolução.', NEW.notdet_id_produto, NEW.notdet_cfop);
  END IF;

  SELECT tu.tipuni_unid_inteira, tu.tipuni_frac_casas_decimais, tu.tipuni_sigla INTO v_unid_inteira, v_casas_decimais, v_sigla_unidade
    FROM public.aux_tipo_unidade tu WHERE tu.id = v_tipuni_id;

  v_sigla_input := UPPER(COALESCE(NEW.notdet_ucom, ''));
  IF v_sigla_input <> UPPER(v_sigla_unidade) THEN RAISE EXCEPTION USING MESSAGE = format('Unidade informada (%L) difere da cadastrada (%L) para produto ID %L.', v_sigla_input, v_sigla_unidade, NEW.notdet_id_produto); END IF;

  IF v_unid_inteira THEN
    IF v_qtd_comercial <> trunc(v_qtd_comercial) THEN RAISE EXCEPTION USING MESSAGE = format('Quantidade inválida (%L) para produto ID %L.', v_qtd_comercial, NEW.notdet_id_produto); END IF;
  ELSE
    v_decimais_utilizadas := LENGTH(SPLIT_PART(v_qtd_comercial::text, '.', 2));
    IF v_decimais_utilizadas > v_casas_decimais THEN RAISE EXCEPTION USING MESSAGE = format('Quantidade %L excede %L casas decimais.', v_qtd_comercial, v_casas_decimais); END IF;
  END IF;

  RETURN NEW;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 4. Triggers Vinculadas

```sql
CREATE TRIGGER valida_nota_det
BEFORE INSERT OR UPDATE OR DELETE ON public.nota_det
FOR EACH ROW EXECUTE FUNCTION public.funcao_valida_nota_det();
```

---

## 5. Roteiro de Testes

- ID nota_cab inexistente → Exception  
- Produto ausente → Exception  
- Local estoque ausente/inativo → Exception  
- Produto sem unidade → Exception  
- Produto inativo sem devolução → Exception  
- Sigla divergente → Exception  
- Quantidade inválida → Exception  
- Caso válido → retorna NEW  

---

## 6. Testes Unitários Automáticos

```plpgsql
DO $$
BEGIN
  -- Cenário de ID nota_cab inválido
  BEGIN
    INSERT INTO public.nota_det(notdet_id_nota_cab, notdet_id_produto, notdet_id_loc_estq)
    VALUES (0, 1, 1);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste nota_cab inválido: %', SQLERRM;
  END;
  -- Demais cenários...
END;
$$;
```

---

## 7. Rollback Automático

```sql
DROP TRIGGER IF EXISTS valida_nota_det ON public.nota_det;
```

---

**Metadados**  
- Nome dos arquivos: `documentacao_funcao_valida_nota_det.html` / `documentacao_funcao_valida_nota_det.md`  
- Versão: 1.0  
- Data/Hora: 16/05/2025 09:00  

---

``````
