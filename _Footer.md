
# 📘 Função `funcao_gerar_chave_nfe()`

> Gera a chave de acesso da NFe automaticamente ao inserir ou atualizar registros na tabela `nota_cab`.

---

## ✅ Regras de execução

A função só será executada se:

- Os seguintes campos NÃO forem nulos:
  - `notcab_mod`, `notcab_dhemi`, `notcab_tpemis`, `notcab_serie`, `notcab_nnf`
- O campo `notcab_cnf` estiver **vazio** (chave ainda não gerada)
- O modelo da nota (`notcab_mod`) for `55` ou `65`
- A nota **não estiver cancelada** (`notcab_dt_cancelamento` inválida ou nula)
- A nota **ainda não tiver sido transmitida** (`notcab_nprot` e `notcab_dhrecbto` nulos)
- O tipo de emissão (`notcab_tpemis`) for válido (`1` a `9`)
- No caso de `UPDATE`, algum dos campos relevantes tenha sido alterado

---

## 🔍 Campos utilizados

| Campo `nota_cab`        | Finalidade                            |
|-------------------------|----------------------------------------|
| `notcab_mod`            | Modelo da nota                         |
| `notcab_dhemi`          | Data/hora de emissão                   |
| `notcab_tpemis`         | Tipo de emissão                        |
| `notcab_serie`          | Série da nota                          |
| `notcab_nnf`            | Número da nota                         |
| `notcab_id_empresa`     | Para obter CNPJ e UF da empresa        |
| `notcab_dt_cancelamento`, `notcab_nprot`, `notcab_dhrecbto` | Validações da nota |

---

## 🧠 Lógica da função

1. Valida os campos obrigatórios
2. Verifica se a chave já existe (`notcab_cnf`)
3. Bloqueia geração se não houver alterações no `UPDATE`
4. Consulta o CNPJ e UF da empresa
5. Busca o código IBGE (`cUF`) da UF na tabela `trib_icms`
6. Gera:
   - Ano/Mês (AAMM)
   - Número da nota com `LPAD` (9 dígitos)
   - Código numérico aleatório (8 dígitos)
7. Chama a função `funcao_montar_chave_nfe(...)`
8. Salva a chave gerada no campo `notcab_cnf`

---

## 📋 Exemplo de uso

A função é associada a uma trigger `BEFORE INSERT OR UPDATE` na tabela `nota_cab`:

```sql
CREATE TRIGGER trg_gerar_chave_nfe
BEFORE INSERT OR UPDATE ON public.nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_gerar_chave_nfe();
```

---

## 🛠️ Dependência

Essa função depende da `public.funcao_montar_chave_nfe(...)` já existente no sistema, que realiza a montagem da chave segundo o layout oficial da SEFAZ.

---

## 📦 Armazenamento

A chave NFe gerada é salva no campo:

```sql
nota_cab.notcab_cnf
```

Esse campo deve ser `varchar(44)` ou maior para armazenar a chave completa.

---

## 📎 Última atualização

**Data:** 21/04/2025  
**Autor:** Cezar  
**Sistema:** PostgreSQL 14

---

**Contribuições são bem-vindas!** Abra uma issue ou PR nesta wiki 😄
