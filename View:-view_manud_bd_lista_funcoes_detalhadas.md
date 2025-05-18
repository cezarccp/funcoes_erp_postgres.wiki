# Documentação da View: view_manud_bd_lista_funcoes_detalhadas

**Objetivo:**  
Listar todas as funções do banco que possuem o prefixo `funcao_`, exibindo schema, nome, argumentos, retorno, linguagem, comentário e tipo de função.

---

## 1. Descrição Completa

Esta view facilita a auditoria e o inventário das funções definidas pelo usuário, filtrando especificamente aquelas cujo nome começa com `funcao_`.

---

## 2. Detalhamento do Funcionamento

- **Fonte de dados**: tabelas de catálogo do PostgreSQL (`pg_proc`, `pg_namespace`, `pg_language`, `pg_description`).  
- **Filtro**: `p.proname ~~* 'funcao_%'` (nome inicia com `funcao_`).  
- **Colunas**:
  - `schema`: schema da função.
  - `nome_funcao`: nome da função/procedure.
  - `argumentos`: lista de argumentos no formato de assinatura.
  - `retorno`: tipo de retorno ou conjunto.
  - `linguagem`: linguagem de implementação.
  - `comentario`: descrição/documentação associada.
  - `tipo`: categorização conforme `prokind` (normal, procedure, agregada, janela).

---

## 3. Código SQL

```sql
CREATE VIEW "public"."view_manud_bd_lista_funcoes_detalhadas" AS
 SELECT n.nspname AS schema,
    p.proname AS nome_funcao,
    pg_get_function_identity_arguments(p.oid) AS argumentos,
    pg_get_function_result(p.oid) AS retorno,
    l.lanname AS linguagem,
    d.description AS comentario,
        CASE
            WHEN p.prokind = 'f'::"char" THEN 'função normal'::text
            WHEN p.prokind = 'p'::"char" THEN 'procedure'::text
            WHEN p.prokind = 'a'::"char" THEN 'função agregada'::text
            WHEN p.prokind = 'w'::"char" THEN 'função janela'::text
            ELSE 'desconhecido'::text
        END AS tipo
   FROM pg_proc p
     JOIN pg_namespace n ON n.oid = p.pronamespace
     JOIN pg_language l ON l.oid = p.prolang
     LEFT JOIN pg_description d ON d.objoid = p.oid
  WHERE p.proname ~~* 'funcao_%'::text
  ORDER BY n.nspname, p.proname;

ALTER TABLE "public"."view_manud_bd_lista_funcoes_detalhadas" OWNER TO "postgres";

COMMENT ON VIEW "public"."view_manud_bd_lista_funcoes_detalhadas" IS
  'Lista todas as funções existentes no banco com prefixo: ''funcao''';
```

---

**Metadados**  
- **View:** view_manud_bd_lista_funcoes_detalhadas  
- **Versão:** 1.0  
- **Status:** experimental  
- **Última revisão:** 18/05/2025 18:00  
