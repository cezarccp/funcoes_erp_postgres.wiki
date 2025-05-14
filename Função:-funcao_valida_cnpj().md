# 📄 Função: funcao_valida_cnpj

## 1. Descrição Completa
Valida o formato e os dígitos verificadores de um CNPJ (Cadastro Nacional de Pessoa Jurídica).  
Permite aceitar valor nulo ou vazio quando configurado, protegendo regras de negócio que exigem CNPJ válido em processos de cadastro, emissão de nota fiscal, integração com ERPs ou sistemas de faturamento.

## 2. Detalhamento do Funcionamento
1. Se `p_fg_permite_nulo = true` e `p_cnpj` for nulo ou vazio, retorna **true**.  
2. Verifica expressão regular que aceite apenas 14 dígitos ou formato `NN.NNN.NNN/NNNN-NN`.  
3. Rejeita CNPJs repetidos (`00000000000000`, …, `99999999999999`) ou valor nulo.  
4. Remove formatação e converte em array de inteiros.  
5. Calcula primeiro dígito verificador usando pesos `{5,4,3,2,9,8,7,6,5,4,3,2}`; aplica fórmula `((10 * soma) % 11) % 10`.  
6. Compara com o 13º dígito; se diferente, retorna **false**.  
7. Calcula segundo dígito verificador usando pesos `{6,5,4,3,2,9,8,7,6,5,4,3,2}`; aplica mesma fórmula.  
8. Compara com o 14º dígito; retorna **true** se igual, senão **false**.

## 3. Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_valida_cnpj(
    p_cnpj varchar,
    p_fg_permite_nulo bool DEFAULT false
) RETURNS bool AS $$
DECLARE
    v_cnpj_invalidos varchar[10] := ARRAY[
      '00000000000000','11111111111111','22222222222222','33333333333333',
      '44444444444444','55555555555555','66666666666666','77777777777777',
      '88888888888888','99999999999999'
    ];
    v_cnpj_quebrado smallint[];
    c_posicao_dv1 constant smallint := 13;
    v_arranjo_dv1 smallint[12] := ARRAY[5,4,3,2,9,8,7,6,5,4,3,2];
    v_soma_dv1 smallint := 0;
    v_resto_dv1 double precision := 0;
    c_posicao_dv2 constant smallint := 14;
    v_arranjo_dv2 smallint[13] := ARRAY[6,5,4,3,2,9,8,7,6,5,4,3,2];
    v_soma_dv2 smallint := 0;
    v_resto_dv2 double precision := 0;
BEGIN
    IF p_fg_permite_nulo
       AND NULLIF(p_cnpj, '') IS NULL THEN
        RETURN true;
    END IF;

    IF NOT (
         p_cnpj ~* '^([0-9]{14})$'
      OR p_cnpj ~* '^([0-9]{2}\.[0-9]{3}\.[0-9]{3}\/[0-9]{4}\-[0-9]{2})$'
    )
    OR p_cnpj = ANY(v_cnpj_invalidos)
    OR p_cnpj IS NULL THEN
        RETURN false;
    END IF;

    v_cnpj_quebrado := regexp_split_to_array(
      regexp_replace(p_cnpj,'[^0-9]','','g'),
      ''
    );

    -- Primeiro dígito
    FOR t IN 1..12 LOOP
        v_soma_dv1 := v_soma_dv1 +
          (v_cnpj_quebrado[t] * v_arranjo_dv1[t]);
    END LOOP;
    v_resto_dv1 := ((10 * v_soma_dv1) % 11) % 10;
    IF v_resto_dv1 != v_cnpj_quebrado[c_posicao_dv1] THEN
        RETURN false;
    END IF;

    -- Segundo dígito
    FOR t IN 1..13 LOOP
        v_soma_dv2 := v_soma_dv2 +
          (v_cnpj_quebrado[t] * v_arranjo_dv2[t]);
    END LOOP;
    v_resto_dv2 := ((10 * v_soma_dv2) % 11) % 10;
    RETURN (v_resto_dv2 = v_cnpj_quebrado[c_posicao_dv2]);
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

## 4. Triggers Vinculadas
Esta função não é acionada diretamente por trigger. Pode ser usada em triggers de validação de dados de cadastros.

## 5. Roteiro de Testes
- **CNPJ nulo/vazio permitido**  
  `SELECT public.funcao_valida_cnpj('', true); -- retorna true`  
- **Formato inválido**  
  `SELECT public.funcao_valida_cnpj('123', false); -- retorna false`  
- **Sequência repetida**  
  `SELECT public.funcao_valida_cnpj('11111111111111', false); -- retorna false`  
- **CNPJ válido**  
  `SELECT public.funcao_valida_cnpj('12.345.678/0001-95', false); -- retorna true`  
- **Dígito verificador incorreto**  
  `SELECT public.funcao_valida_cnpj('12.345.678/0001-96', false); -- retorna false`

## 6. Testes Unitários Automáticos
\`\`\`plpgsql
DO $$
BEGIN
  RAISE NOTICE 'Teste nulo: %',
    public.funcao_valida_cnpj('', true);
  RAISE NOTICE 'Teste inválido: %',
    public.funcao_valida_cnpj('123', false);
  RAISE NOTICE 'Teste válido: %',
    public.funcao_valida_cnpj('12345678000195', false);
END; $$;
\`\`\`

## 7. Rollback Automático para Triggers
Não se aplica (função não vinculada a trigger).

## 🗂 Metadados
- **Função:** funcao_valida_cnpj  
- **Versão:** 1.0  
- **Status:** crítica  
- **Última revisão:** 14/05/2025 17:13  

> **Index**: será adicionada ao \`index_com_busca.html\` no grupo **Validações de Dados**, em ordem alfabética.
