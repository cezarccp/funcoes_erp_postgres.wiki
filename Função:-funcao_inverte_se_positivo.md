# 📄 Função: funcao_inverte_se_positivo

**Objetivo:**  
Inverte o valor de entrada se for positivo ou, quando `modo_reversao` for TRUE, inverte qualquer valor, preservando NULLs.

---

## 🎯 Regras de Negócio

- **NULL:** Retorna NULL.  
- **modo_reversao = TRUE:** Inverte sempre (`-valor`).  
- **modo_reversao = FALSE:** Inverte apenas valores positivos; negativos e zero permanecem iguais.  

---

## 🧠 Detalhamento do Funcionamento

1. Se `valor` for NULL, retorna NULL.  
2. Se `modo_reversao` for TRUE, retorna `valor * -1`.  
3. Se `valor > 0` e `modo_reversao` for FALSE, retorna `-valor`.  
4. Caso contrário, retorna `valor` inalterado.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_inverte_se_positivo(valor numeric, modo_reversao boolean DEFAULT FALSE)
  RETURNS numeric AS $BODY$
-- ========================================
-- Função: funcao_inverte_se_positivo
-- Objetivo: Inverter o valor se for positivo, ou opcionalmente inverter qualquer valor, com suporte a NULL
-- Autor: Cezar (lenda do SQL)
-- Versão: 2.0
-- modo_reversao BOOLEAN DEFAULT FALSE -- Inverter sempre se TRUE
-- ========================================   
BEGIN
    -- Se valor for NULL, retorna NULL
    IF valor IS NULL THEN
        RETURN NULL;
    END IF;

    -- Inverte conforme modo_reversao
    RETURN CASE 
        WHEN modo_reversao THEN valor * -1
        WHEN valor > 0 THEN valor * -1
        ELSE valor
    END;
END;
$BODY$
  LANGUAGE plpgsql IMMUTABLE
  COST 100;
```

---

## 🧪 Roteiro de Testes

| Cenário                   | Chamadas                                      | Resultado Esperado |
|---------------------------|-----------------------------------------------|--------------------|
| Valor NULL                | `funcao_inverte_se_positivo(NULL)`            | NULL               |
| Valor Positivo            | `funcao_inverte_se_positivo(10)`              | -10                |
| Valor Negativo            | `funcao_inverte_se_positivo(-5)`              | -5                 |
| Reversão Sempre (TRUE)    | `funcao_inverte_se_positivo(10, TRUE)`        | -10                |
| Reversão Sempre (TRUE)    | `funcao_inverte_se_positivo(-5, TRUE)`        | 5                  |

---

## 🚀 Testes Unitários Automáticos

```sql
DO $$
BEGIN
    RAISE NOTICE 'NULL -> %', public.funcao_inverte_se_positivo(NULL);
    RAISE NOTICE '10 -> %', public.funcao_inverte_se_positivo(10);
    RAISE NOTICE '-5 -> %', public.funcao_inverte_se_positivo(-5);
    RAISE NOTICE '10 (reversão) -> %', public.funcao_inverte_se_positivo(10, TRUE);
    RAISE NOTICE '-5 (reversão) -> %', public.funcao_inverte_se_positivo(-5, TRUE);
END;
$$ LANGUAGE plpgsql;
```

---

## 🔁 Rollback Automático

```sql
DROP FUNCTION IF EXISTS public.funcao_inverte_se_positivo(numeric, boolean);
```

---

## 🗂 Metadados

- **Função:** funcao_inverte_se_positivo  
- **Versão:** 2.0  
- **Status:** ![status-experimental](https://img.shields.io/badge/status-experimental-yellow)  
- **Última revisão:** 15/05/2025 01:14  

---

Esta documentação será adicionada ao `index_com_busca.html` no grupo **Funções**, em ordem alfabética.
