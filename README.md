# Olá, eu sou o Juliano 👋

**Analista de Suporte de TI · APIs e Integrações** — Brasil 🇧🇷 (remoto)

### Sobre mim
Sou analista de suporte de TI e trabalho no ponto onde os sistemas se conversam: **APIs e integrações**.
Desde 2022 atuo no suporte de uma plataforma SaaS de e-commerce B2B. Lá investigo pedidos, preços e estoque que
não sincronizam entre marketplaces, ERPs e parceiros. Somando com a experiência anterior em suporte e infraestrutura,
são **mais de 7 anos em TI**.

Meu trabalho começa quando algo "simplesmente não funciona" e ninguém sabe onde está o problema. Eu reproduzo a falha,
sigo a requisição pelos logs e payloads, separo o que é erro de dados, de configuração, de autenticação ou de código,
e entrego para a Engenharia um diagnóstico com **causa raiz, evidências e passo a passo para reproduzir**.
Quando o problema se repete, escrevo artigo na base de conhecimento para o próximo atendimento ser mais rápido.

Fora do trabalho, programo projetos pessoais para resolver problemas reais do meu dia a dia, sempre com testes
automatizados: automação de navegador, APIs em Python e aplicações web em React e Node.js.

**O que busco:** vagas de **suporte técnico N2/N3, analista de integrações, desenvolvedor júnior** ou
**estágio em desenvolvimento e cloud**, de preferência remotas.

### O que faço no dia a dia
- 🔌 **APIs (REST / JSON / XML):** reproduzo e valido falhas com **Postman** (coleções, variáveis de ambiente, testes de resposta) e **cURL**. Também leio contratos **OpenAPI/Swagger**.
- 🔎 **Diagnóstico:** logs no **Kibana/Elasticsearch** por correlation ID, erros HTTP (400, 401/403, 409, 5xx), autenticação (**OAuth 2.0, JWT, API keys**), certificados, DNS e timeouts.
- 🗄️ **Dados:** **SQL** (JOINs, leitura de stored procedures), consultas simples no **MongoDB** e **DevTools** do navegador.
- 🎫 **Processo de suporte:** **Jira Service Management** e **Zendesk**: filas, SLAs, escalonamento N1 → N2/Engenharia e artigos da base de conhecimento.
- 💻 **Código:** **Python** (FastAPI) e **JavaScript/TypeScript** (React, Node.js, Playwright) em projetos pessoais.

### Tecnologias
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=databricks&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Kibana%20%2F%20Elastic-005571?logo=elasticsearch&logoColor=white)
![Jira](https://img.shields.io/badge/Jira%20Service%20Management-0052CC?logo=jira&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

### Projetos em destaque

#### [Hopper OS](https://github.com/JuCesar-Oli/hopper-os-showcase): plataforma de gestão multiempresa, em produção
Produto da **Hopper Software**, a minha empresa. Um sistema e um login atendem negócios de tipos diferentes
(alimentação, serviços com agendamento e energia solar), e cada empresa vê **somente os seus dados**.
- **Módulos:** cardápio digital, pedidos, cozinha, caixa, estoque, agenda, CRM, ordens de serviço, financeiro e fiscal, ligáveis por empresa.
- **Segurança e LGPD:** isolamento entre empresas conferido no servidor, teste automático que falha se alguma rota ficar sem proteção, e dados pessoais cifrados.
- **Qualidade:** 230 testes automatizados e 45 roteiros ponta a ponta.

`Next.js` · `React` · `TypeScript` · `PostgreSQL` · `Drizzle` · `Tailwind` · `PWA`

<p>
  <a href="https://github.com/JuCesar-Oli/hopper-os-showcase#telas"><img src="https://raw.githubusercontent.com/JuCesar-Oli/hopper-os-showcase/main/imagens/04-painel-inicio.png" alt="Hopper OS: painel do dia" width="49%"></a>
  <a href="https://github.com/JuCesar-Oli/hopper-os-showcase#telas"><img src="https://raw.githubusercontent.com/JuCesar-Oli/hopper-os-showcase/main/imagens/06-crm-solar.png" alt="Hopper OS: CRM em kanban" width="49%"></a>
</p>

#### [Prumo](https://github.com/JuCesar-Oli/prumo-showcase): assistente pessoal para organizar o dia
Assistente pessoal de desktop que junta **e-mails, agenda, tarefas, chamados, mensagens e vagas** num só lugar.
Ele lê tudo por **APIs oficiais** (Gmail, Google Calendar, Jira), transforma pedidos em tarefas e explica **por que**
cada uma é prioridade, com um motor de regras explicável.
- **Integrações:** sincronização incremental com cursor e recuperação de falhas, e deduplicação do mesmo pedido vindo de fontes diferentes.
- **Segurança:** Gmail somente leitura, credenciais no Cofre do Windows, OAuth com PKCE e mascaramento automático de segredos nos logs.
- **Qualidade:** 264 testes automatizados.

`FastAPI` · `SQLite/FTS5` · `React` · `TypeScript` · `Tailwind` · `Electron` · `pytest`

<p>
  <a href="https://github.com/JuCesar-Oli/prumo-showcase#telas"><img src="https://raw.githubusercontent.com/JuCesar-Oli/prumo-showcase/main/imagens/01-hoje.png" alt="Prumo: tela Hoje" width="49%"></a>
  <a href="https://github.com/JuCesar-Oli/prumo-showcase#telas"><img src="https://raw.githubusercontent.com/JuCesar-Oli/prumo-showcase/main/imagens/04-vagas.png" alt="Prumo: vagas com nota de compatibilidade" width="49%"></a>
</p>

<sub>Telas com dados fictícios. Clique numa imagem para ver todas.</sub>

### Outros projetos
| Projeto | O que faz | Tecnologias |
|---|---|---|
| [web-task-automation](https://github.com/JuCesar-Oli/web-task-automation) | Automação web agendada e determinística: agendador próprio, novas tentativas seguras, bot do Telegram, painel web e 128 testes | Node.js · Playwright · SQLite · Fastify |
| [enem-tri-simulator](https://github.com/JuCesar-Oli/enem-tri-simulator) | Simulados do ENEM com questões reais e nota pela TRI validada com notas oficiais. Integra uma API aberta com os microdados do INEP | JavaScript · Python · TRI |

### Idiomas
Português (nativo) · Inglês (leitura e escrita avançadas)

### Contato
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juliano-cesar-de-oliveira)
[![E-mail](https://img.shields.io/badge/E--mail-jcesaroliveira.pro%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:jcesaroliveira.pro@gmail.com)

<details>
<summary>🇺🇸 In English</summary>

**IT Support Analyst · APIs & Integrations** (Brazil, remote), with 7+ years in support and IT. Since 2022 I have supported
a B2B e-commerce SaaS platform, troubleshooting integrations between marketplaces, ERPs and partners. I use Postman,
cURL, Kibana, SQL and Jira Service Management, and I escalate to Engineering with root cause and full evidence.
Featured projects: **[Hopper OS](https://github.com/JuCesar-Oli/hopper-os-showcase)**, a multi-tenant management platform in production built by my company, and **[Prumo](https://github.com/JuCesar-Oli/prumo-showcase)**, a desktop assistant that unifies e-mail, calendar, tasks and tickets through official APIs, with explainable prioritization and 264 tests.
Looking for remote roles in technical support (L2/L3), integrations, junior development or dev/cloud internships.

</details>
