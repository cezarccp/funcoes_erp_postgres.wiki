
# Documentação Técnica - funcao_inverte_se_positivo

## Função e Exemplos de Teste

---

## 📄 Descrição

Inverte valores positivos ou qualquer valor conforme modo_reversao.

---

## 🛠️ Código da Função

```sql
CREATE OR REPLACE FUNCTION public.funcao_inverte_se_positivo(
    valor NUMERIC,
    modo_reversao BOOLEAN DEFAULT FALSE
)
RETURNS NUMERIC
LANGUAGE plpgsql
IMMUTABLE
COST 100
AS $$
BEGIN
    IF COALESCE(valor) IS NULL THEN
        RETURN NULL;
    END IF;

    RETURN CASE 
        WHEN modo_reversao THEN COALESCE(valor * -1)
        WHEN COALESCE(valor) > 0 THEN COALESCE(valor) * -1
        ELSE COALESCE(valor)
    END;
END;
$$;
```

---

## 🧪 Exemplos de Teste

```sql
-- Inverter positivo
SELECT public.funcao_inverte_se_positivo(100);

-- Inverter negativo (sem efeito)
SELECT public.funcao_inverte_se_positivo(-50);
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 27/04/2025 15:38  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
