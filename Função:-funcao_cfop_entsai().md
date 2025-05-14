# 📄 Função: funcao_cfop_entsai

**Objetivo:**  
Atribuir os campos `cfop_tpnf` (tipo de operação: entrada/saída) e `cfop_iddest` (destino: mesma UF, outra UF ou exterior) com base no primeiro dígito de `cfop_codigo`, garantindo classificação fiscal correta.

---

## 🎯 Regras de Negócio

- ❌ Ignorar quando `cfop_codigo` for nulo.  
- `cfop_tpnf`: '0' = entrada (dígitos 1,2,3), '1' = saída (dígitos 5,6,7).  
- `cfop_iddest`: '1' = mesma UF (dígitos 1,5), '2' = outra UF (dígitos 2,6), '3' = exterior (dígitos 3,7).

---

## 🧠 Detalhamento do Funcionamento

1. Trigger BEFORE INSERT OR UPDATE dispara a função.  
2. Verifica se `cfop_codigo` é nulo; retorna NEW sem alterações.  
3. Define `cfop_tpnf` conforme primeiro dígito:
   - (1,2,3) → '0'
   - (5,6,7) → '1'  
4. Define `cfop_iddest` conforme primeiro dígito:
   - (1,5) → '1'
   - (2,6) → '2'
   - (3,7) → '3'  
5. Retorna NEW com campos ajustados.

---

## ⚙️ Código SQL da Função

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_cfop_entsai()
  RETURNS trigger AS $BODY$
BEGIN
  -- 29/04/2025 - Cezar
  -- Atribui cfop_tpnf e cfop_iddest com base no primeiro dígito do CFOP, conforme regras fiscais:
  -- cfop_tpnf: '0' = entrada, '1' = saída
  -- cfop_iddest: '1' = mesma UF, '2' = outra UF, '3' = exterior

  IF NEW.cfop_codigo IS NULL THEN
    RETURN NEW; -- Ignora se não houver CFOP
  END IF;

  -- Define tipo da operação (entrada ou saída)
  IF substring(NEW.cfop_codigo, 1, 1) IN ('1', '2', '3') THEN
    NEW.cfop_tpnf := '0';
  ELSIF substring(NEW.cfop_codigo, 1, 1) IN ('5', '6', '7') THEN
    NEW.cfop_tpnf := '1';
  END IF;

  -- Define destino da operação
  IF substring(NEW.cfop_codigo, 1, 1) IN ('1', '5') THEN
    NEW.cfop_iddest := '1';
  ELSIF substring(NEW.cfop_codigo, 1, 1) IN ('2', '6') THEN
    NEW.cfop_iddest := '2';
  ELSIF substring(NEW.cfop_codigo, 1, 1) IN ('3', '7') THEN
    NEW.cfop_iddest := '3';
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
CREATE TRIGGER trg_cfop_entsai
BEFORE INSERT OR UPDATE ON public.cfop
FOR EACH ROW
EXECUTE FUNCTION public.funcao_cfop_entsai();
```

---

## 🧪 Roteiro de Testes

| Condição                  | Ação Esperada                                    |
|---------------------------|---------------------------------------------------|
| `cfop_codigo = NULL`      | Retorna NEW sem alterações                        |
| Primeiro dígito em (1,2,3)| `cfop_tpnf` = '0'                                 |
| Primeiro dígito em (5,6,7)| `cfop_tpnf` = '1'                                 |
| Dígito em (1,5)           | `cfop_iddest` = '1'                               |
| Dígito em (2,6)           | `cfop_iddest` = '2'                               |
| Dígito em (3,7)           | `cfop_iddest` = '3'                               |

---

## 🔁 Rollback Automático para Trigger

```sql
DROP TRIGGER IF EXISTS trg_cfop_entsai ON public.cfop;
```

---

## 🗂 Metadados

- **Função:** funcao_cfop_entsai  
- **Versão:** 1.0  
- **Status:** ![status-crítica-red](https://img.shields.io/badge/status-crítica-red)  
- **Última revisão:** 14/05/2025  

---

## 🔎 Index

Esta função será adicionada ao `index_com_busca.html` sob o grupo **Funções**, em ordem alfabética.
