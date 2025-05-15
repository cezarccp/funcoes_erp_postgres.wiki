# 📄 Função: funcao_pessoa_consumidor_final

**Objetivo:**  
Define se uma pessoa é consumidor final (`pes_consumidor_final`) e o tipo físico/jurídico (`pes_fisjur`) com base no comprimento de `pes_cnpj_cpf`.

---

## 🎯 Regras de Negócio

- Comprimento igual a 14 → `pes_fisjur = 'F'` e `pes_consumidor_final = TRUE`.  
- Caso contrário → `pes_fisjur = 'J'`.  
- Se `pes_fisjur = 'F'` → garante `pes_consumidor_final = TRUE`.  

---

## 🧠 Detalhamento do Funcionamento

1. Trigger BEFORE INSERT OR UPDATE dispara a função.  
2. Se `LENGTH(NEW.pes_cnpj_cpf) = 14`:
   - Define `NEW.pes_consumidor_final := TRUE`.  
   - Define `NEW.pes_fisjur := 'F'`.  
3. Senão:
   - Define `NEW.pes_fisjur := 'J'`.  
4. Se `NEW.pes_fisjur = 'F'`, assegura `NEW.pes_consumidor_final := TRUE`.  
5. Retorna `NEW` com os campos ajustados.  

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_pessoa_consumidor_final()
  RETURNS trigger AS $BODY$
BEGIN
    IF LENGTH(NEW.pes_cnpj_cpf) = 14 THEN
        NEW.pes_consumidor_final := TRUE;
        NEW.pes_fisjur := 'F';
    ELSE
        NEW.pes_fisjur := 'J';
    END IF;

    IF NEW.pes_fisjur = 'F' THEN
        NEW.pes_consumidor_final := TRUE;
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
CREATE TRIGGER trg_pessoa_consumidor_final
BEFORE INSERT OR UPDATE ON public.pessoa
FOR EACH ROW
EXECUTE FUNCTION public.funcao_pessoa_consumidor_final();
```

- **Nome:** trg_pessoa_consumidor_final  
- **Tabela:** public.pessoa  
- **Momento:** BEFORE  
- **Evento:** INSERT, UPDATE  

---

## 🧪 Roteiro de Testes

| Condição                         | Resultado Esperado                                       |
|----------------------------------|----------------------------------------------------------|
| `pes_cnpj_cpf` length = 14       | `pes_fisjur='F'`, `pes_consumidor_final=TRUE`           |
| `pes_cnpj_cpf` length ≠ 14       | `pes_fisjur='J'`, `pes_consumidor_final` inalterado     |
| FisJur 'F' reaplicado            | Garante `pes_consumidor_final=TRUE`                     |

---

## 🔁 Código de Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS trg_pessoa_consumidor_final ON public.pessoa;
```

---

## 🗂 Metadados

- **Função:** funcao_pessoa_consumidor_final  
- **Versão:** 1.0  
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)  
- **Última revisão:** 15/05/2025 01:33  

---

## 🔎 Index

Esta função será adicionada no `index_com_busca.html` sob o grupo: `Validações de Dados`, em ordem alfabética.
