# Level 1 - Assistente de IA Especialista

## Visão Geral

O **Level 1** é uma solução de software que atua como um **assistente técnico de Nível 1**, projetado para fornecer suporte inteligente e especializado. A plataforma transforma a maneira como usuários interagem com suas bases de conhecimento, permitindo-lhes "conversar com seus documentos". Através de uma interface de chat web, o usuário pode fornecer documentos em formato PDF ou de links de conteúdo e, a partir deles, criar instantaneamente um chatbot especialista, pronto para responder perguntas de forma precisa e contextualizada e trabalhando de forma dinâmica e flexível, permitindo que o usuário faça trocas ágeis de documentação, mantendo dessa forma a obtenção de respostas precisas e rápidas.

## Identificação do Problema que Será Abordado

No cenário tecnológico atual, muitas empresas, especialmente as de pequeno e médio porte, enfrentam um dilema: a necessidade de um suporte técnico ágil e especialista e a inviabilidade financeira de treinar e manter um modelo de linguagem de grande escala (LLM) próprio ou técnicos especializados o suficiente para suprir essa demanda. O custo e a complexidade de treinar uma IA para uma base de conhecimento específica são inviáveis para empresas desse porte. Além disso, a utilização de LLMs generalistas, baseadas na nuvem, gera descontentamento por não lidar com documentações proprietárias e causa grandes preocupações a respeito da segurança e da privacidade de dados corporativos sensíveis contidos em documentações proprietárias.

O **Level 1** surge como a solução para este problema, oferecendo uma plataforma de baixíssimo custo, altamente adaptável e segura. Ele não requer o treinamento de uma LLM, mas a utiliza de forma auxiliar, apenas para refinamento na compreensão das perguntas, formulação das respostas de forma intuitiva e ágil e realização da tradução instantânea de conteúdo, permitindo que o usuário converse com o assistente independente do idioma, mantendo-se alinhado ao que o usuário necessita e abordando de forma mínima conteúdos que fogem dos pertencentes a documentação fornecida pelo usuário.

## Relevância e Importância do Problema

A capacidade de implantar um assistente especializado de forma rápida e barata democratiza o acesso a ferramentas de IA de ponta. Para empresas, isso se traduz em um aumento de produtividade, pois equipes podem consultar manuais técnicos, políticas internas e documentações de projetos de forma instantânea, rápida e dinâmica.

A arquitetura do **Level 1** foi pensada para ser flexível, permitindo que a aplicação funcione em múltiplos idiomas e, crucialmente, possa ser implantada em um ambiente completamente local. Ao substituir a chamada à API externa pela chamada a um modelo de LLM local (como Llama ou DeepSeek), a empresa pode garantir que nenhuma informação sensível saia de sua infraestrutura, resolvendo uma das maiores barreiras para a adoção de IA em ambientes corporativos e ainda mantendo a agilidade e precisão.

## Proposta de Solução para o Problema Identificado

O sistema **Level 1** oferece as seguintes funcionalidades para resolver os problemas identificados:

* **Base de Conhecimento Plug-and-Play:** Permite que o usuário carregue documentos PDF e URLs para criar uma base de conhecimento instantânea, sem custos de treinamento e podendo alterar a quaquer momento de forma rápida e intuitiva.
* **Interação via Chat Inteligente:** Fornece uma interface de chat onde o usuário pode fazer perguntas em linguagem natural e no idioma que preferir, com o sistema utilizando a LLM auxiliar para interpretar a intenção e buscar a melhor resposta.
* **Arquitetura RAG para Precisão e Segurança:** Utiliza um pipeline de Geração Aumentada por Recuperação (RAG) que garante que as respostas sejam estritamente baseadas no conteúdo fornecido, oferecendo controle total sobre a fonte da verdade.
* **Flexibilidade de Deploy:** A arquitetura modular permite a implantação tanto na nuvem quanto em ambientes locais (on-premise), garantindo soberania e privacidade dos dados.

## Gestão de Configuração

* **Controle de Versão:** O projeto utiliza **Git** para um rigoroso controle de versão, com todo o histórico de desenvolvimento disponível em repositórios dedicados no GitHub.
* **Qualidade Contínua:** O **SonarQube Cloud** é integrado ao projeto para realizar análises e testes de código a cada novo commit, garantindo um controle contínuo da qualidade, segurança e cobertura de testes do projeto.
* **Gestão de Demandas:** O acompanhamento das tarefas e o progresso do projeto são gerenciados através de um quadro **Scrum** utilizando a ferramenta Jira.
* **Publicação (CI/CD):** O deploy das aplicações de Backend e Frontend é automatizado através de pipelines no **GitHub Actions**, que publicam as novas versões na **AWS (Elastic Beanstalk)**.