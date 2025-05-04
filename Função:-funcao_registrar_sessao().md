---
name: funcao_registrar_sessao
version: 1.0.0
date: 04/05/2025 16:20
status: Produção
---

# funcao_registrar_sessao

## 1. Descrição Completa
A função `funcao_registrar_sessao` gera um identificador único (UUID) para a sessão do usuário logado no ERP. Ela armazena esse UUID juntamente com o nome do usuário e do sistema na tabela `temp_usuario` e define a configuração de sessão `app.session_id`, permitindo que outras funções (como `funcao_audit_log` e `funcao_wwd`) saibam qual é o usuário da aplicação que executou a operação.

## 2. Detalhamento do Funcionamento
1. **Geração do UUID:**  
   - Declara `sessao_id` como `gen_random_uuid()`.  
2. **Inserção em temp_usuario:**  
   - Insere `(usuario, usuario_uuid, usuario_sistema)` em `temp_usuario`.  
3. **Configuração de sessão:**  
   - Executa `PERFORM set_config('app.session_id', sessao_id::TEXT, false)`.  
4. **Retorno:**  
   - Retorna o `sessao_id` gerado para uso pelo ERP.

## 3. Código SQL Completo
```sql
CREATE OR REPLACE FUNCTION public.funcao_registrar_sessao(
    usuario text,
    sistema text
)
RETURNS pg_catalog.uuid AS $BODY$
DECLARE
    sessao_id uuid := gen_random_uuid();
BEGIN
    -- Função que identifica o usuário logado no sistema para gerar sessão UUID
    INSERT INTO temp_usuario(usuario, usuario_uuid, usuario_sistema)
    VALUES (usuario, sessao_id, sistema);

    PERFORM set_config('app.session_id', sessao_id::TEXT, false);
    RETURN sessao_id;
END;
$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
```

## 4. Triggers Vinculadas
Não aplicável (é função de chamada direta).

## 5. Roteiro de Testes
- Chamar a função com parâmetros válidos e confirmar retorno de UUID.  
- Verificar inserção de linha em `temp_usuario`.  
- Validar que `show app.session_id;` retorna o UUID gerado.

## 6. Testes Unitários Automáticos
```plpgsql
DO $$
DECLARE
    sid uuid;
BEGIN
    sid := public.funcao_registrar_sessao('usuario_teste','ERP');
    RAISE NOTICE 'Sessão criada: %', sid;
END;
$$;
```