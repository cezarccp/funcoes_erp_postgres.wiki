# 📄 Função: funcao_bloqueia_inativacao_nota_cab_com_emissao

**Objetivo:** Impedir que registros na tabela `nota_cab` sejam marcados como inativos se já possuírem data de emissão (`notcab_dhemi`), garantindo a integridade do histórico fiscal.

---

## 🎯 Regras de Negócio

- ❌ Não permitir alteração de `inativo` de `false` para `true` se `notcab_dhemi` estiver preenchido.

---

## 🧠 Detalhamento do Funcionamento

1. Trigger `BEFORE UPDATE` na tabela `nota_cab`.<br>
2. Verifica se `NEW.inativo` é `true` e `OLD.inativo` era `false`.<br>
3. Se `OLD.notcab_dhemi` não for nulo, lança exceção abortando a operação.<br>
4. Caso contrário, permite a atualização.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_inativacao_nota_cab_com_emissao()
RETURNS trigger AS
$$
BEGIN
  RAISE NOTICE 'funcao_bloqueia_inativacao_nota_cab_com_emissao()';
  IF NEW.inativo = true AND OLD.inativo = FALSE THEN
    IF OLD.notcab_dhemi IS NOT NULL THEN
      RAISE EXCEPTION 'Não é permitido inativar notas fiscais com data de emissão preenchida. ID: %', OLD.id;
    END IF;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER bloqueia_inativacao_nota_cab_com_emissao
BEFORE UPDATE ON nota_cab
FOR EACH ROW
EXECUTE FUNCTION public.funcao_bloqueia_inativacao_nota_cab_com_emissao();
```

---

## 🧪 Roteiro de Testes

| Condição Testada                               | Ação Esperada                                                                                      | Exemplo SQL                                                                                                              |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Inativar nota sem data de emissão             | Sucesso (registro marcado como inativo)                                                           | `UPDATE nota_cab SET inativo = true WHERE id = 1 AND notcab_dhemi IS NULL;`                                              |
| Inativar nota com data de emissão preenchida  | Exceção: 'Não é permitido inativar notas fiscais com data de emissão preenchida. ID: ...'         | `UPDATE nota_cab SET inativo = true WHERE id = 2 AND notcab_dhemi IS NOT NULL;`                                         |
| Atualizar outro campo sem alterar `inativo`   | Sucesso (coluna atualizada sem interferência)                                                     | `UPDATE nota_cab SET outra_coluna = 'valor' WHERE id = 3;`                                                               |

---

## 🧪 Testes Unitários com RAISE NOTICE

```plpgsql
DO $$
BEGIN
  BEGIN
    UPDATE nota_cab SET inativo = true WHERE id = 1 AND notcab_dhemi IS NULL;
    RAISE NOTICE 'Teste 1: executado com sucesso';
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 1: %', SQLERRM;
  END;

  BEGIN
    UPDATE nota_cab SET inativo = true WHERE id = 2 AND notcab_dhemi IS NOT NULL;
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 2: %', SQLERRM;
  END;
END; $$;
```

---

## 🔁 Código de Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS bloqueia_inativacao_nota_cab_com_emissao ON nota_cab;
```

---

## 🗂 Metadados

- **Função:** funcao_bloqueia_inativacao_nota_cab_com_emissao
- **Versão:** 1.0
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)
- **Última revisão:** 08/05/2025 16:00

---

## 🔎 Index

Esta função será adicionada no `index_com_busca.html` sob o grupo: `Validações de Inativação`, em ordem alfabética.
