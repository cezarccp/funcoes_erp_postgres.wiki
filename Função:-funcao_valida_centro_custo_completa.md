# 📄 Função: funcao_valida_centro_custo_completa

**Objetivo:**  
Valida operações em centros de custo, bloqueando exclusão/alteração de registros marcados como `custo_fixo` e evitando duplicidade de nomes.

---

## 🎯 Regras de Negócio

- **DELETE**: Bloqueia se `OLD.custo_fixo = TRUE`.  
- **UPDATE**: Bloqueia se `OLD.custo_fixo = TRUE`.  
- **INSERT/UPDATE**: Verifica duplicidade de `nome` em outro ID.  

---

## 🧠 Detalhamento do Funcionamento

1. Em `DELETE`, se `custo_fixo=true`, lança exceção e retorna `OLD`.  
2. Em `UPDATE`, se `OLD.custo_fixo=true`, lança exceção.  
3. Em `INSERT` ou `UPDATE`, busca `NEW.nome` em outros registros e, se encontrado, lança exceção.  
4. Caso contrário, retorna `NEW`.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_valida_centro_custo_completa()
  RETURNS trigger AS $BODY$
DECLARE
    v_id_existente INTEGER;
BEGIN
    -- 🧨 BLOQUEIO DE DELETE se custo_fixo = true
    IF TG_OP = 'DELETE' THEN
        IF OLD.custo_fixo THEN
            RAISE EXCEPTION 
                'Não é permitido excluir centros de custo fixos (ID: %)', OLD.id
                USING HINT = 'Existem centros de custo no sistema que são fixos para uso de relatórios estatísticos, gerenciais e financeiras e que não podem ser excluídas!';
        END IF;
        RETURN OLD;
    END IF;

    -- 🔐 BLOQUEIO DE UPDATE se custo_fixo = true
    IF TG_OP = 'UPDATE' THEN
        IF OLD.custo_fixo THEN
            RAISE EXCEPTION 
                'Não é permitido alterar centros de custo fixos (ID: %)', OLD.id
                USING HINT = 'Existem centros de custo no sistema que são fixos para uso de relatórios estatísticos, gerenciais e financeiras e que não podem ser excluídas!';
        END IF;
    END IF;

    -- 💡 Validação de nome duplicado (INSERT ou UPDATE)
    IF (TG_OP = 'INSERT' OR TG_OP = 'UPDATE') AND NEW.nome IS NOT NULL THEN
        SELECT id
        INTO v_id_existente
        FROM public.fin_centro_custo
        WHERE nome = NEW.nome
          AND id IS DISTINCT FROM NEW.id
        LIMIT 1;

        IF FOUND THEN
            RAISE EXCEPTION 
                'Já existe um centro de custo com o nome: "%" e ID: %', NEW.nome, v_id_existente
                USING HINT = 'Escolha outro nome ou edite o centro de custo já existente.';
        END IF;
    END IF;

    RETURN NEW;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;
```  

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_valida_centro_custo_completa
BEFORE INSERT OR UPDATE OR DELETE ON public.fin_centro_custo
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_centro_custo_completa();
```

---

## 🧪 Roteiro de Testes

| Cenário                                   | Resultado Esperado                                  |
|-------------------------------------------|-----------------------------------------------------|
| DELETE em `custo_fixo = TRUE`             | Exceção indicando bloqueio.                         |
| UPDATE em `custo_fixo = TRUE`             | Exceção indicando bloqueio.                         |
| INSERT com `nome` já existente            | Exceção de duplicidade.                             |
| UPDATE com `nome` único                   | Operação permitida.                                 |

---

## 🚀 Testes Unitários Automáticos

```sql
DO $$
BEGIN
    -- DELETE fixo
    BEGIN
      DELETE FROM public.fin_centro_custo WHERE custo_fixo;
    EXCEPTION WHEN OTHERS THEN
      RAISE NOTICE 'DELETE fixo: %', SQLERRM;
    END;
    -- UPDATE fixo
    BEGIN
      UPDATE public.fin_centro_custo SET nome='Teste' WHERE custo_fixo;
    EXCEPTION WHEN OTHERS THEN
      RAISE NOTICE 'UPDATE fixo: %', SQLERRM;
    END;
    -- INSERT duplicado
    BEGIN
      INSERT INTO public.fin_centro_custo(nome) VALUES((SELECT nome FROM public.fin_centro_custo LIMIT 1));
    EXCEPTION WHEN OTHERS THEN
      RAISE NOTICE 'INSERT duplicado: %', SQLERRM;
    END;
END;
$$ LANGUAGE plpgsql;
```

---

## 🔁 Rollback Automático

```sql
DROP TRIGGER IF EXISTS trg_valida_centro_custo_completa ON public.fin_centro_custo;
DROP FUNCTION IF EXISTS public.funcao_valida_centro_custo_completa();
```

---

## 🗂 Metadados

- **Função:** funcao_valida_centro_custo_completa  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 15/05/2025 01:18  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
