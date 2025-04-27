## Descrição

Função PL/pgSQL responsável por registrar automaticamente os campos de auditoria (quem criou, quando criou, quem alterou e quando alterou) nas tabelas da aplicação, utilizando como base a sessão da aplicação e não o usuário do banco de dados.

## Recursos e Validações

- 🎯 Recuperação do usuário via variável de sessão app.session_id
- 🛡️ Substituição segura para 'SISTEMA' caso usuário não encontrado
- ⚡ Atualização automática dos campos de auditoria em INSERT e UPDATE
- 📅 Controle de status ativo para novos registros (campo inativo como FALSE)

`app.session_id`
`inativo`
## Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_wwd()
RETURNS trigger
AS
$BODY$
DECLARE
    usuario_atual TEXT;
    session_id TEXT;
BEGIN
    -- Busca a sessão atual da aplicação
    SELECT current_setting('app.session_id', TRUE) INTO session_id;

    -- Busca o usuário correspondente à sessão
    SELECT usuario INTO usuario_atual 
    FROM temp_usuario 
    WHERE usuario_uuid = session_id;

    -- Se não encontrar usuário, define como 'SISTEMA'
    usuario_atual := COALESCE(usuario_atual, 'SISTEMA');

    -- Registra a ação executada
    NEW.ultima_acao := CASE TG_OP 
                           WHEN 'INSERT' THEN 'I'
                           WHEN 'UPDATE' THEN 'U'
                       END;

    -- Se for inserção
    IF (TG_OP = 'INSERT') THEN
        NEW.quem_criou := usuario_atual;
        NEW.quando_criou := CURRENT_TIMESTAMP;
        NEW.inativo := FALSE;
    END IF;

    -- Se for alteração
    IF (TG_OP = 'UPDATE') THEN 
        NEW.quem_alterou := usuario_atual;
        NEW.quando_alterou := CURRENT_TIMESTAMP;
    END IF;

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql 
VOLATILE
COST 100;
```
## Exemplo de Uso

```sql
-- Exemplo de criação de trigger usando a função funcao_wwd
CREATE TRIGGER trg_exemplo_wwd
BEFORE INSERT OR UPDATE ON tabela_exemplo
FOR EACH ROW
EXECUTE FUNCTION public.funcao_wwd();
```