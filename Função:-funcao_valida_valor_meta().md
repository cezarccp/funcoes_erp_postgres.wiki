# 📄 Função: funcao_valida_valor_meta

**Objetivo:** Garantir que o valor da meta (`colabmet_valmeta`) em `colaborador_meta` não seja nulo nem negativo. Essencial para manter a integridade dos dados de metas de desempenho.

---

## 🎯 Regras de Negócio

- ❌ Valor da meta não pode ser nulo.
- ❌ Valor da meta não pode ser negativo.

---

## 🧠 Detalhamento do Funcionamento

1. Acionada via trigger `BEFORE INSERT OR UPDATE` em `colaborador_meta`.  
2. Verifica `NEW.colabmet_valmeta`:
   - Se for NULL ou < 0 → `RAISE EXCEPTION 'O valor da meta não pode ser nulo ou negativo.'`.  
   - Caso contrário → `RETURN NEW` para prosseguir.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_valida_valor_meta()
RETURNS trigger AS $$
BEGIN
    IF NEW.colabmet_valmeta IS NULL OR NEW.colabmet_valmeta < 0 THEN
        RAISE EXCEPTION 'O valor da meta não pode ser nulo ou negativo.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql
VOLATILE
COST 100;
```

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_valida_valor_meta
BEFORE INSERT OR UPDATE ON colaborador_meta
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_valor_meta();
```

---

## 🧪 Roteiro de Testes

| Condição                   | Ação Esperada       | Exemplo SQL                                                     |
|----------------------------|---------------------|-----------------------------------------------------------------|
| `colabmet_valmeta IS NULL` | RAISE EXCEPTION     | `INSERT INTO colaborador_meta (..., colabmet_valmeta) VALUES (..., NULL);` |
| `colabmet_valmeta < 0`     | RAISE EXCEPTION     | `INSERT INTO colaborador_meta (..., colabmet_valmeta) VALUES (..., -50);`   |
| `colabmet_valmeta >= 0`    | Inserção válida     | `INSERT INTO colaborador_meta (..., colabmet_valmeta) VALUES (..., 100);`   |
| Atualizar para < 0         | RAISE EXCEPTION     | `UPDATE colaborador_meta SET colabmet_valmeta = -1 WHERE id = 1;`           |

---

## 🧪 Testes Unitários com RAISE NOTICE

```plpgsql
DO $$
BEGIN
  BEGIN
    INSERT INTO colaborador_meta (..., colabmet_valmeta) VALUES (..., NULL);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste NULL: %', SQLERRM;
  END;

  BEGIN
    INSERT INTO colaborador_meta (..., colabmet_valmeta) VALUES (..., -10);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste Negativo: %', SQLERRM;
  END;

  -- Teste de sucesso
  INSERT INTO colaborador_meta (..., colabmet_valmeta) VALUES (..., 50);
  RAISE NOTICE 'Teste Positivo: OK';
END; $$;
```

---

## 🔁 Código de Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS trg_valida_valor_meta ON colaborador_meta;
```

---

## 🗂 Metadados

- **Função:** funcao_valida_valor_meta  
- **Versão:** 1.0  
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)  
- **Última revisão:** 03/05/2025 11:00  
