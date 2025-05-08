
# Documentação Técnica - funcao_desativa_registro

## Controle de Inativação/Reativação de Registros

---

## 📄 Descrição

Função trigger que gerencia automaticamente os campos de inativação e reativação de registros usando o usuário da aplicação, identificado pela variável `app.session_id`.

Essa função só pode ser usada nas tabelas que possuem as colunas:

|Coluna|Função|
|------|------|
|quando_inativou|Data inativação|
|quem_inativou|Usuário logado no sistema que inativou|
|quando_reativou|Data da reativação|
|quem_reativou|Usuário logado no sistema que inativou|
|ultima_acao|Ultima ação executada|


---

## 🛠️ Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_desativa_registro()
RETURNS trigger AS $$
DECLARE
    usuario_atual TEXT;
    session_id TEXT;
BEGIN
    SELECT current_setting('app.session_id', true) INTO session_id;
    SELECT usuario INTO usuario_atual FROM temp_usuario WHERE usuario_uuid = session_id;

    IF NEW.inativo = TRUE AND NEW.inativo <> OLD.inativo THEN
        NEW.quando_inativou = CURRENT_TIMESTAMP;
        NEW.quem_inativou = usuario_atual;
    END IF;

    IF NEW.inativo = FALSE AND NEW.inativo <> OLD.inativo THEN
        NEW.quando_reativou = CURRENT_TIMESTAMP;
        NEW.quem_reativou = usuario_atual;
    END IF;

    RETURN NEW;
END;
$$
LANGUAGE plpgsql
VOLATILE
COST 100;
```

---

## 🔍 Exemplos de Uso

```sql
-- Criar trigger associada
CREATE TRIGGER trigger_desativa_registro
BEFORE UPDATE ON sua_tabela
FOR EACH ROW
WHEN (OLD.inativo IS DISTINCT FROM NEW.inativo)
EXECUTE PROCEDURE public.funcao_desativa_registro();

-- Atualizar para inativo
UPDATE sua_tabela SET inativo = TRUE WHERE id = 1;

-- Atualizar para ativo
UPDATE sua_tabela SET inativo = FALSE WHERE id = 1;
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 28/04/2025  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
