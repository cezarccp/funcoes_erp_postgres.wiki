
# 📄 Função: funcao_valida_plano_contas_completa

**Objetivo:** Proteger o cadastro de contas no plano de contas, bloqueando exclusão e alteração de contas fixas, além de evitar duplicidades de nome, código estruturado e combinação de níveis N1–N2–N3.

---

## 🎯 Regras de Negócio

- ❌ Bloquear `DELETE` em contas com `plc_conta_fixa = TRUE`
- ❌ Bloquear `UPDATE` em contas com `plc_conta_fixa = TRUE`
- ❌ Impedir `INSERT`/`UPDATE` de `nome` duplicado
- ❌ Impedir `INSERT`/`UPDATE` de `plc_codcta_ed` duplicado
- ❌ Impedir `INSERT`/`UPDATE` de combinação N1–N2–N3 duplicada

---

## 🧠 Detalhamento do Funcionamento

1. Emite `NOTICE` com `TG_OP` e valor de `plc_conta_fixa`.  
2. Se for `DELETE` em conta fixa, lança `EXCEPTION`.  
3. Se for `UPDATE` em conta fixa, lança `EXCEPTION`.  
4. Em `INSERT`/`UPDATE`, verifica duplicidade de `nome` e lança `EXCEPTION`.  
5. Em `INSERT`/`UPDATE`, verifica duplicidade de `plc_codcta_ed` e lança `EXCEPTION`.  
6. Em `INSERT`/`UPDATE`, se níveis N1–N2–N3 preenchidos, verifica combinação duplicada e lança `EXCEPTION`.  
7. Retorna `NEW` para concluir a operação.

---

## ⚙️ Código SQL Completo

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_valida_plano_contas_completa()
  RETURNS trigger AS $BODY$
DECLARE
    v_id_existente INTEGER;
BEGIN
  -- 29/04/2025 - Cezar
  RAISE NOTICE 'TG_OP -> %, Conta Fixa -> %', TG_OP, COALESCE(OLD.plc_conta_fixa, FALSE);

  -- BLOQUEIO DE DELETE se for conta fixa
  IF TG_OP = 'DELETE' AND COALESCE(OLD.plc_conta_fixa, FALSE) THEN
    RAISE EXCEPTION 
      'Não é permitido excluir contas fixas (ID: %)', OLD.id
      USING HINT = 'Contas fixas são utilizadas em relatórios e não podem ser excluídas.';
  END IF;

  -- BLOQUEIO DE UPDATE se for conta fixa
  IF TG_OP = 'UPDATE' AND COALESCE(OLD.plc_conta_fixa, FALSE) THEN
    RAISE EXCEPTION 
      'Não é permitido alterar contas fixas (ID: %)', OLD.id
      USING HINT = 'Contas fixas são utilizadas em relatórios e não podem ser alteradas.';
  END IF;

  -- Validação por nome duplicado
  IF TG_OP IN ('INSERT','UPDATE') AND NEW.nome IS NOT NULL THEN
    SELECT id INTO v_id_existente
      FROM public.plano_contas
     WHERE nome = NEW.nome
       AND id IS DISTINCT FROM NEW.id
     LIMIT 1;
    IF FOUND THEN
      RAISE EXCEPTION 
        'Já existe um plano de contas com o nome "%", ID: %', NEW.nome, v_id_existente
        USING HINT = 'Use outro nome ou edite o registro existente.';
    END IF;
  END IF;

  -- Validação por código estruturado duplicado
  IF TG_OP IN ('INSERT','UPDATE') AND NEW.plc_codcta_ed IS NOT NULL THEN
    SELECT id INTO v_id_existente
      FROM public.plano_contas
     WHERE plc_codcta_ed = NEW.plc_codcta_ed
       AND id IS DISTINCT FROM NEW.id
     LIMIT 1;
    IF FOUND THEN
      RAISE EXCEPTION 
        'Já existe um plano de contas com o código estruturado "%", ID: %',
        NEW.plc_codcta_ed, v_id_existente
        USING HINT = 'Revise o código estruturado.';
    END IF;
  END IF;

  -- Validação por combinação de níveis N1-N2-N3
  IF TG_OP IN ('INSERT','UPDATE')
     AND NEW.plc_codcta_n1 IS NOT NULL
     AND NEW.plc_codcta_n2 IS NOT NULL
     AND NEW.plc_codcta_n3 IS NOT NULL THEN
    SELECT id INTO v_id_existente
      FROM public.plano_contas
     WHERE plc_codcta_n1 = NEW.plc_codcta_n1
       AND plc_codcta_n2 = NEW.plc_codcta_n2
       AND plc_codcta_n3 = NEW.plc_codcta_n3
       AND id IS DISTINCT FROM NEW.id
     LIMIT 1;
    IF FOUND THEN
      RAISE EXCEPTION 
        'Já existe um plano com os códigos N1-N2-N3 (%-%-%), ID: %',
        NEW.plc_codcta_n1, NEW.plc_codcta_n2, NEW.plc_codcta_n3, v_id_existente
        USING HINT = 'Verifique a combinação dos níveis de conta.';
    END IF;
  END IF;

  RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧩 Trigger Vinculada

```sql
CREATE TRIGGER valida_plano_contas_completa
BEFORE INSERT OR UPDATE OR DELETE ON public.plano_contas
FOR EACH ROW
EXECUTE FUNCTION public.funcao_valida_plano_contas_completa();
```

---

## 🧪 Roteiro de Testes

| Condição Testada                          | Ação Esperada        |
|-------------------------------------------|----------------------|
| DELETE em conta fixa                      | EXCEPTION            |
| UPDATE em conta fixa                      | EXCEPTION            |
| INSERT/UPDATE com nome duplicado          | EXCEPTION            |
| INSERT/UPDATE com plc_codcta_ed duplicado | EXCEPTION            |
| INSERT/UPDATE com N1–N2–N3 duplicada      | EXCEPTION            |
| INSERT válido                             | Operação bem-sucedida|

---

## 📅 Metadados

- **Função:** funcao_valida_plano_contas_completa  
- **Versão:** 1.0  
- **Última revisão:** 14/05/2025 16:00
