# 📖 Manual Oficial de Atualização - Portal ERP PostgreSQL

**Versão:** v1.2 FINAL  
**Última Revisão:** 26/04/2025  
**Responsável:** Cezar

---

## 🛠️ 1. Estrutura do Portal

```plaintext
/portal/
├── login.html              # Tela de login de acesso ao portal
├── landing.html            # Página institucional de boas-vindas
├── home.html               # Página principal do portal
├── index_com_busca.html    # Página de busca de funções
├── dashboard.html          # Dashboard dinâmico de controle
├── version.json            # Controle de versão e data de revisão
├── update_version.bat      # Script Windows para atualizar versão
├── update_version.sh       # Script Linux/Mac para atualizar versão
└── /documentacao/
     └── documentacao_funcao_montar_chave_nfe.html # Função documentada
```

---

## 📂 2. Como Atualizar ou Adicionar uma Nova Função

1. Criar um novo arquivo HTML seguindo o padrão visual (basear-se no `documentacao_funcao_montar_chave_nfe.html`).
2. Salvar o arquivo dentro da pasta `/documentacao/`.
3. Atualizar manualmente o `index_com_busca.html` adicionando o link da nova função.

> **Recomendação:** Manter a mesma estrutura de seção: Descrição, Recursos, Código, Exemplo.

---

## 🆚 3. Como Atualizar a Versão do Portal

### Windows:
1. Clique duas vezes no arquivo `update_version.bat`.
2. O script irá:
    - Incrementar a versão (`v1.2` → `v1.3`).
    - Atualizar a data/hora da última revisão no `version.json`.

### Linux/Mac:
1. Abra o terminal.
2. Dê permissão para o script:
    ```bash
    chmod +x update_version.sh
    ```
3. Execute o script:
    ```bash
    ./update_version.sh
    ```

---

## 🔧 4. Como Corrigir Manualmente a Data/Hora da Revisão

1. Abra o arquivo `version.json` em um editor de texto.
2. Atualize o campo `"data_ultima_revisao"` manualmente para a data/hora correta.
3. Exemplo de formato:
    ```json
    "data_ultima_revisao": "26/04/2025 15:45"
    ```

> **Nota:** Essa edição só é necessária se não quiser usar os scripts automáticos.

---

## 🔐 5. Como Gerenciar o Acesso ao Portal

- Usuário padrão: `admin`
- Senha padrão: `senha123`

**Para alterar:**
1. Abra o `login.html`.
2. Ajuste os valores dentro da função `validarLogin()`.

Exemplo:
```javascript
if (username === 'novo_usuario' && password === 'nova_senha') { ... }
```

---

## 🌐 6. Publicação Online (Opcional)

O portal pode ser facilmente publicado em:
- GitHub Pages
- Servidor Apache/Nginx local
- Serviços de hospedagem estática

> **Recomendação:** Sempre manter backups da pasta `/portal/`.

---

## 🏁 7. Boas Práticas de Manutenção

- 🔵 Sempre atualize a versão após adicionar/modificar funções.
- 🔵 Faça backup antes de alterações maiores.
- 🔵 Teste o portal localmente antes de subir para produção.
- 🔵 Mantenha o layout consistente para todas as páginas.

---

# 📜 FIM DO MANUAL



# Portal de Documentação ERP PostgreSQL

Organizando o conhecimento para impulsionar a excelência técnica 🚀

## Sobre o Projeto

Este portal tem como missão organizar, padronizar e democratizar o acesso à documentação técnica das funções do ERP PostgreSQL, garantindo agilidade e confiabilidade no desenvolvimento de sistemas corporativos.

## Tecnologias Utilizadas

- PostgreSQL 14
- PL/pgSQL
- HTML5 & CSS3
- JavaScript Puro
## Acesse a Documentação

- [📚 Ir para o Portal de Documentação Funções](https://github.com/cezarccp/funcoes_erp_postgres/wiki/001-%E2%80%90-Portal-de-Documenta%C3%A7%C3%A3o-ERP-PostgreSQL-%E2%80%90-Fun%C3%A7%C3%B5es)
- [📊 Ir para o Portal de Documentação Views](https://github.com/cezarccp/funcoes_erp_postgres/wiki/002-%E2%80%90-Portal-de-Documenta%C3%A7%C3%A3o-ERP-PostgreSQL-%E2%80%90-View)