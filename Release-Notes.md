# 📊 Aplicação de Relatórios Interativos - Release Notes

## Versão 1.1.0 - 2024-07-19

### Novas Funcionalidades 🚀

- **Agregação de Relatórios de Múltiplos Times:** Agora, a aplicação permite agregar e centralizar relatórios do Power BI de vários times, facilitando o acesso e a análise em um único local.
- **Controle de Acesso Baseado em Funções (RBAC):** Implementação de um sistema de controle de acesso baseado em funções, garantindo que apenas usuários cadastrados pelos admins possam acessar a aplicação. Usuários externos/públicos não podem se registrar.
- **Autenticação Segura:** Utilização do Firebase para autenticação, garantindo que apenas usuários autorizados possam acessar os relatórios.

### Melhorias 🛠️

- **Integração Contínua com AWS Amplify:** Automatização do processo de build e deployment utilizando o AWS Amplify, assegurando atualizações rápidas e seguras para os ambientes de desenvolvimento (dev) e produção (prod).
- **Interface do Usuário Aprimorada:** Uso do Tailwind CSS para uma interface mais atraente e responsiva.

### Correções de Bugs 🐛

- **Correção de Redirecionamentos:** Links para relatórios embutidos no Power BI agora redirecionam corretamente os usuários para os relatórios designados.
- **Aprimoramentos na Autenticação:** Correção de problemas relacionados ao login de usuários, garantindo uma experiência de autenticação mais fluida e segura.

### Links Úteis 🔗

- [Documentação do Projeto](https://github.com/AndrewVictorSilva/smc/wiki/Customer-Governance-Portal)
- [Repositório GitHub](https://github.com/AndrewVictorSilva/smc)

### Notas Adicionais 📋

- **Desenvolvimento Rápido com ViteJS:** Ferramenta de build rápida, proporcionando um ambiente de desenvolvimento ágil e eficiente.
- **Publicação de Relatórios:** A equipe de dados cria e publica relatórios no Power BI, e os links desses relatórios são embutidos na aplicação web para acesso direto pelos clientes.
