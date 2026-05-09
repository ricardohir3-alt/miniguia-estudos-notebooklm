# 📚 Miniguia de Estudos: Criando Dashboards Comerciais com Python (Streamlit e SQLAlchemy)

Bem-vindo ao meu repositório do desafio da DIO! Este projeto utiliza o **NotebookLM** da Google como ferramenta de aprendizagem ativa para explorar e consolidar conhecimentos sobre o desenvolvimento de aplicações web voltadas para a gestão e inteligência de negócios.

## 🎯 Contexto e Objetivos

O tema escolhido para este caderno temático é a **Integração de Python com Streamlit e SQLAlchemy para construção de Sistemas Comerciais**. 

**Objetivos de Estudo:**
- Compreender a arquitetura básica de uma aplicação web com Streamlit.
- Entender como o SQLAlchemy (ORM) gerencia a conexão e as operações de banco de dados.
- Mapear as melhores práticas para organizar o código em projetos de automação e análise de dados (ex: cadastro de motoristas, fornecedores e controle de despesas).
- Utilizar a IA para destrinchar conceitos complexos de documentações técnicas oficiais.

## 📂 Curadoria de Fontes

Para alimentar o NotebookLM e garantir que a IA tivesse um contexto técnico preciso, foram selecionadas as seguintes fontes abertas:

1. **[Documentação Oficial do Streamlit]** (Texto/PDF extraído do site oficial) - Foco em componentes de interface e *Session State*.
2. **[Tutorial de SQLAlchemy 2.0]** (Artigo/PDF) - Foco na criação de *Engines* e modelagem de tabelas.
3. **[Guia de Boas Práticas em Python para Análise de Dados]** (PDF) - Contexto sobre manipulação de dados comerciais e lógicas de negócios.
*(Nota: Substitua pelos links ou nomes exatos dos PDFs que você subir no NotebookLM)*

## 🛠️ Engenharia de Prompts e "Cicatrizes"

Durante a exploração do tema no NotebookLM, testei diferentes abordagens de prompts para extrair o melhor conhecimento das fontes.

**Tentativa 1 (Prompt Genérico):**
> *"Como eu conecto o banco de dados no Streamlit?"*
* **Resultado:** A IA deu uma resposta muito superficial, apenas citando bibliotecas genéricas sem focar no SQLAlchemy.
* **Cicatriz/Troubleshooting:** Percebi que precisava ancorar a pergunta nas fontes específicas que fiz upload.

**Tentativa 2 (Prompt Estratégico - Sucesso):**
> *"Com base no documento sobre SQLAlchemy e na documentação do Streamlit, crie um passo a passo de como configurar uma `engine` segura que não trave a aplicação web ao recarregar a página."*
* **Resultado:** Excelente. A IA utilizou o conceito de `@st.cache_resource` do Streamlit combinado com a criação da Engine do SQLAlchemy, explicando o porquê dessa prática.

## 📖 Miniguia de Estudo (Consolidado)

### 1. Resumos Estruturados
* **Streamlit para Dashboards:** É uma biblioteca que transforma scripts Python em web apps interativos em minutos. Ideal para exibir métricas de fretes, impostos (como ICMS) e cadastro de fornecedores sem precisar escrever HTML/CSS complexo.
* **SQLAlchemy (ORM):** Funciona como uma ponte entre o código Python e o banco de dados relacional. Em vez de escrever comandos SQL puros, manipulamos "Objetos" no Python que representam as tabelas do banco.

### 2. Glossário
* **Session State:** Recurso do Streamlit para compartilhar variáveis entre as recargas de tela.
* **ORM (Object-Relational Mapping):** Técnica que permite consultar e manipular dados de um banco de dados usando o paradigma orientado a objetos.
* **Engine:** O ponto de partida para qualquer aplicação SQLAlchemy, responsável por gerenciar a conexão com o banco de dados (como SQLite, PostgreSQL, etc.).

### 3. Prompts Reutilizáveis para Revisão
Para futuras revisões no NotebookLM, posso utilizar estes prompts padronizados:
* *"Atue como um desenvolvedor Sênior de Python. Explique o conceito de [INSERIR CONCEITO] usando uma analogia com processos de logística e armazenagem de produtos."*
* *"Gere um quiz de 3 perguntas de múltipla escolha sobre [INSERIR TEMA DA FONTE] baseado nos documentos anexados."*
* *"Resuma as melhores práticas de [TEMA] em 5 tópicos (bullet points) focados em eficiência de código."*
