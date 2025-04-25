# Função: funcao_inverte_se_positivo

Esta função PL/pgSQL recebe um número e inverte o sinal caso ele seja positivo.

## Objetivo
Em notas fiscais ou documentos de reversão (CFOP de devolução, cancelamento, retorno, etc.), precisamos inverter os sinais dos valores originais.

## Parâmetros
- `valor`: número a ser verificado.

## Retorno
- Retorna o valor original se for zero ou negativo.
- Retorna o valor multiplicado por -1 se for positivo.

## Exemplo de uso
```sql
SELECT public.funcao_inverte_se_positivo(100);  -- retorna -100
SELECT public.funcao_inverte_se_positivo(-50);  -- retorna -50
SELECT public.funcao_inverte_se_positivo(0);    -- retorna 0
```

## Código da função
```sql

CREATE OR REPLACE FUNCTION public.funcao_inverte_se_positivo(valor NUMERIC)
RETURNS NUMERIC AS $$
BEGIN
  -- Se o valor for positivo, inverte o sinal
  IF valor > 0 THEN
    RETURN valor * -1;
  ELSE
    RETURN valor;
  END IF;
END;
$$ LANGUAGE plpgsql IMMUTABLE;

```
