# Conexão PostgreSQL em WLanguage

Este repositório contém exemplos de código em WLanguage para conectar e manipular bancos de dados PostgreSQL em aplicações WinDev, WebDev e WinDev Mobile.

> **Nota:** Este código utiliza as funções nativas em inglês do WLanguage com comentários em português do Brasil.

## Sumário

1. [Definição da Conexão](#definição-da-conexão)
2. [Teste de Conexão](#teste-de-conexão)
3. [Consulta de Dados](#consulta-de-dados)
4. [Inserção de Dados](#inserção-de-dados)
5. [Atualização de Dados](#atualização-de-dados)
6. [Transações](#transações)
7. [Fechamento da Conexão](#fechamento-da-conexão)
8. [Funções Principais](#funções-principais)

## Definição da Conexão

```wlanguage
// Definição da conexão com PostgreSQL
gscDBPostgres is a Connection
gscDBPostgres..Provider = hPostgreSQL
gscDBPostgres..Server = "localhost"
gscDBPostgres..Database = "minha_base"
gscDBPostgres..User = "postgres" 
gscDBPostgres..Password = "sua_senha"
gscDBPostgres..Port = 5432
gscDBPostgres..SimultaneousAccess = True
gscDBPostgres..CursorOptions = hoClientCursor
```

A variável `gscDBPostgres` deve ser declarada como variável global para estar disponível em todos os procedimentos da aplicação.

## Teste de Conexão

```wlanguage
// Procedimento para testar conexão com o banco
PROCEDURE TestarConexao()
IF HOpenConnection(gscDBPostgres) THEN
    Info("✅ Conexão bem-sucedida com o PostgreSQL!")
ELSE
    Error("❌ Falha na conexão: " + HErrorInfo())
END
```

## Consulta de Dados

```wlanguage
// Exemplo de consulta simples
PROCEDURE ConsultarDados()
LOCAL sReq is string
LOCAL dsQuery is DataSource
 
sReq = [
    SELECT id, nome, email
    FROM usuarios
    ORDER BY nome
]

// Executa a consulta
dsQuery = HExecuteQuery(sReq, gscDBPostgres)

// Verifica se encontrou registros
IF HOut(dsQuery) THEN
    Info("Nenhum registro encontrado")
ELSE
    // Percorre os registros
    FOR EACH dsQuery 
        Trace("ID: " + dsQuery.id + ", Nome: " + dsQuery.nome)
    END
END

// Fecha a fonte de dados
HClose(dsQuery)
```

## Inserção de Dados

```wlanguage
// Exemplo de inserção de dados
PROCEDURE InserirRegistro(sNome is string, sEmail is string)
LOCAL sReq is string
LOCAL nIDInserido is int

sReq = [
    INSERT INTO usuarios (nome, email)
    VALUES (:1, :2)
    RETURNING id
]

// Executa a inserção com parâmetros
nIDInserido = HExecuteSQLQuery(sReq, gscDBPostgres, sNome, sEmail)

IF HError() THEN
    Error("Erro ao inserir: " + HErrorInfo())
ELSE 
    Info("Registro inserido com sucesso! ID: " + nIDInserido)
END
```

## Atualização de Dados

```wlanguage
// Exemplo de atualização
PROCEDURE AtualizarRegistro(nID is int, sNovoNome is string)
LOCAL sReq is string

sReq = [
    UPDATE usuarios
    SET nome = :2
    WHERE id = :1
]

// Executa a atualização com parâmetros
HExecuteSQLQuery(sReq, gscDBPostgres, nID, sNovoNome)

IF HError() THEN
    Error("Erro ao atualizar: " + HErrorInfo())
ELSE 
    Info("Registro atualizado com sucesso!")
END
```

## Transações

```wlanguage
// Exemplo de transação
PROCEDURE OperacaoComTransacao()
LOCAL nRes is int

// Inicia a transação
IF HTransactionStart(gscDBPostgres) THEN
    // Executa operações...
    // (Inserções, atualizações, etc.)
    
    // Se tudo ocorreu bem, confirma a transação
    IF HTransactionEnd(gscDBPostgres) THEN
        Info("Transação completada com sucesso!")
    ELSE
        Error("Erro ao finalizar transação: " + HErrorInfo())
    END
ELSE
    Error("Erro ao iniciar transação: " + HErrorInfo())
END
```

## Fechamento da Conexão

```wlanguage
// Procedimento para fechar a conexão
PROCEDURE FecharConexao()
IF gscDBPostgres..State = hConnected THEN
    HCloseConnection(gscDBPostgres)
    Info("Conexão fechada")
END
```

## Funções Principais

| Função | Descrição |
|--------|-----------|
| `HOpenConnection` | Abre uma conexão com o banco de dados |
| `HCloseConnection` | Fecha uma conexão com o banco de dados |
| `HExecuteQuery` | Executa uma consulta SQL e retorna uma fonte de dados |
| `HExecuteSQLQuery` | Executa comandos SQL (INSERT, UPDATE, DELETE, etc.) |
| `HError` | Verifica se ocorreu um erro na última operação |
| `HErrorInfo` | Retorna informações sobre o último erro ocorrido |
| `HTransactionStart` | Inicia uma transação |
| `HTransactionEnd` | Finaliza e confirma uma transação |
| `HTransactionCancel` | Cancela uma transação em andamento |

> **Importante:** Sempre substitua os valores de conexão (servidor, usuário, senha) por valores reais do seu ambiente antes de usar este código em produção.

## Licença

Este código é disponibilizado para fins educacionais.

---

*WLanguage é uma marca registrada da PC SOFT.*
