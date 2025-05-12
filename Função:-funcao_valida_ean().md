# 📚 Documentação de Função: funcao_valida_ean

---

## 1. Descrição Completa

Valida códigos de barras EAN-8, EAN-13 e DUN-14, removendo espaços, assegurando somente dígitos e conferindo o dígito verificador pelo algoritmo módulo 10 (pesos 3 e 1 alternados).

---

## 2. Detalhamento do Funcionamento

1. Remove espaços (`REGEXP_REPLACE`).
2. Verifica tamanho (8, 13 ou 14) e formato numérico (`~ '^\d+$'`).
3. Extrai último dígito (verificador).
4. Para cada posição, aplica peso 3 se (tam – i) for ímpar; caso contrário, peso 1.
5. Soma produtos dígito×peso.
6. Calcula dígito = (10 – (soma % 10)) % 10.
7. Retorna true se igual ao verificador.

---

## 3. Código SQL Completo

\`\`\`sql
CREATE OR REPLACE FUNCTION public.funcao_valida_ean(codigo text)
  RETURNS boolean AS $$
DECLARE
    tam INT;
    soma INT := 0;
    digito_verificador INT;
    digito_calculado INT;
    i INT;
    digito INT;
    peso INT;
BEGIN
    codigo := REGEXP_REPLACE(codigo, '\s+', '', 'g');
    tam := LENGTH(codigo);
    IF tam NOT IN (8, 13, 14) OR codigo !~ '^\d+$' THEN
        RETURN FALSE;
    END IF;
    digito_verificador := CAST(SUBSTRING(codigo FROM tam FOR 1) AS INT);
    FOR i IN 1..(tam - 1) LOOP
        digito := CAST(SUBSTRING(codigo FROM i FOR 1) AS INT);
        IF ((tam - i) % 2 = 1) THEN
            peso := 3;
        ELSE
            peso := 1;
        END IF;
        soma := soma + digito * peso;
    END LOOP;
    digito_calculado := (10 - (soma % 10)) % 10;
    RETURN digito_calculado = digito_verificador;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
\`\`\`

---

## 4. Triggers Vinculadas

> **Nenhuma** – usar em SELECT, CHECK CONSTRAINT etc.

---

## 5. Roteiro de Testes

- **EAN-13 válido:**  
  \`\`\`sql
  SELECT public.funcao_valida_ean('7896000617910');
  \`\`\`
- **EAN-13 inválido:**  
  \`\`\`sql
  SELECT public.funcao_valida_ean('7896000617911');
  \`\`\`
- **EAN-8 com espaços:**  
  \`\`\`sql
  SELECT public.funcao_valida_ean(' 73513535 ');
  \`\`\`
- **Formato inválido:**  
  \`\`\`sql
  SELECT public.funcao_valida_ean('ABC123');
  \`\`\`

---

## 6. Testes Unitários Automáticos

\`\`\`plpgsql
DO $$
BEGIN
  RAISE NOTICE 'EAN-13 correto: %', public.funcao_valida_ean('7896000617910');
  RAISE NOTICE 'EAN-13 incorreto: %', public.funcao_valida_ean('7896000617911');
END;
$$;
\`\`\`

---

## 7. Rollback Automático para Triggers

> **Não aplicável** (função sem trigger).

---

## 9. Metadados

- **Função:** funcao_valida_ean  
- **Versão:** 1.0  
- **Última revisão:** 12/05/2025 08:45  
- **Status:** crítica

