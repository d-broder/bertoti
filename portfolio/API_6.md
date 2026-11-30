# API 6º Semestre (Banco de Dados) - 02/2026

[![GitHub Repositório do Projeto](https://img.shields.io/badge/GitHub-Repositório%20Projeto-181717?style=for-the-badge&logo=github)](https://github.com/SQLutionsFATEC/API-6-Semestre)

**Parceiro Acadêmico:** [Akaer](https://www.akaer.com.br/)

![Akaer](./assets/logo-akaer.png)

**Repositórios:** [Documentação geral](https://github.com/SQLutionsFATEC/API-6-Semestre) · [Back-end](https://github.com/SQLutionsFATEC/API-6-Semestre-Backend) · [Front-end](https://github.com/SQLutionsFATEC/API-6-Semestre-Frontend)

## Resumo do Projeto 📋

A Akaer, empresa brasileira de engenharia aeroespacial e de defesa fundada em 1992 e sediada em São José dos Campos, relatou que seus engenheiros tinham dificuldade para localizar e classificar documentos técnicos e normativos. Encontrar um documento exigia abrir arquivos de centenas de páginas até localizar a informação desejada, e classificar cada arquivo com etiquetas era um processo manual que consumia minutos ou horas. Em ambos os casos, o engenheiro precisava interromper a tarefa em andamento para procurar e organizar o material. A equipe SQLutions propôs o **IAzimute**, uma aplicação web de busca, etiquetamento e controle de documentos que reúne a base documental em um único ambiente, com classificação automática, busca semântica, visualização segura e controle de acesso.

A solução recebe arquivos PDF e DOCX, extrai o texto por página e aplica OCR quando a página não possui camada textual. O conteúdo é dividido em blocos, convertido em vetores por um modelo de embeddings executado localmente e armazenado no PostgreSQL com a extensão pgvector. A partir dessa base, a aplicação oferece busca por nome, filtros combinados de setor, nível, data e etiquetas, e busca por contexto que combina correspondência textual com similaridade vetorial. Um assistente conversacional com arquitetura RAG utiliza os três documentos mais relevantes e apenas aqueles que o usuário pode acessar para responder em linguagem natural, citando a página de origem.

O controle de acesso é feito com o Keycloak, que centraliza identidade, papéis e setores. Engenheiros visualizam os documentos compatíveis com seu setor e nível de sigilo, enquanto operadores administram o acervo, os usuários e as solicitações de acesso. Atendendo à LGPD, o sistema mantém registro de consentimento, avisos de incidentes de vazamento, exclusão de conta com anonimização dos dados e um banco independente de tombamentos que preserva as exclusões mesmo após a restauração de backups.

## Tecnologias Adotadas 💻

- [Python](https://www.python.org/): Linguagem do back-end e das rotinas de extração, classificação e busca.
- [Django](https://www.djangoproject.com/): Framework web do back-end.
- [Django REST Framework](https://www.django-rest-framework.org/): Construção da API REST consumida pelo front-end.
- [PostgreSQL](https://www.postgresql.org/): Banco de dados relacional da aplicação.
- [pgvector](https://github.com/pgvector/pgvector): Armazenamento de embeddings e busca por similaridade vetorial.
- [Keycloak](https://www.keycloak.org/): Provedor de identidade com OpenID Connect, papéis e setores.
- [llama.cpp](https://github.com/ggml-org/llama.cpp): Execução local dos modelos de embeddings e de chat.
- [nomic-embed-text-v1.5](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5-GGUF): Modelo de embeddings dos blocos de texto.
- [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF): Modelo de linguagem do assistente conversacional.
- [spaCy](https://spacy.io/): Processamento de linguagem natural e extração de termos da pergunta.
- [scikit-learn](https://scikit-learn.org/): Modelo de classificação automática do setor do documento.
- [BERTopic](https://maartengr.github.io/BERTopic/): Geração automática de etiquetas a partir dos temas do texto.
- [PyMuPDF](https://pymupdf.readthedocs.io/) e [Tesseract](https://tesseract-ocr.github.io/): Extração de texto e OCR das páginas.
- [React](https://react.dev/): Biblioteca para construção das interfaces.
- [JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript): Linguagem do front-end.
- [Vite](https://vite.dev/): Build e servidor de desenvolvimento do front-end.
- [Tailwind CSS](https://tailwindcss.com/): Estilização das telas.
- [PDF.js](https://mozilla.github.io/pdf.js/): Visualização dos documentos dentro do sistema.
- [Axios](https://axios-http.com/) e [keycloak-js](https://www.keycloak.org/securing-apps/javascript-adapter): Consumo da API e autenticação no navegador.
- [drf-spectacular](https://drf-spectacular.readthedocs.io/): Documentação OpenAPI da API.
- [Docker](https://www.docker.com/): Conteinerização dos serviços, do banco e dos modelos.
- [GitHub Actions](https://github.com/features/actions): Esteiras de integração contínua.
- [SonarQube](https://www.sonarsource.com/products/sonarqube/): Análise estática de qualidade e segurança.
- [Pytest](https://docs.pytest.org/) e [Vitest](https://vitest.dev/): Testes automatizados de back-end e front-end.
- [Jira](https://www.atlassian.com/software/jira), [Figma](https://www.figma.com/) e [Git](https://git-scm.com/): Gestão ágil, prototipação e versionamento.

## Contribuições Individuais 🎯

### Atuação como Desenvolvedor Full-Stack e DevOps

Atuei como desenvolvedor da equipe, com foco na camada de identidade, nas rotinas de privacidade e no fluxo de solicitações de acesso, tanto no back-end quanto no front-end. Também fui responsável pela integração contínua dos repositórios.

Na autenticação, integrei o Keycloak ao ambiente com Docker Compose e à API em Django REST Framework. Implementei a validação dos tokens de acesso recebidos do front-end, o cliente da Admin REST API autenticado por service account do realm e as rotas de perfil e de usuários. Esse trabalho incluiu a criação, a atualização e a consulta de contas no Keycloak, o tratamento das particularidades da versão 26 e a documentação do esquema de autenticação Bearer no Swagger.

Na frente de privacidade e LGPD, implementei a exclusão de conta pelo próprio usuário e por operadores ou administradores. Em vez de apagar registros de forma definitiva, o fluxo anonimiza os dados pessoais, registra o hash do usuário excluído e envia um e-mail de comprovação. Para que uma restauração de backup não recrie contas já excluídas, criei um banco independente de tombamentos, com um roteador de banco dedicado, além das rotinas de backup, restauração e expurgo dos registros pendentes. Complementando esse conjunto, implementei o gerenciamento de consentimento dos termos de uso e o aviso de incidentes de vazamento, exibido apenas enquanto o usuário não confirma a ciência do ocorrido.

No fluxo de solicitações de acesso, desenvolvi a integração completa entre as duas camadas: o engenheiro solicita acesso a um documento restrito pelo modal de detalhes, o operador analisa, aprova ou recusa os pedidos em uma página dedicada e o documento passa a ser liberado para o solicitante por meio de uma regra de acesso especial aplicada nas rotas de documento e no chat. Também construí o modal de detalhes do documento e a rota de visualização, com correções de acessibilidade apontadas pelo SonarQube.

Na dimensão de DevOps, implantei a esteira inicial de integração contínua do front-end, com análise estática, testes com Vitest, cobertura e compilação, e ajustei as esteiras de back-end para executar todas as suítes de teste no job de cobertura e publicar os resultados no SonarQube.

## Funcionamento 💡

Demonstrações das entregas de cada sprint:

- [Sprint 1 - Busca por nome, classificação automática e busca no conteúdo](https://www.youtube.com/watch?v=T49qXj-Kcdc)
- [Sprint 2 - Filtros, upload, visualizador seguro e controle de acesso](https://youtu.be/ulyPjKx72JM)
- [Aplicação em execução](https://www.youtube.com/watch?v=iJTb0-J2CRk)
- [Sprint 3 - Solicitações de acesso, consentimento e assistente conversacional](https://youtu.be/F1TX8XDnyWQ)

## Aprendizados Efetivos 📖

O projeto aprofundou a integração entre identidade, dados e inteligência artificial em uma mesma aplicação. Aprendi a estruturar a autenticação com OpenID Connect e Keycloak, a validar tokens no back-end e a administrar usuários por meio da Admin API, mantendo o front-end e a API alinhados quanto a papéis e permissões.

Na camada de dados, tive contato com um pipeline completo de recuperação de informação: extração de texto e OCR, divisão em blocos, geração de embeddings locais, armazenamento em pgvector com índice HNSW e combinação de busca textual com similaridade vetorial. Também compreendi como restringir a recuperação aos documentos permitidos ao usuário, requisito essencial para que o assistente RAG não exponha conteúdo restrito.

A atuação em LGPD foi a evolução mais significativa. Implementar anonimização, consentimento, aviso de incidentes e tombamentos exigiu pensar no ciclo de vida do dado para além da exclusão imediata, incluindo o comportamento do sistema após restaurações de backup. Na integração contínua, consolidei a construção de esteiras com testes, cobertura e análise estática, e passei a tratar qualidade e privacidade como critérios verificáveis do processo.

### Hard Skills

| Tecnologia/Metodologia | Nota | Classificação |
| --- | --- | --- |
| Metodologia Ágil Scrum | ★★★★★ | Sei fazer com autonomia |
| Python | ★★★★☆ | Sei fazer com ajuda |
| Django | ★★★★☆ | Sei fazer com ajuda |
| PostgreSQL | ★★★★★ | Sei fazer com autonomia |
| pgvector | ★★★★☆ | Sei fazer com ajuda |
| Keycloak | ★★★★☆ | Sei fazer com ajuda |
| React | ★★★★☆ | Sei fazer com ajuda |
| JavaScript | ★★★★☆ | Sei fazer com ajuda |
| Docker | ★★★★★ | Sei fazer com autonomia |
| GitHub Actions | ★★★★☆ | Sei fazer com ajuda |
| SonarQube | ★★★★☆ | Sei fazer com ajuda |
| LGPD | ★★★★☆ | Sei fazer com ajuda |
| Git | ★★★★★ | Sei fazer com autonomia |

### Soft Skills

| Habilidade | Descrição |
| --- | --- |
| Segurança e responsabilidade | Tratei autenticação, permissões e dados pessoais com atenção ao impacto de cada decisão. |
| Organização e documentação | Registrei fluxos de autenticação, exclusão de usuários e comportamento de backup e restauração. |
| Comunicação | Alinhei contratos de API e regras de acesso entre o front-end, o back-end e a equipe. |
| Trabalho em equipe | Integrei o trabalho de identidade e privacidade às demais funcionalidades do produto. |
| Proatividade | Estudei Keycloak, pgvector e práticas de LGPD para implementar as rotinas do projeto. |
| Atenção aos detalhes | Revisei permissões, avisos de acessibilidade e casos de borda apontados pela análise estática. |
