# 📄 Documentação Técnica - funcao_montar_chave_nfe

## 📝 Descrição
Função PL/pgSQL responsável pela geração da chave de acesso da NF-e e NFC-e, com validações rigorosas de formato, consistência de dados e cálculo do dígito verificador (DV) via módulo 11.

## 🛠️ Recursos e Validações
- 💬 **RAISE NOTICE** para logar parâmetros recebidos
- 🧼 Limpeza automática do CNPJ utilizando `REGEXP_REPLACE`
- 🛡️ Validação rigorosa do código da UF conforme Receita Federal
- 📆 Conferência do campo AAMM com o mês atual e validade
- ⚡ Suporte completo a modelos NF-e (55) e NFC-e (65)
- ⚠️ Validação de tipo de emissão conforme padrões SEFAZ
- 🔢 Validação de comprimento de todos os campos (modelo, série, número, etc.)
- 🧮 Cálculo automático do DV da chave usando pesos cíclicos (2–9)

## 📜 Código da Função
```sql
CREATE OR REPLACE FUNCTION public.funcao_montar_chave_nfe(
    p_cuf TEXT,
    p_ano_mes TEXT,
    p_cnpj TEXT,
    p_modelo TEXT,
    p_serie TEXT,
    p_numero TEXT,
    p_tp_emis TEXT,
    p_codigo_numerico TEXT
) RETURNS TEXT AS
$$
DECLARE
    chave_sem_dv TEXT;
    dv INT;
    chave_final TEXT;
    pesos INT[] := ARRAY[2,3,4,5,6,7,8,9];
    soma INT := 0;
    i INT;
    digito INT;
    mes_int INT;
    aammdatual TEXT := TO_CHAR(CURRENT_DATE, 'YYMM');
    ufs_validas INT[] := ARRAY[12, 27, 13, 16, 29, 23, 53, 32, 52, 21, 31, 50, 51, 15, 25, 26, 22, 41, 33, 24, 43, 11, 14, 42, 28, 35, 17];
    cnpj_limpo TEXT;
BEGIN
    RAISE NOTICE 'Parametros recebidos -> cUF: %, ano_mes: %, cnpj: %, modelo: %, serie: %, numero: %, tp_emis: %, codigo_numerico: %',
        p_cuf, p_ano_mes, p_cnpj, p_modelo, p_serie, p_numero, p_tp_emis, p_codigo_numerico;

    cnpj_limpo := REGEXP_REPLACE(p_cnpj, '\D', '', 'g');

    IF p_cuf !~ '^\d{1,2}$' OR p_cuf::INT NOT IN (SELECT unnest(ufs_validas)) THEN
        RAISE EXCEPTION 'Código UF inválido (%): deve ser um dos códigos oficiais da Receita Federal', p_cuf;
    END IF;

    IF p_tp_emis IS NULL OR p_tp_emis NOT IN ('1','2','3','4','5','6','7','8','9') THEN
        RAISE EXCEPTION 'Tipo de emissão inválido: %, deve estar entre 1 e 9 conforme padrão SEFAZ', p_tp_emis
        USING HINT = 'Valores válidos: 1-Normal, 2-FS, 3-SCAN, 4-DPEC, 5-FSDA, 6-SVC-AN, 7-SVC-RS, 8-offline NFCe, 9-contingência NFCe';
    END IF;

    IF LENGTH(p_ano_mes) <> 4 OR p_ano_mes !~ '^\d{4}$' THEN
        RAISE EXCEPTION 'Ano/Mês inválido: deve ter 4 dígitos no formato AAMM';
    END IF;

    mes_int := CAST(SUBSTRING(p_ano_mes, 3, 2) AS INTEGER);
    IF mes_int < 1 OR mes_int > 12 THEN
        RAISE EXCEPTION 'Mês inválido em AAMM (%): deve estar entre 01 e 12', p_ano_mes;
    END IF;

    IF p_ano_mes <> aammdatual THEN
        RAISE EXCEPTION 'AAMM informado (%), diferente do AAMM atual (%)', p_ano_mes, aammdatual;
    END IF;

    IF LENGTH(p_modelo) <> 2 OR p_modelo !~ '^\d{2}$' THEN
        RAISE EXCEPTION 'Modelo inválido: deve ter 2 dígitos';
    END IF;

    IF LENGTH(p_serie) > 3 OR p_serie !~ '^\d{1,3}$' THEN
        RAISE EXCEPTION 'Série inválida: deve ter até 3 dígitos';
    END IF;

    IF LENGTH(p_numero) > 9 OR p_numero !~ '^\d{1,9}$' THEN
        RAISE EXCEPTION 'Número inválido: deve ter até 9 dígitos';
    END IF;

    IF LENGTH(p_tp_emis) <> 1 OR p_tp_emis !~ '^\d{1}$' THEN
        RAISE EXCEPTION 'Tipo de emissão inválido: deve ter 1 dígito';
    END IF;

    IF LENGTH(p_codigo_numerico) <> 8 OR p_codigo_numerico !~ '^\d{8}$' THEN
        RAISE EXCEPTION 'Código numérico inválido: deve ter 8 dígitos';
    END IF;

    chave_sem_dv := LPAD(p_cuf, 2, '0') ||
                    LPAD(p_ano_mes, 4, '0') ||
                    LPAD(cnpj_limpo, 14, '0') ||
                    LPAD(p_modelo, 2, '0') ||
                    LPAD(p_serie, 3, '0') ||
                    LPAD(p_numero, 9, '0') ||
                    LPAD(p_tp_emis, 1, '0') ||
                    LPAD(p_codigo_numerico, 8, '0');

    FOR i IN REVERSE LENGTH(chave_sem_dv)..1 LOOP
        digito := CAST(SUBSTRING(chave_sem_dv, i, 1) AS INTEGER);
        soma := soma + digito * pesos[((LENGTH(chave_sem_dv) - i) % 8) + 1];
    END LOOP;

    dv := 11 - (soma % 11);
    IF dv >= 10 THEN
        dv := 0;
    END IF;

    chave_final := chave_sem_dv || dv;
    RETURN chave_final;
END;
$$ LANGUAGE plpgsql;
```

## 🚀 Exemplo de Uso
```sql
SELECT funcao_montar_chave_nfe(
    '35',
    TO_CHAR(CURRENT_DATE, 'YYMM'),
    '12.345.678/0001-95',
    '55',
    '1',
    '1234',
    '1',
    '87654321'
);
```

---
Desenvolvido por **Cezar** • PostgreSQL 14 • 2025
