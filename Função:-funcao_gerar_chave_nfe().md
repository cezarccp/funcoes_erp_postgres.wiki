

## 1. Descrição Completa de Cada Função



 A função `funcao_gerar_chave_nfe` tem como objetivo gerar a chave de acesso da Nota Fiscal Eletrônica (NFe), validando previamente os campos essenciais para emissão e verificações fiscais obrigatórias. Está vinculada à tabela de notas fiscais, impedindo a geração em situações indevidas como notas já canceladas, sem dados obrigatórios ou já transmitidas. Ao final, monta e insere a chave gerada no campo `notcab_cnf`.
 




## 2. Detalhamento do Funcionamento



 A função executa diferentes validações com base na operação do gatilho (INSERT ou UPDATE):
 * Verifica obrigatoriedade de campos como modelo, tipo de emissão, série, número, data de emissão.
* Valida se já existe chave gerada, ou se a nota foi transmitida ou cancelada.
* Obtém dados da empresa (CNPJ e UF) e, com base na UF, o código IBGE (cUF).
* Calcula AAMM da data de emissão e formata o número da nota para 9 dígitos.
* Gera código numérico aleatório (8 dígitos para NFe) ou fixo (para NFCe).
* Chama `funcao_montar_chave_nfe` para montar a chave.
* Atualiza o campo `notcab_cnf` com a chave gerada e exibe um `RAISE NOTICE`.







## 3. Código SQL da Função



