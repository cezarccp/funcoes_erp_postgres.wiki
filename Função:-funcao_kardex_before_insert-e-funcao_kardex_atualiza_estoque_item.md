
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

# Documentação das Triggers de Controle de Estoque

## Introdução

Este documento detalha o funcionamento das triggers responsáveis pela manutenção automática de saldos de estoque no sistema. O controle é feito através de duas tabelas principais:

1. **kardex** - Registra todas as movimentações de estoque (entradas, saídas, ajustes)
2. **estoque_item** - Mantém o saldo atual consolidado de cada produto em cada local de estoque

As triggers atuam como mecanismo automático para garantir que a cada lançamento no kardex, o saldo na tabela estoque_item seja atualizado corretamente.

## Estrutura das Tabelas

### Tabela: kardex

Esta tabela registra todas as movimentações de estoque, como uma espécie de "livro-razão" das operações.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | int4 | ID autoincremental da movimentação |
| kar_id_empresa | int4 | ID da empresa |
| kar_id_loc_estq | int4 | ID do local de estoque |
| kar_id_produto | int4 | ID do produto |
| kar_lote | varchar(30) | Lote do produto |
| kar_data | timestamp(6) | Data/hora da movimentação (default: now()) |
| kar_tipo_documento | varchar(5) | Tipo do documento (CI, OM, NF, OF, PED) |
| kar_ndoc | int4 | Número do documento |
| kar_serie_doc | varchar(10) | Série do documento |
| kar_modelo_doc | varchar(10) | Modelo do documento |
| kar_qtdade_mov | numeric(16,6) | Quantidade movimentada (+ para entrada, - para saída) |
| kar_cfop | varchar(5) | CFOP do documento |
| kar_id_kardex_tmov | int4 | ID do tipo de movimento (referência à tabela kardex_tmov) |

**Índices:**
- Chave primária: id
- idx_kardex_chave_composta: (kar_id_empresa, kar_id_loc_estq, kar_id_produto, kar_lote, kar_data)
- idx_kardex_data: (kar_data)
- idx_kardex_data_id_produto: (kar_id_empresa, kar_id_loc_estq, kar_id_produto, kar_data)
- idx_kardex_id_produto: (kar_id_produto)
- idx_kardex_lote: (kar_lote)

### Tabela: estoque_item

Esta tabela armazena os saldos atuais de estoque de cada produto em cada local.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | int4 | ID autoincremental do item de estoque |
| estq_id_empresa | int4 | ID da empresa |
| estq_id_loc_estq | int4 | ID do local de estoque |
| estq_id_produto | int4 | ID do produto |
| estq_estoque | numeric(16,6) | Saldo atual do estoque |
| estq_qtdade_reser | numeric(16,6) | Quantidade reservada |
| estq_minimo | numeric(16,6) | Estoque mínimo |
| estq_maximo | numeric(16,6) | Estoque máximo |
| estq_ressuprimento | numeric(16,6) | Ponto de ressuprimento |
| estq_loc_rua | varchar(255) | Rua de localização (endereçamento físico) |
| estq_loc_numero | varchar(255) | Número na rua (endereçamento físico) |
| estq_loc_andar | varchar(255) | Andar (endereçamento físico) |
| estq_loc_janela | varchar(255) | Janela no andar (endereçamento físico) |

**Índices:**
- Chave primária: id
- uk_estoque_item_chave: UNIQUE (estq_id_empresa, estq_id_loc_estq, estq_id_produto)

## Triggers e Funções

### 1. Trigger: tg_funcao_kardex_before_insert

**Quando dispara:** BEFORE INSERT na tabela kardex
**Propósito:** Realizar o zeramento de estoque antes de inserções de certos tipos de movimentos

#### Função: funcao_kardex_before_insert()

Esta função é responsável por zerar o estoque quando um movimento do tipo 2 ou 3 (possivelmente inventário ou abertura de estoque) está sendo registrado. 

**Comportamento:**
1. Verifica se o movimento sendo inserido é do tipo 2 ou 3
2. Se for, consulta o saldo atual do produto no estoque
3. Se encontrar um saldo existente:
   - Insere um movimento de ajuste zerador (tipo 1) um microssegundo antes do movimento atual
   - Atualiza o estoque zerando-o na tabela estoque_item

**Lógica de Negócio:**
- Esta trigger é essencial para garantir que movimentos como inventário ou abertura partam de um saldo zero, evitando duplicidade ou inconsistência
- A inserção de um movimento de zeramento antes do novo movimento mantém o histórico auditável

**Código Chave:**
```sql
-- Só age se for tmov 2 ou 3
IF NEW.kar_id_kardex_tmov IN (2, 3) THEN
    -- Obtém o saldo atual do estoque
    SELECT estq_estoque INTO v_saldo_atual
    FROM estoque_item
    WHERE estq_id_empresa = NEW.kar_id_empresa
    AND estq_id_loc_estq = NEW.kar_id_loc_estq
    AND estq_id_produto = NEW.kar_id_produto;

    -- Se existir estoque, zera
    IF FOUND THEN
        -- 1. Insere movimento de zeramento no kardex
        INSERT INTO kardex (...) VALUES (..., -v_saldo_atual, ..., 1);
        
        -- 2. Zera o estoque
        UPDATE estoque_item SET estq_estoque = 0 WHERE ...;
    END IF;
END IF;
```

