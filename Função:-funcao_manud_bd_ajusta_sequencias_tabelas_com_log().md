# 📄 Função: funcao_manud_bd_ajusta_sequencias_tabelas_com_log

## 1. Descrição Completa

Essa função percorre todas as tabelas que possuem colunas definidas como SERIAL, calcula o maior valor existente em cada coluna e ajusta a sequência correspondente para que o próximo valor gerado seja sempre superior ao maior valor atual. Além disso, insere um registro de log em `audit_log_ajuste_sequencia` para rastreabilidade.

## 2. Detalhamento do Funcionamento

1. Identifica no catálogo do banco (`pg_class`, `pg_namespace`, `pg_attribute`) as colunas SERIAL.
2. Para cada coluna, obtém o maior valor existente (`MAX(coluna)`), garantindo no mínimo 1.
3. Executa `setval` na sequência para definir o próximo valor.
4. Insere registro de log em `audit_log_ajuste_sequencia`.
5. Emite `RAISE NOTICE` para cada sequência ajustada.

## 3. Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION public.funcao_manud_bd_ajusta_sequencias_tabelas_com_log()
  RETURNS void AS
$BODY$
DECLARE
    rec RECORD;
    nome_tabela TEXT;
    nome_coluna TEXT;
    nome_sequencia TEXT;
    maior_valor BIGINT;
BEGIN
    FOR rec IN
        SELECT 
            n.nspname AS esquema,
            c.relname AS tabela,
            a.attname AS coluna,
            pg_get_serial_sequence(format('%I.%I', n.nspname, c.relname), a.attname) AS sequencia
        FROM pg_class c
        JOIN pg_namespace n ON n.oid = c.relnamespace
        JOIN pg_attribute a ON a.attrelid = c.oid
        WHERE c.relkind = 'r'
          AND a.attnum > 0
          AND NOT a.attisdropped
          AND pg_get_serial_sequence(format('%I.%I', n.nspname, c.relname), a.attname) IS NOT NULL
    LOOP
        nome_tabela := format('%I.%I', rec.esquema, rec.tabela);
        nome_coluna := quote_ident(rec.coluna);
        nome_sequencia := rec.sequencia;

        EXECUTE format('SELECT COALESCE(MAX(%s), 0) FROM %s', nome_coluna, nome_tabela)
        INTO maior_valor;

        maior_valor := GREATEST(maior_valor, 1);

        EXECUTE format('SELECT setval(%L, %s, true)', nome_sequencia, maior_valor);

        INSERT INTO public.audit_log_ajuste_sequencia(tabela, coluna, sequencia, valor_ajustado)
        VALUES (rec.tabela, rec.coluna, nome_sequencia, maior_valor);

        RAISE NOTICE 'Ajustado: % → %', nome_sequencia, maior_valor;
    END LOOP;

    RAISE NOTICE 'Todos os ajustes foram logados com sucesso!';
END;
$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
```

## 4. Triggers Vinculadas

Nenhuma trigger vinculada.

## 5. Roteiro de Testes

- Cenário baseline: criar tabela de teste com coluna SERIAL, inserir registros e verificar comportamento de sequência.
- Sequência defasada: inserir manualmente valores altos (setval), executar a função e validar o próximo nextval.
- Tabelas sem dados: criar nova tabela com SERIAL sem registros; executar função e garantir sequência iniciada em 1.
- Validação de log: consultar audit_log_ajuste_sequencia para confirmar as entradas.

## 6. Testes Unitários Automáticos

```plpgsql
DO $$
BEGIN
  PERFORM public.funcao_ajusta_sequencias_tabelas_com_log();
  -- Teste de nextval em sequência conhecida
  RAISE NOTICE 'Teste de nextval: %', nextval('public.sua_tabela_id_seq');
END;
$$ LANGUAGE plpgsql;
```

## 7. Rollback Automático para Triggers

Não se aplica para esta função.

## 8. Nome dos Arquivos

- documentacao_funcao_funcao_ajusta_sequencias_tabelas_com_log.html
- documentacao_funcao_funcao_ajusta_sequencias_tabelas_com_log.md

## 9. Metadados

- **Função:** funcao_ajusta_sequencias_tabelas_com_log
- **Versão do Template:** 1.0.0
- **Gerado em:** 09/05/2025 22:27

## 11. Badges Visuais de Status

![status-crítica](https://img.shields.io/badge/status-cr%C3%ADtica-red)
