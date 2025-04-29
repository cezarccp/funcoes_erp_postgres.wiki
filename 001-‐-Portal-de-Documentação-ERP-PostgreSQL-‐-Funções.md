# Portal de Documentação ERP PostgreSQL

Bem-vindo à central de funções técnicas do projeto ERP - by Cezar

## Funções Documentadas

- [funcao_wwd – Auditoria de Criação e Alteração via Sessão da Aplicação](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_wwd())
- [funcao_montar_chave_nfe - Gerar Chave NF-e / NFC-e](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_gerar_chave_nfe())
- [funcao_audit_log – Auditoria de operações (INSERT, UPDATE, DELETE)](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_audit_log())
- [funcao_valor_por_extenso – Conversão de Números para Texto por Extenso](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_valor_extenso())
- [funcao_inverte_se_positivo – Inverte valores positivos ou qualquer valor conforme modo_reversao.](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_inverte_se_positivo)
- [funcao_gerar_chave_nfe - Gera a chave de acesso da NFe automaticamente ao inserir ou atualizar registros na tabela nota_cab.](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_gerar_chave_nfe())
- [funcao_log_alteracao_notcab_cnf - Registrar automaticamente alterações realizadas na coluna notcab_cnf da tabela nota_cab, guardando o valor anterior na tabela de log nota_chave_nfe_log. ](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_log_alteracao_notcab_cnf())
- [funcao_atualiza_findoc_dt_entrega - Atualiza a data de entrega de mercadorias no documento financeiro fin_documento baseada na nota fiscal recebida nota_cab](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_atualiza_findoc_dt_entrega)
- [funcao_atualiza_findoc_dt_cancelamento - Atualiza a data de cancelamento e o status de ativo ou inativo no documento financeiro fin_documento baseado na atualização da nota fiscal nota_cab](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_atualiza_findoc_dt_cancelamento)
- [funcao_listar_tabelas_para_vacuum - Lista tabelas com alta porcentagem de registros mortos, indicando necessidade de manutenção (VACUUM), com alertas visuais automáticos (🟢 OK, 🟠 ALERTA, 🔴 CRÍTICO).](https://github.com/cezarccp/funcoes_erp_postgres/wiki/fun%C3%A7%C3%A3o:-funcao_listar_tabelas_para_vacuum())
- [funcao_valida_campos_obrigatorios_asterisco - Função trigger que valida dinamicamente todos os campos obrigatórios de uma tabela, baseando-se no comentário da coluna que contém (*). Caso encontre valores nulos ou vazios, gera uma mensagem de erro consolidada](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_valida_campos_obrigatorios_asterisco)
- [funcao_desativa_registro - Função trigger que gerencia automaticamente os campos de inativação e reativação de registros usando o usuário da aplicação, identificado pela variável app.session_id.](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_desativa_registro())
- [funcao_remover_acentos_maiusculo - Função SQL que remove acentuação, normaliza espaços e transforma todo o texto em maiúsculo, ideal para padronização de entradas textuais.](https://github.com/cezarccp/funcoes_erp_postgres/wiki/Fun%C3%A7%C3%A3o:-funcao_remover_acentos_maiusculo())