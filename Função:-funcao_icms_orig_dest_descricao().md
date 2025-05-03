# Função: funcao_icms_orig_dest_descricao

**Versão:** 1.0.0  
**Data:** 03/05/2025 15:32  
**Status:** ![experimental](https://img.shields.io/badge/status-experimental-yellow)

## 1. Descrição Completa
Gera a descrição da relação de ICMS entre as UFs de origem e destino, concatenando os códigos das UFs com ' x ' e atribuindo ao campo `nome`.

## 2. Detalhamento do Funcionamento
1. Disparada antes de `INSERT` ou `UPDATE` na tabela `trib_icms_orig_dest`.  
2. Concatena `NEW.icmsod_uf_origem`, o literal `' x '` e `NEW.icmsod_uf_destino`.  
3. Atribui o resultado a `NEW.nome` e retorna `NEW`.

## 3. Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_icms_orig_dest_descricao()
  RETURNS trigger AS $$
BEGIN
  NEW.nome := NEW.icmsod_uf_origem || ' x ' || NEW.icmsod_uf_destino;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

## 4. Triggers Vinculadas
- `tg_funcao_icms_orig_dest_descricao` — BEFORE INSERT OR UPDATE ON `trib_icms_orig_dest`

## 5. Roteiro de Testes
- Inserir registro com `icmsod_uf_origem='SP'` e `icmsod_uf_destino='RJ'` e verificar `nome='SP x RJ'`.  
- Atualizar `icmsod_uf_origem` ou `icmsod_uf_destino` e validar atualização de `nome`.

## 6. Testes Unitários Automáticos
```sql
DO $$
DECLARE
  rec record;
BEGIN
  INSERT INTO trib_icms_orig_dest (
    id, inativo, icmsod_uf_origem, icmsod_uf_destino
  ) VALUES (999, FALSE, 'MG', 'BA') RETURNING nome INTO rec;
  RAISE NOTICE 'Nome gerado: %', rec.nome; -- Esperado: MG x BA
END;
$$;
```

## 7. Rollback Automático para Triggers
Não utiliza `RAISE EXCEPTION`, portanto não aciona rollback automático. Para validar e abortar transações, inclua exceções conforme necessidade.
