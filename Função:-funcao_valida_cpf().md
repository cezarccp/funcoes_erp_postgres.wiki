# 📄 Função: funcao_valida_cpf

**Objetivo:**  
A função `funcao_valida_cpf` realiza a validação completa de um CPF informado, suportando formatos puros (11 dígitos) ou formatados (`###.###.###-##`). Ela elimina caracteres não numéricos, descarta sequências inválidas (todos dígitos iguais), calcula os dois dígitos verificadores e, opcionalmente, permite aceitar valores nulos ou vazios conforme parâmetro de entrada.

---

## 🎯 Regras de Negócio

- Se `p_valida_nulo = true` e `p_cpf` estiver nulo ou vazio, retorna `true`.  
- Deve aceitar apenas strings numéricas de 11 dígitos ou formatadas com pontos e hífen.  
- Não pode ser igual a sequências como `00000000000`, `11111111111`, ..., `99999999999`.  
- Calcula e compara os dígitos verificadores; se divergirem, retorna `false`.  

---

## ⚙️ Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION "public"."funcao_valida_cpf"(
  "p_cpf" varchar,
  "p_valida_nulo" bool DEFAULT false
)
RETURNS "pg_catalog"."bool" AS $BODY$
DECLARE
    v_cpf_invalidos character varying[10] DEFAULT array[
      '00000000000','11111111111','22222222222','33333333333',
      '44444444444','55555555555','66666666666','77777777777',
      '88888888888','99999999999'
    ];
    v_cpf_quebrado smallint[];
    c_posicao_dv1 CONSTANT smallint := 10;
    v_arranjo_dv1 smallint[9] := array[10,9,8,7,6,5,4,3,2];
    v_soma_dv1 smallint := 0;
    v_resto_dv1 double precision := 0;
    c_posicao_dv2 CONSTANT smallint := 11;
    v_arranjo_dv2 smallint[10] := array[11,10,9,8,7,6,5,4,3,2];
    v_soma_dv2 smallint := 0;
    v_resto_dv2 double precision := 0;
BEGIN
    IF p_valida_nulo AND NULLIF(p_cpf, '') IS NULL THEN
        RETURN TRUE;
    END IF;
    IF NOT (
        p_cpf ~* '^([0-9]{11})$' OR
        p_cpf ~* '^([0-9]{3}\.[0-9]{3}\.[0-9]{3}\-[0-9]{2})$'
    ) OR p_cpf = ANY (v_cpf_invalidos) OR p_cpf IS NULL THEN
        RETURN FALSE;
    END IF;
    v_cpf_quebrado := regexp_split_to_array(
      regexp_replace(p_cpf, '[^0-9]', '', 'g'),
      ''
    )::smallint[];
    -- Dígito Verificador 1
    FOR t IN 1..9 LOOP
        v_soma_dv1 := v_soma_dv1 + (v_cpf_quebrado[t] * v_arranjo_dv1[t]);
    END LOOP;
    v_resto_dv1 := ((10 * v_soma_dv1) % 11) % 10;
    IF v_resto_dv1 != v_cpf_quebrado[c_posicao_dv1] THEN
        RETURN FALSE;
    END IF;
    -- Dígito Verificador 2
    FOR t IN 1..10 LOOP
        v_soma_dv2 := v_soma_dv2 + (v_cpf_quebrado[t] * v_arranjo_dv2[t]);
    END LOOP;
    v_resto_dv2 := ((10 * v_soma_dv2) % 11) % 10;
    RETURN (v_resto_dv2 = v_cpf_quebrado[c_posicao_dv2]);
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧩 Uso e Testes

Chame diretamente em SQL ou integre a triggers/regra de negócio:

```sql
SELECT funcao_valida_cpf('12345678909');
SELECT funcao_valida_cpf('11111111111');
SELECT funcao_valida_cpf('', true);
```
