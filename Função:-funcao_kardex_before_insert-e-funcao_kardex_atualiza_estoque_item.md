
# 📘 Documentação Completa: Integração Kardex x Estoque Item

---

## 🔧 Funções Envolvidas

- **`funcao_kardex_before_insert()`**
  - ⚡ Disparada via trigger **BEFORE INSERT** na tabela `kardex`
  - Responsável por zerar o saldo atual do item no estoque **antes de um lançamento do tipo 2 ou 3**, inserindo um movimento de ajuste automático

- **`funcao_kardex_atualiza_estoque_item()`**
  - ⚡ Disparada via trigger **AFTER INSERT/UPDATE/DELETE** na tabela `kardex`
  - Atualiza o saldo da tabela `estoque_item` de forma automática com base nos movimentos lançados

---

## 📑 Objetivo

Manter a consistência entre as movimentações registradas na tabela `kardex` e o saldo físico da tabela `estoque_item`, garantindo rastreabilidade e segurança de dados.

---

## 🧠 Funcionamento Técnico

### `funcao_kardex_before_insert`

- Verifica se o tipo de movimento é `2` ou `3` (ex: inventário, correção).
- Se houver saldo, insere automaticamente um lançamento de tipo `1` no `kardex` para zerar o estoque.
- Essa linha é gravada com 1 microsegundo antes da data original.
- Zera o valor da coluna `estq_estoque` da `estoque_item`.

### `funcao_kardex_atualiza_estoque_item`

- **INSERT:** Se o item ainda não existir no `estoque_item`, ele é criado. Em seguida, a quantidade do movimento é somada ao estoque.
- **DELETE:** O valor do campo `kar_qtdade_mov` é subtraído do estoque.
- **UPDATE:**
  - Se houve mudança em `empresa`, `produto` ou `local`, ele:
    - Estorna no estoque antigo;
    - Cria novo item no novo local, se necessário;
    - Aplica a nova quantidade no novo local.
  - Se não mudou a estrutura, apenas estorna e atualiza normalmente.

---

## 🧾 Código da Função `funcao_kardex_before_insert`

```plpgsql

CREATE OR REPLACE FUNCTION public.funcao_kardex_before_insert()
RETURNS trigger AS $BODY$
DECLARE
    v_saldo_atual numeric(16,6);
BEGIN
    IF NEW.kar_id_kardex_tmov IN (2, 3) THEN
        SELECT estq_estoque
          INTO v_saldo_atual
          FROM estoque_item
         WHERE estq_id_empresa = NEW.kar_id_empresa
           AND estq_id_loc_estq = NEW.kar_id_loc_estq
           AND estq_id_produto = NEW.kar_id_produto;

        IF FOUND THEN
            INSERT INTO kardex (
                kar_id_empresa,
                kar_id_loc_estq,
                kar_id_produto,
                kar_lote,
                kar_data,
                kar_tipo_documento,
                kar_ndoc,
                kar_serie_doc,
                kar_modelo_doc,
                kar_qtdade_mov,
                kar_cfop,
                kar_id_kardex_tmov
            ) VALUES (
                NEW.kar_id_empresa,
                NEW.kar_id_loc_estq,
                NEW.kar_id_produto,
                NEW.kar_lote,
                NEW.kar_data - interval '1 microseconds',
                NEW.kar_tipo_documento,
                NEW.kar_ndoc,
                NEW.kar_serie_doc,
                NEW.kar_modelo_doc,
                -v_saldo_atual,
                NEW.kar_cfop,
                1
            );

            UPDATE estoque_item
               SET estq_estoque = 0
             WHERE estq_id_empresa = NEW.kar_id_empresa
               AND estq_id_loc_estq = NEW.kar_id_loc_estq
               AND estq_id_produto = NEW.kar_id_produto;
        END IF;
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;

```

---

## 🧾 Código da Função `funcao_kardex_atualiza_estoque_item`