```

CREATE OR REPLACE FUNCTION "public"."funcao_gerar_chave_nfe"()
RETURNS "pg_catalog"."trigger" AS $BODY$
DECLARE
    v_chave_nfe TEXT;
    v_cnpj TEXT;
    v_uf TEXT;
    v_cuf TEXT;
    v_ano_mes TEXT;
    v_numero TEXT;
    v_codigo_numerico TEXT;
BEGIN
    IF TG_OP IN ('INSERT', 'UPDATE') THEN 
        IF NEW.notcab_mod IS NULL THEN 
            RAISE EXCEPTION 'Informe um dos modelos de documento válidos: 55 (NFe) ou 65 (NFCe)';
            RETURN NEW;
        END IF; 
        IF (NEW.notcab_tpemis IS NULL OR NEW.notcab_tpemis NOT IN ('1','2','3','4','5','6','7','8','9')) AND NEW.notcab_dhemi IS NOT NULL THEN
            RAISE EXCEPTION 'Tipo de emissão inválido: %, deve estar entre 1 e 9 conforme padrão SEFAZ', NEW.notcab_tpemis
            USING HINT = 'Valores válidos: 1-Normal, 2-FS, 3-SCAN, 4-DPEC, 5-FSDA, 6-SVC-AN, 7-SVC-RS, 8-offline NFCe, 9-contingência NFCe';
            RETURN NEW;
        END IF; 
        IF NEW.notcab_serie IS NULL THEN 
            RAISE EXCEPTION 'Informe o número de série para o documento';
            RETURN NEW;
        END IF; 
        IF NEW.notcab_nnf IS NULL THEN 
            RAISE EXCEPTION 'Informe o número do documento';
            RETURN NEW;
        END IF; 
        IF NEW.notcab_dhemi IS NULL THEN 
            RAISE NOTICE 'Informe a data de emissão do documento';
            RETURN NEW;
        END IF; 
    END IF;

    IF NEW.notcab_cnf IS NOT NULL THEN
        RAISE EXCEPTION 'Chave já foi gerada anteriormente não sendo possível gerar nova chave. Geração de chave NFe cancelada para ID %', NEW.id;
        RETURN NEW;
    END IF;

    IF TG_OP = 'UPDATE' AND
       NEW.notcab_mod = OLD.notcab_mod AND
       NEW.notcab_dt_cancelamento IS NOT DISTINCT FROM OLD.notcab_dt_cancelamento AND
       NEW.notcab_dhemi IS NOT DISTINCT FROM OLD.notcab_dhemi AND
       NEW.notcab_nprot IS NOT DISTINCT FROM OLD.notcab_nprot AND
       NEW.notcab_tpemis = OLD.notcab_tpemis AND
       NEW.notcab_serie = OLD.notcab_serie AND
       NEW.notcab_nnf = OLD.notcab_nnf AND
       NEW.notcab_dhrecbto IS NOT DISTINCT FROM OLD.notcab_dhrecbto THEN

        RAISE NOTICE 'Nenhuma informação relevante alterada. Chave NFe não será recalculada para ID %', NEW.id;
        RETURN NEW;
    END IF;

    IF NEW.notcab_mod NOT IN ('55', '65') THEN
        RAISE NOTICE 'Modelo de NFe inválido para geração de chave: %', NEW.notcab_mod
        USING HINT = 'São aceitos somente os modelos 55 (NFe) e 65 (NFCe)';
        RETURN NEW;
    END IF;

    IF NEW.notcab_dt_cancelamento IS NOT NULL AND NEW.notcab_dt_cancelamento > DATE '0001-01-01' THEN
        RAISE EXCEPTION 'Nota ID % cancelada, chave não será gerada.', NEW.id
        USING HINT = 'Não é possível gerar chave se a nota fiscal estiver cancelada';
        RETURN NEW;
    END IF;

    IF NEW.notcab_dhemi IS NULL OR NEW.notcab_dhemi <= DATE '0001-01-02' THEN
        RAISE EXCEPTION 'Data de emissão inválida para nota ID %, chave não será gerada.', NEW.id
        USING HINT = 'Documento precisa ser emitido primeiro para depois gerar a chave';
        RETURN NEW;
    END IF;

    IF NEW.notcab_nprot IS NOT NULL OR NEW.notcab_dhrecbto IS NOT NULL THEN
        RAISE EXCEPTION 'Nota ID % já transmitida, chave não será alterada.', NEW.id
        USING HINT = 'Nota já foi enviada a SEFAZ, confira o numero de protocolo e a data do recibo';
        RETURN NEW;
    END IF;

    IF NEW.notcab_tpemis IS NULL OR NEW.notcab_tpemis NOT IN ('1','2','3','4','5','6','7','8','9') THEN
        RAISE EXCEPTION 'Tipo de emissão inválido: %, deve estar entre 1 e 9 conforme padrão SEFAZ', NEW.notcab_tpemis
        USING HINT = 'Valores válidos: 1-Normal, 2-FS, 3-SCAN, 4-DPEC, 5-FSDA, 6-SVC-AN, 7-SVC-RS, 8-offline NFCe, 9-contingência NFCe';
    END IF;

    SELECT emp_cnpj, emp_uf INTO v_cnpj, v_uf FROM public.empresa WHERE id = NEW.notcab_id_empresa;
    IF v_cnpj IS NULL OR v_uf IS NULL THEN
        RAISE EXCEPTION 'Empresa inválida ou incompleta: CNPJ ou UF não encontrados (ID: %)', NEW.notcab_id_empresa;
    END IF;

    SELECT icms_codigo_ibge::text INTO v_cuf FROM public.trib_icms WHERE icms_uf = v_uf;
    IF v_cuf IS NULL THEN
        RAISE EXCEPTION 'UF % da empresa não encontrada na tabela trib_icms para obter cUF', v_uf;
    END IF;

    v_ano_mes := TO_CHAR(NEW.notcab_dhemi, 'YYMM');
    v_numero := LPAD(NEW.notcab_nnf::TEXT, 9, '0');

    IF NEW.notcab_mod = '55' THEN
        v_codigo_numerico := LPAD((FLOOR(random() * 100000000))::TEXT, 8, '0');
    ELSE
        v_codigo_numerico := '00000001';
    END IF;

    v_chave_nfe := public.funcao_montar_chave_nfe(
        v_cuf,
        v_ano_mes,
        v_cnpj,
        NEW.notcab_mod,
        NEW.notcab_serie,
        v_numero,
        NEW.notcab_tpemis,
        v_codigo_numerico
    );

    NEW.notcab_cnf := v_chave_nfe;
    RAISE NOTICE 'Chave NFe gerada com sucesso para ID %: %', NEW.id, v_chave_nfe;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
            
```



## 4. Gatilhos de Disparo


* [Trigger: (NOME\_A\_SER\_IDENTIFICADO) ON notacab, Moment: BEFORE, Evento: INSERT/UPDATE]




## 5. Roteiro de Testes


* Teste 1: Modelo nulo ou diferente de 55/65 - Deve gerar EXCEPTION.
* Teste 2: tpemis inválido ou nulo - Deve gerar EXCEPTION.
* Teste 3: nf já com chave gerada - Deve gerar EXCEPTION impedindo nova geração.
* Teste 4: nota já transmitida (nprot/dhrecbto preenchidos) - Deve gerar EXCEPTION.
* Teste 5: data de emissão vazia ou inválida - Deve gerar EXCEPTION.
* Teste 6: nota cancelada - Deve impedir geração da chave.
* Teste 7: dados da empresa incompletos - Deve impedir geração da chave.
* Teste 8: validação de UF não encontrada na tabela trib\_icms.
* Teste 9: sucesso completo com geração e gravação de chave.




⬅️ Voltar ao Portal

