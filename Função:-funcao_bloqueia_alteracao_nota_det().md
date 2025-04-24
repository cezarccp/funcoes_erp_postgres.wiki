
# Função: `funcao_bloqueia_alteracao_nota_det`

## 📄 Descrição
Função trigger criada para impedir alterações (`UPDATE`) ou remoções (`DELETE`) de registros na tabela `nota_det` quando a nota fiscal associada já foi **emitida** ou **cancelada**.

## 🎯 Objetivo
Assegurar a integridade dos dados impedindo modificações em notas que já foram concluídas em seu ciclo de vida.

## 🧠 Lógica da Função
1. A função é executada antes de `DELETE` ou `UPDATE`.
2. Obtém os dados da nota associada através do campo `notdet_id_nota_cab`.
3. Se a nota já foi emitida (`notcab_dhemi IS NOT NULL`), ou cancelada (`notcab_dt_cancelamento IS NOT NULL`), lança uma exceção.
4. Retorna `OLD` para `DELETE` e `NEW` para `UPDATE`, garantindo o comportamento correto da trigger.

## ✅ Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_alteracao_nota_det()
RETURNS trigger AS
$$
DECLARE
  v_dhemi      nota_cab.notcab_dhemi%TYPE;              
  v_dt_cancel  nota_cab.notcab_dt_cancelamento%TYPE;    
BEGIN
  -- Obtemos os dados da nota associada (via NEW para UPDATE ou OLD para DELETE)
  SELECT notcab_dhemi, notcab_dt_cancelamento
    INTO v_dhemi, v_dt_cancel
  FROM public.nota_cab
  WHERE id = COALESCE(NEW.notdet_id_nota_cab, OLD.notdet_id_nota_cab);

  -- Verifica se a nota já foi emitida
  IF v_dhemi IS NOT NULL THEN
    RAISE EXCEPTION 'Não é permitida manutenção nos itens da nota após a sua emissão!';
  -- Verifica se a nota já foi cancelada
  ELSIF v_dt_cancel IS NOT NULL THEN
    RAISE EXCEPTION 'Não é permitida manutenção nos itens da nota após o seu cancelamento!';
  END IF;

  -- Retorno adequado à operação
  IF TG_OP = 'DELETE' THEN
    RAISE NOTICE '>>> Retornando OLD para DELETE';
    RETURN OLD;
  ELSE
    RAISE NOTICE '>>> Retornando NEW para UPDATE';
    RETURN NEW;
  END IF;
END;
$$ LANGUAGE plpgsql VOLATILE;
```

## 🛡️ Boas práticas aplicadas
- Verificação da existência de emissão/cancelamento.
- Comando `RETURN` ajustado conforme o tipo da operação.
- Mensagens de `NOTICE` para auditoria.
- Comentários explicativos claros.