```plpgsql

CREATE OR REPLACE FUNCTION public.funcao_kardex_atualiza_estoque_item()
RETURNS trigger AS $BODY$
BEGIN
    IF (TG_OP = 'INSERT') THEN
        PERFORM 1 FROM estoque_item
         WHERE estq_id_empresa = NEW.kar_id_empresa
           AND estq_id_loc_estq = NEW.kar_id_loc_estq
           AND estq_id_produto = NEW.kar_id_produto;

        IF NOT FOUND THEN
            INSERT INTO estoque_item (
                estq_id_empresa,
                estq_id_loc_estq,
                estq_id_produto,
                estq_estoque,
                estq_qtdade_reser,
                estq_minimo,
                estq_maximo,
                estq_ressuprimento,
                estq_loc_rua,
                estq_loc_numero,
                estq_loc_andar,
                estq_loc_janela
            ) VALUES (
                NEW.kar_id_empresa,
                NEW.kar_id_loc_estq,
                NEW.kar_id_produto,
                0, 0, 0, 0, 0, '', '', '', ''
            );
        END IF;

        UPDATE estoque_item
           SET estq_estoque = estq_estoque + NEW.kar_qtdade_mov
         WHERE estq_id_empresa = NEW.kar_id_empresa
           AND estq_id_loc_estq = NEW.kar_id_loc_estq
           AND estq_id_produto = NEW.kar_id_produto;

    ELSIF (TG_OP = 'DELETE') THEN
        UPDATE estoque_item
           SET estq_estoque = estq_estoque - OLD.kar_qtdade_mov
         WHERE estq_id_empresa = OLD.kar_id_empresa
           AND estq_id_loc_estq = OLD.kar_id_loc_estq
           AND estq_id_produto = OLD.kar_id_produto;

    ELSIF (TG_OP = 'UPDATE') THEN
        IF OLD.kar_id_empresa != NEW.kar_id_empresa
        OR OLD.kar_id_loc_estq != NEW.kar_id_loc_estq
        OR OLD.kar_id_produto != NEW.kar_id_produto THEN

            UPDATE estoque_item
               SET estq_estoque = estq_estoque - OLD.kar_qtdade_mov
             WHERE estq_id_empresa = OLD.kar_id_empresa
               AND estq_id_loc_estq = OLD.kar_id_loc_estq
               AND estq_id_produto = OLD.kar_id_produto;

            PERFORM 1 FROM estoque_item
             WHERE estq_id_empresa = NEW.kar_id_empresa
               AND estq_id_loc_estq = NEW.kar_id_loc_estq
               AND estq_id_produto = NEW.kar_id_produto;

            IF NOT FOUND THEN
                INSERT INTO estoque_item (
                    estq_id_empresa,
                    estq_id_loc_estq,
                    estq_id_produto,
                    estq_estoque,
                    estq_qtdade_reser,
                    estq_minimo,
                    estq_maximo,
                    estq_ressuprimento,
                    estq_loc_rua,
                    estq_loc_numero,
                    estq_loc_andar,
                    estq_loc_janela
                ) VALUES (
                    NEW.kar_id_empresa,
                    NEW.kar_id_loc_estq,
                    NEW.kar_id_produto,
                    0, 0, 0, 0, 0, '', '', '', ''
                );
            END IF;
        ELSE
            UPDATE estoque_item
               SET estq_estoque = estq_estoque - OLD.kar_qtdade_mov
             WHERE estq_id_empresa = OLD.kar_id_empresa
               AND estq_id_loc_estq = OLD.kar_id_loc_estq
               AND estq_id_produto = OLD.kar_id_produto;
        END IF;

        UPDATE estoque_item
           SET estq_estoque = estq_estoque + NEW.kar_qtdade_mov
         WHERE estq_id_empresa = NEW.kar_id_empresa
           AND estq_id_loc_estq = NEW.kar_id_loc_estq
           AND estq_id_produto = NEW.kar_id_produto;
    END IF;

    RETURN NULL;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;

```

---

## 🔒 Segurança e Integridade

- Todas as ações são automatizadas através de triggers.
- Nenhuma alteração direta no estoque deve ser feita na `estoque_item`.
- A tabela `kardex` é a fonte de verdade para o controle do saldo.

---

📅 **Última revisão:** 30/04/2025 23:01
