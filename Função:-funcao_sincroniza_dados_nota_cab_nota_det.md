# 📄 Função: funcao_sincroniza_dados_nota_cab_nota_det

![status-crítica](https://img.shields.io/badge/status-cr%C3%ADtica-red)

**Objetivo:**  
Sincronizar as colunas `notcab_dhemi`, `notcab_id_pessoa` e `notcab_dt_cancelamento` de `nota_cab` para `nota_det`, sinalizando a sessão via flag `app.sincronizando_nota` para ignorar bloqueios.

Ver também:
https://github.com/cezarccp/funcoes_erp_postgres/wiki/DOC:-Fun%C3%A7%C3%A3o-de-sincroniza%C3%A7%C3%A3o-nota_cab-x-nota_det-com-sincroniza%C3%A7%C3%A3o-data-de-emiss%C3%A3o-e-cancelamento

---

## 1. Descrição Completa

Quando um registro de `nota_cab` é atualizado, a função propaga alterações em emissão, pessoa ou cancelamento para os itens em `nota_det`, mantendo consistência sem disparar bloqueios.

---

## 2. Detalhamento do Funcionamento

1. **AFTER UPDATE** em `nota_cab`.  
2. `PERFORM set_config('app.sincronizando_nota', 'sim', true)`.  
3. Verifica mudanças em `notcab_dt_cancelamento`, `notcab_dhemi` e `notcab_id_pessoa`.  
4. Para cada mudança, executa `UPDATE nota_det` correspondente.  
5. `RETURN NEW`.

---

## 3. Código SQL Completo

```sql
CREATE OR REPLACE FUNCTION public.funcao_sincroniza_dados_nota_cab_nota_det()
  RETURNS trigger AS $BODY$
BEGIN
  PERFORM set_config('app.sincronizando_nota', 'sim', true);

  IF NEW.notcab_dt_cancelamento IS DISTINCT FROM OLD.notcab_dt_cancelamento THEN
    UPDATE nota_det
      SET notdet_dt_cancelamento = NEW.notcab_dt_cancelamento
    WHERE notdet_id_nota_cab = NEW.id;
  END IF;

  IF NEW.notcab_dhemi IS DISTINCT FROM OLD.notcab_dhemi THEN
    UPDATE nota_det
      SET notdet_dt_emissao = NEW.notcab_dhemi
    WHERE notdet_id_nota_cab = NEW.id;
  END IF;

  IF NEW.notcab_id_pessoa IS DISTINCT FROM OLD.notcab_id_pessoa THEN
    UPDATE nota_det
      SET notdet_id_pessoa = NEW.notcab_id_pessoa
    WHERE notdet_id_nota_cab = NEW.id;
  END IF;

  RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql VOLATILE COST 100;

ALTER FUNCTION public.funcao_sincroniza_dados_nota_cab_nota_det() OWNER TO postgres;

COMMENT ON FUNCTION public.funcao_sincroniza_dados_nota_cab_nota_det() IS
 'Sincronizar as colunas abaixo em nota_det:
 - notcab_dhemi 
 - notcab_id_pessoa 
 - notcab_dt_cancelamento'
