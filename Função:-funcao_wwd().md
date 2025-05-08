# 📄 Função: funcao_wwd
---
## 🎯 Descrição Completa
Trigger que padroniza e preenche campos de auditoria e estado (quem_criou, quando_criou, quem_alterou, quando_alterou, ultima_acao, inativo) em tabelas de negócio.
Usa como função auxiliar para identificar o nome do usuário logado no ERP: funcao_registrar_sessao()

Essa função só pode ser utilizada nas tabelas que possuem as colunas:

|Coluna|Função|
|------|------|
|quando_criou|Data do INSERT|
|quem_criou|Usuário logado no sistema que inseriu|
|quando_alterou|Data do último UPDATE|
|quem_reativou|Usuário logado que fez última alteração|
|ultima_acao|Ultima ação executada|

---
## 🧩 Detalhamento do Funcionamento
- Recupera session_id e busca usuario_atual em temp_usuario.
- Define ultima_acao de acordo com TG_OP.
- Se INSERT, preenche quem_criou, quando_criou e seta inativo = false.
- Se UPDATE, preenche quem_alterou e quando_alterou.
- 🎯 Recuperação do usuário via variável de sessão app.session_id
- 🛡️ Substituição segura para 'SISTEMA' caso usuário não encontrado
- ⚡ Atualização automática dos campos de auditoria em INSERT e UPDATE

---
## ⚙️ Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_wwd()
RETURNS pg_catalog.trigger AS $BODY$
DECLARE
    usuario_atual TEXT;
    session_id TEXT;
BEGIN
    SELECT current_setting('app.session_id', true) INTO session_id;
    SELECT usuario INTO usuario_atual FROM temp_usuario WHERE usuario_uuid = session_id;
    usuario_atual := COALESCE(usuario_atual, 'SISTEMA');

    NEW.ultima_acao := CASE TG_OP
        WHEN 'INSERT' THEN 'I'
        WHEN 'UPDATE' THEN 'U'
    END;

    IF TG_OP = 'INSERT' THEN
        NEW.quem_criou := usuario_atual;
        NEW.quando_criou := CURRENT_TIMESTAMP;
        NEW.inativo := FALSE;
    ELSIF TG_OP = 'UPDATE' THEN
        NEW.quem_alterou := usuario_atual;
        NEW.quando_alterou := CURRENT_TIMESTAMP;
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
```
---
## 🧪 Gatilhos de Disparo
- `CREATE TRIGGER trg_wwd_<tabela> BEFORE INSERT OR UPDATE ON <tabela> FOR EACH ROW EXECUTE FUNCTION public.funcao_wwd();`
---
## 🧪 Roteiro de Testes
- Inserir nova linha e verificar campos quem_criou, quando_criou e inativo.
- Atualizar linha e verificar campos quem_alterou e quando_alterou.
- Verificar ultima_acao para ambos casos.
---
## 🧪 Testes Unitários Automáticos
```sql
-- Teste INSERT
INSERT INTO pedido(col1, col2, ...) VALUES(...);
-- Teste UPDATE
UPDATE pedido SET col1 = ... WHERE id = ...;
```