### 2. Trigger: tg_funcao_kardex_atualiza_estoque_item

**Quando dispara:** AFTER INSERT, UPDATE ou DELETE na tabela kardex
**Propósito:** Atualizar os saldos de estoque na tabela estoque_item de acordo com as movimentações do kardex

#### Função: funcao_kardex_atualiza_estoque_item()

Esta função é o coração do sistema de controle de estoque, gerenciando os saldos com base nas operações realizadas na tabela kardex.

**Comportamento:**

**Para INSERT:**
1. Verifica se o item de estoque já existe para a combinação empresa/local/produto
2. Se não existir, cria o registro com saldos zerados
3. Atualiza o estoque somando a quantidade movimentada

**Para DELETE:**
1. Estorna o valor da movimentação excluída subtraindo-o do saldo atual

**Para UPDATE:**
1. Verifica se houve alteração na chave (empresa/local/produto)
   - Se sim, estorna do antigo e verifica/cria o novo
   - Se não, apenas estorna a quantidade anterior
2. Aplica a nova quantidade ao saldo do estoque

**Lógica de Negócio:**
- Garante que todo movimento no kardex tenha reflexo imediato no saldo do estoque
- Mantém a consistência entre as duas tabelas
- Cria automaticamente registros de estoque se necessário

**Código Chave para INSERT:**
```sql
-- Verifica se já existe item no estoque
PERFORM 1 FROM estoque_item
 WHERE estq_id_empresa = NEW.kar_id_empresa
   AND estq_id_loc_estq = NEW.kar_id_loc_estq
   AND estq_id_produto = NEW.kar_id_produto;

-- Se não existe, insere
IF NOT FOUND THEN
    INSERT INTO estoque_item (...) VALUES (...);
END IF;

-- Atualiza o estoque
UPDATE estoque_item
   SET estq_estoque = estq_estoque + NEW.kar_qtdade_mov
 WHERE ...;
```

## Outras Triggers na Tabela kardex

### 3. Trigger: tg_funcao_proibi_delete

**Quando dispara:** BEFORE DELETE (atualmente desabilitada)
**Propósito:** Evitar a exclusão de registros do kardex para garantir a integridade do histórico

### 4. Trigger: tg_funcao_proibi_update

**Quando dispara:** BEFORE UPDATE
**Propósito:** Evitar a alteração de registros do kardex para garantir a integridade do histórico

## Fluxo de Operações

### Cenário 1: Entrada de mercadoria (kar_qtdade_mov positivo)
1. Registro inserido no kardex
2. Trigger tg_funcao_kardex_atualiza_estoque_item dispara
3. Se o item não existir em estoque_item, é criado
4. Quantidade é somada ao saldo de estoque

### Cenário 2: Saída de mercadoria (kar_qtdade_mov negativo)
1. Registro inserido no kardex
2. Trigger tg_funcao_kardex_atualiza_estoque_item dispara
3. Quantidade é subtraída do saldo de estoque

### Cenário 3: Inventário ou redefinição de estoque (kar_id_kardex_tmov = 2 ou 3)
1. Trigger tg_funcao_kardex_before_insert dispara
2. Saldo atual é consultado
3. Um movimento de ajuste (tipo 1) é inserido para zerar o estoque
4. Estoque é zerado na tabela estoque_item
5. O registro original é inserido no kardex
6. Trigger tg_funcao_kardex_atualiza_estoque_item dispara
7. A nova quantidade é aplicada ao estoque zerado

## Tipos de Movimento (kar_id_kardex_tmov)

Baseado no código, identificamos os seguintes tipos de movimento:
- **Tipo 1:** Movimento de ajuste (usado para zerar estoque)
- **Tipo 2 e 3:** Movimentos especiais que requerem zeramento prévio (possivelmente inventário e abertura)

## Considerações e Recomendações

1. **Integridade da auditoria:** As triggers tg_funcao_proibi_delete e tg_funcao_proibi_update estão implementadas para garantir que registros do kardex não sejam alterados após o lançamento, preservando assim o histórico de movimentações. Atualmente, a trigger de proibição de exclusão está desabilitada.

2. **Atomicidade de operações:** A combinação das duas triggers garante que as operações sejam atômicas - ou todas as alterações são feitas ou nenhuma.

3. **Índices bem estruturados:** Os índices na tabela kardex estão bem projetados para otimizar as consultas frequentes, facilitando pesquisas por data, produto e combinações de chaves.

4. **Para habilitação da trigger de proibição de exclusão:** Conforme comentário na definição da tabela kardex, há a intenção de habilitar as triggers de proibição de alteração e exclusão após os testes completos para garantir maior integridade dos dados.

5. **Logs de auditoria:** Para uma auditoria ainda mais completa, poderia ser considerada a implementação de logs adicionais para registrar quem e quando realizou cada operação.

