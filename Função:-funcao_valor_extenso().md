## Descrição

Conjunto de funções PL/pgSQL que convertem valores numéricos em sua representação textual por extenso, incluindo unidades monetárias e centavos. Ideal para aplicações fiscais, financeiras e emissão de recibos.

## Recursos e Validações

- 🧠 Conversão de trilhões, bilhões, milhões, milhares e unidades.
- 💬 Tratamento automático de singular e plural para moeda e centavos.
- 🛡️ Segurança contra substrings vazias usando tratamento CASE WHEN.
- ⚙️ Divisão inteligente em dois níveis: função principal e função auxiliar.
- 🚀 Código modularizado para fácil manutenção e expansão.

`CASE WHEN`
## Código da Função Principal - funcao_valor_por_extenso

```sql
CREATE OR REPLACE FUNCTION public.funcao_valor_por_extenso(
    num NUMERIC,
    moeda TEXT,
    moedas TEXT
)
RETURNS TEXT
LANGUAGE plpgsql
IMMUTABLE STRICT
COST 100
AS $$
DECLARE
    w_int VARCHAR(21);
    x INTEGER;
    v INTEGER;
    w_ret TEXT;
    w_ext TEXT;
    w_apoio TEXT;
    m_cen TEXT[] := ARRAY[
        ' Quatrilhão', ' Quatrilhões',
        ' Trilhão', ' Trilhões',
        ' Bilhão', ' Bilhões',
        ' Milhão', ' Milhões',
        ' Mil', ' Mil'
    ];
BEGIN
    w_ret := '';
    w_int := to_char(num * 100, 'FM00000000000000000000');

    FOR x IN 1..5 LOOP
        v := CAST(substr(w_int, (x-1)*3 + 1, 3) AS INTEGER);
        IF v > 0 THEN
            IF v > 1 THEN
                w_ext := m_cen[(x-1)*2 + 2];
            ELSE
                w_ext := m_cen[(x-1)*2 + 1];
            END IF;
            w_ret := w_ret || public.funcao_valor_por_extenso_blk(substr(w_int, (x-1)*3 + 1, 3)) || w_ext || ', ';
        END IF;
    END LOOP;

    v := CAST(substr(w_int, 16, 3) AS INTEGER);
    IF v > 0 THEN
        IF v > 1 THEN
            w_ext := moedas;
        ELSE
            IF w_ret = '' THEN
                w_ext := moeda;
            ELSE
                w_ext := moedas;
            END IF;
        END IF;
        w_apoio := public.funcao_valor_por_extenso_blk(substr(w_int, 16, 3)) || ' ' || w_ext;
        IF w_ret = '' THEN
            w_ret := w_apoio;
        ELSE
            IF v > 100 THEN
                w_ret := w_ret || w_apoio;
            ELSE
                w_ret := btrim(w_ret, ', ') || ' e ' || w_apoio;
            END IF;
        END IF;
    ELSE
        IF w_ret <> '' THEN
            IF substr(w_int, 13, 6) = '000000' THEN
                w_ret := btrim(w_ret, ', ') || ' de ' || moedas;
            ELSE
                w_ret := btrim(w_ret, ', ') || ' ' || moedas;
            END IF;
        END IF;
    END IF;

    v := CAST(substr(w_int, 20, 2) AS INTEGER);
    IF v > 0 THEN
        IF v > 1 THEN
            w_ext := 'Centavos';
        ELSE
            w_ext := 'Centavo';
        END IF;
        w_apoio := public.funcao_valor_por_extenso_blk('0' || substr(w_int, 20, 2)) || ' ' || w_ext;
        IF w_ret = '' THEN
            w_ret := w_apoio;
        ELSE
            w_ret := w_ret || ' e ' || w_apoio;
        END IF;
    END IF;

    RETURN w_ret;
END;
$$;
```
## Código da Função Auxiliar - funcao_valor_por_extenso_blk

```sql
CREATE OR REPLACE FUNCTION public.funcao_valor_por_extenso_blk(
    num VARCHAR
)
RETURNS TEXT
LANGUAGE plpgsql
IMMUTABLE STRICT
COST 100
AS $$
DECLARE
    w_cen INTEGER;
    w_dez INTEGER;
    w_dez2 INTEGER;
    w_uni INTEGER;
    w_tcen TEXT;
    w_tdez TEXT;
    w_tuni TEXT;
    w_ext TEXT;
    m_cen TEXT[] := ARRAY[
        '', 'Cento', 'Duzentos', 'Trezentos', 'Quatrocentos',
        'Quinhentos', 'Seiscentos', 'Setecentos', 'Oitocentos', 'Novecentos'
    ];
    m_dez TEXT[] := ARRAY[
        '', 'Dez', 'Vinte', 'Trinta', 'Quarenta',
        'Cinquenta', 'Sessenta', 'Setenta', 'Oitenta', 'Noventa'
    ];
    m_uni TEXT[] := ARRAY[
        '', 'Um', 'Dois', 'Três', 'Quatro', 'Cinco', 'Seis', 'Sete', 'Oito', 'Nove',
        'Dez', 'Onze', 'Doze', 'Treze', 'Quatorze', 'Quinze', 'Dezesseis', 'Dezessete', 'Dezoito', 'Dezenove'
    ];
BEGIN
    w_cen := CASE WHEN substr(num,1,1) = '' THEN 0 ELSE CAST(substr(num,1,1) AS INTEGER) END;
    w_dez := CASE WHEN substr(num,2,1) = '' THEN 0 ELSE CAST(substr(num,2,1) AS INTEGER) END;
    w_dez2 := CASE WHEN substr(num,2,2) = '' THEN 0 ELSE CAST(substr(num,2,2) AS INTEGER) END;
    w_uni := CASE WHEN substr(num,3,1) = '' THEN 0 ELSE CAST(substr(num,3,1) AS INTEGER) END;

    IF w_cen = 1 AND w_dez2 = 0 THEN
        w_tcen := 'Cem';
        w_tdez := '';
        w_tuni := '';
    ELSE
        IF w_dez2 < 20 THEN
            w_tcen := m_cen[w_cen + 1];
            w_tdez := m_uni[w_dez2 + 1];
            w_tuni := '';
        ELSE
            w_tcen := m_cen[w_cen + 1];
            w_tdez := m_dez[w_dez + 1];
            w_tuni := m_uni[w_uni + 1];
        END IF;
    END IF;

    w_ext := w_tcen;
    IF w_tdez <> '' THEN
        IF w_ext = '' THEN
            w_ext := w_tdez;
        ELSE
            w_ext := w_ext || ' e ' || w_tdez;
        END IF;
    END IF;
    IF w_tuni <> '' THEN
        IF w_ext = '' THEN
            w_ext := w_tuni;
        ELSE
            w_ext := w_ext || ' e ' || w_tuni;
        END IF;
    END IF;
    RETURN w_ext;
END;
$$;
```
## Exemplo de Uso

```sql
-- Exemplo de conversão
SELECT public.funcao_valor_por_extenso(1234567.89, 'Real', 'Reais');
-- Resultado esperado: "Um milhão, duzentos e trinta e quatro mil, quinhentos e sessenta e sete Reais e oitenta e nove Centavos"
```