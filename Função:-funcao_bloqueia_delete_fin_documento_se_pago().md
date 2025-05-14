# 📄 Função: funcao_bloqueia_delete_fin_documento_se_pago

**Objetivo:**  
Bloquear a exclusão de registros na tabela `fin_documento` quando o documento já estiver pago ou vinculado a local de cobrança cujo tipo não seja "CARTEIRA".

---

## 🎯 Regras de Negócio

- ❌ Não permitir DELETE se `findoc_dt_pagamento` estiver preenchido.  
- ❌ Não permitir DELETE se o `loccob_tipo_local` associado não for "CARTEIRA".  
- ✅ Caso contrário, permitir exclusão normalmente.

---

## 🧠 Detalhamento do Funcionamento

1. Acionada via trigger **BEFORE DELETE** em `fin_documento`.  
2. Verifica `OLD.findoc_dt_pagamento`; se não for nulo, dispara exceção com mensagem e hint.  
3. Carrega em `v_tipo_local` o `loccob_tipo_local` de `loc_cobranca`.  
4. Se `v_tipo_local` ≠ 'CARTEIRA', dispara exceção informando o tipo.  
5. Se nenhuma regra for violada, retorna `OLD` permitindo o DELETE.

---

## ⚙️ Código

```plpgsql
CREATE OR REPLACE FUNCTION public.funcao_bloqueia_delete_fin_documento_se_pago()
  RETURNS trigger AS $$
DECLARE
  v_tipo_local text;
BEGIN
  IF OLD.findoc_dt_pagamento IS NOT NULL THEN
    RAISE EXCEPTION 'Documento ID % já foi pago em %, não pode ser deletado!',
      OLD.id, OLD.findoc_dt_pagamento
      USING HINT = 'Estorne ou remova o pagamento antes de excluir o documento.';
  END IF;

  SELECT lc.loccob_tipo_local
    INTO v_tipo_local
    FROM public.loc_cobranca lc
   WHERE lc.id = OLD.findoc_id_local_cobranca;

  IF UPPER(v_tipo_local) IS DISTINCT FROM 'CARTEIRA' THEN
    RAISE EXCEPTION 'Documento ID % está vinculado a local de cobrança tipo "%", não pode ser deletado!',
      OLD.id, v_tipo_local
      USING HINT = 'Somente documentos com local de cobrança do tipo "CARTEIRA" podem ser excluídos.';
  END IF;

  RETURN OLD;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

---

## 🧩 Trigger Associada

```sql
CREATE TRIGGER trg_bloqueia_delete_fin_documento_se_pago
BEFORE DELETE ON public.fin_documento
FOR EACH ROW
EXECUTE FUNCTION public.funcao_bloqueia_delete_fin_documento_se_pago();
```

---

## 🧪 Roteiro de Testes

| Condição                                    | Ação Esperada                                                           | Exemplo SQL                                                    |
|---------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------|
| Documento já pago                           | RAISE EXCEPTION com mensagem “Documento ID ... já foi pago em ...”      | `DELETE FROM public.fin_documento WHERE id = <id_pago>;`       |
| Local de cobrança não “CARTEIRA”            | RAISE EXCEPTION informando o tipo de local                              | `DELETE FROM public.fin_documento WHERE id = <id_local>;`      |
| Sem pagamento e local “CARTEIRA”            | DELETE bem-sucedido                                                     | `DELETE FROM public.fin_documento WHERE id = <id_valido>;`     |

---

## 🔁 Código de Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS trg_bloqueia_delete_fin_documento_se_pago ON public.fin_documento;
```

---

## 🗂 Metadados

- **Função:** funcao_bloqueia_delete_fin_documento_se_pago  
- **Versão:** 1.0  
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)  
- **Última revisão:** 14/05/2025 17:25  

---

## 🔎 Index

Esta função será adicionada no `index_com_busca.html` sob o grupo **Funções**, em ordem alfabética.
