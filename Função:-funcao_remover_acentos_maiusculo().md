
# Documentação Técnica - Padronização de Texto (Acentos + Maiúsculo)

## 🔤 Visão Geral

Duas funções integradas que garantem consistência e legibilidade no banco:

- `funcao_remover_acentos_maiusculo(text)` → remove acentos e força caixa alta
- `funcao_trigger_remover_acentos_maiusculo()` → trigger que aplica isso no campo `nome`

---

## 📜 Código da Função Utilitária

```sql
CREATE OR REPLACE FUNCTION public.funcao_remover_acentos_maiusculo(texto text)
RETURNS text AS $$
  SELECT upper(
    regexp_replace(
      trim(
        translate(
          $1,
          'áàâãäåéèêëíìîïóòôõöúùûüçñÁÀÂÃÄÅÉÈÊËÍÌÎÏÓÒÔÕÖÚÙÛÜÇÑ',
          'aaaaaaeeeeiiiiooooouuuucnaaaaaaeeeeiiiiooooouuuucn'
        )
      ),
      '\s+', ' ', 'g'
    )
  );
$$ LANGUAGE sql IMMUTABLE COST 1;
```

---

## 📜 Código da Trigger

```sql
CREATE OR REPLACE FUNCTION public.funcao_trigger_remover_acentos_maiusculo()
RETURNS trigger AS $$
BEGIN
  IF NEW.nome IS NOT NULL THEN
    NEW.nome := funcao_remover_acentos_maiusculo(NEW.nome);
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧪 Exemplo de Uso

```sql
CREATE TRIGGER tg_padroniza_nome_cliente
BEFORE INSERT OR UPDATE ON public.cliente
FOR EACH ROW
EXECUTE FUNCTION public.funcao_trigger_remover_acentos_maiusculo();
```

---

## 👨‍💻 Desenvolvido por

Cezar • PostgreSQL 14  
Última revisão: 29/04/2025
