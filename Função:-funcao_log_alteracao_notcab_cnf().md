# 📌 Documentação Técnica da Função Trigger `funcao_log_alteracao_notcab_cnf()`

## 📖 Objetivo da Função
Registrar automaticamente alterações realizadas na coluna **notcab_cnf** da tabela **nota_cab**, guardando o valor anterior na tabela de log **nota_chave_nfe_log**.

## 🛠️ Código SQL Completo da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_log_alteracao_notcab_cnf()
RETURNS trigger AS $$
BEGIN
    -- Verifica se o valor de notcab_cnf foi alterado
    IF (TG_OP = 'UPDATE') AND (NEW.notcab_cnf IS DISTINCT FROM OLD.notcab_cnf) THEN
        -- Insere registro no log com valor antigo da coluna
        INSERT INTO public.nota_chave_nfe_log (
            notlogchv_id_nota_cab,
            notlogchv_data_oco,
            notlogchv_cnf
        ) VALUES (
            NEW.id,
            CURRENT_TIMESTAMP,
            OLD.notcab_cnf
        );
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## 🔗 Trigger Associada (recomendação)

```sql
CREATE TRIGGER trg_log_alteracao_notcab_cnf
AFTER UPDATE OF notcab_cnf
ON public.nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_log_alteracao_notcab_cnf();
```

## 📋 Exemplo de uso prático

Ao executar o seguinte comando SQL:

```sql
UPDATE public.nota_cab
SET notcab_cnf = '87654321'
WHERE id = 25;
```

Será gerado automaticamente um registro semelhante a:

| id | notlogchv_id_nota_cab | notlogchv_data_oco | notlogchv_cnf (valor antigo) |
|----|-----------------------|--------------------|-------------------------------|
| 1  | 25                    | 2025-04-21 20:25:00| 12345678                      |

## 🔧 Sugestões adicionais para otimização

Para melhor desempenho em consultas ao log, recomenda-se criar o seguinte índice:

```sql
CREATE INDEX idx_nota_chave_nfe_log_id_nota_cab ON nota_chave_nfe_log(notlogchv_id_nota_cab);
```

## 📌 Benefícios da Implementação
- Garante auditoria eficiente e automatizada.
- Maior segurança e integridade nos dados críticos.
- Facilidade em auditorias futuras.

---

*Documentação gerada automaticamente em: 21/04/2025 22:44:23*
