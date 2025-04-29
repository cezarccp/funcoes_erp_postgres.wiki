
# Documentação Técnica - funcao_remover_acentos_maiusculo

## Normalização de Texto

---

## 📄 Descrição

Função SQL que remove acentuação, normaliza espaços e transforma todo o texto em maiúsculo, ideal para padronização de entradas textuais.

---

## 🛠️ Código da Função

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

## 🔍 Exemplos de Uso

```sql
-- Entrada: 'João    da Silva'
SELECT public.funcao_remover_acentos_maiusculo('João    da Silva');
-- Resultado: 'JOAO DA SILVA'

-- Entrada: 'Êxâmplô     Téxtô'
SELECT public.funcao_remover_acentos_maiusculo('Êxâmplô     Téxtô');
-- Resultado: 'EXAMPLO TEXTO'
```

---

## Rodapé

> Desenvolvido por Cezar • PostgreSQL 14 • 2025  
> Última Revisão: 28/04/2025  
> Versão do Template: 1.0  
> Template gerado por ChatGPT Postgres PL/pgSQL
