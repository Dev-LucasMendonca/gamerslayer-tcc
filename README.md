🎮 GamersLayer — Projeto Acadêmico de Análise de Compatibilidade de Jogos Android
React Native 0.76.9

📌 Visão Geral

O GamersLayer é um projeto acadêmico desenvolvido como Trabalho de Conclusão de Curso (TCC) no curso de Ciência da Computação, com foco em demonstrar competências técnicas em desenvolvimento mobile, arquitetura de software e integração com serviços externos.

O aplicativo propõe a análise de compatibilidade entre jogos Android e dispositivos móveis, comparando especificações técnicas do aparelho com requisitos de jogos disponíveis na Google Play Store, retornando uma pontuação de compatibilidade acompanhada de feedback visual.

⚠️ Importante: este repositório não representa um produto final pronto para uso, mas sim um protótipo técnico e conceitual, com foco educacional e demonstrativo.

🎯 Objetivo do Projeto

Este projeto foi desenvolvido com fins exclusivamente acadêmicos, visando demonstrar:

Arquitetura de aplicações mobile em React Native + TypeScript

Organização de código em camadas (screens, services, config, navigation)

Integração com Firebase (Auth, Firestore, Functions)

Consumo e abstração de APIs REST externas

Coleta e processamento de dados técnicos do dispositivo

Aplicação de lógica algorítmica para análise de compatibilidade

Boas práticas de versionamento e documentação técnica

🧠 O que este projeto DEMONSTRA tecnicamente
📱 Desenvolvimento Mobile

React Native com TypeScript

Expo e APIs nativas (Device, Battery, FileSystem)

Navegação entre telas com React Navigation

Componentes reutilizáveis

Estilização modular

Armazenamento local com AsyncStorage

☁️ Backend e Cloud

Firebase Authentication

Firestore para persistência de dados

Firebase Functions (Node.js)

Organização de variáveis de ambiente

Arquitetura serverless

🌐 Integração de APIs

Consumo de APIs REST com Axios

Abstração de serviços externos

Tipagem de respostas HTTP

Estrutura para múltiplas fontes de dados (Play Store, IGDB)

📊 Lógica e Algoritmos

Análise de compatibilidade hardware/software

Sistema de pontuação customizado

Processamento de dados técnicos do dispositivo

Cache local de informações

⚠️ Estado Atual do Projeto

🔧 STATUS: Protótipo acadêmico / demonstrativo

✅ Funcionalidades demonstradas

Estrutura de UI e navegação

Coleta de dados técnicos do dispositivo

Arquitetura de autenticação

Estrutura de backend

Algoritmos de análise

❌ Funcionalidades que NÃO funcionam sem configuração externa

Login e cadastro de usuários

Persistência de dados no Firestore

Busca real de jogos na Play Store

Integração com APIs de terceiros

Notificações por email

🚨 Aviso Crítico

⚠️ ESTE PROJETO NÃO FUNCIONA IMEDIATAMENTE APÓS O CLONE

Para execução completa, são necessárias configurações externas obrigatórias, incluindo:

Criação e configuração de um projeto Firebase

Chaves de APIs externas (RapidAPI, IGDB, etc.)

Variáveis de ambiente (.env)

Serviços de email

Assets de aplicativo (ícones, splash screen)

Algumas dessas dependências podem envolver custos financeiros.

🧩 Estrutura do Projeto
Projeto-Tcc-App/
├── src/
│   ├── components/      # Componentes reutilizáveis
│   ├── config/          # Configurações (Firebase, ambiente)
│   ├── navigation/      # Rotas e navegação
│   ├── screens/         # Telas do aplicativo
│   ├── services/        # Integrações com APIs
│   ├── styles/          # Estilos globais
│   └── types/           # Tipagens TypeScript
│
├── functions/           # Firebase Functions (Backend)
│
├── docs/                # Documentação acadêmica (PDFs, relatórios)
├── README.md
├── LICENSE
└── .env.example

📄 Documentação Acadêmica

Este repositório inclui documentação em PDF, como:

Relatórios do TCC

Diagramas

Análises técnicas

Documentação de requisitos

📌 Motivo de manter a documentação no GitHub:
A inclusão desses arquivos tem como objetivo preservar o contexto acadêmico, facilitar a avaliação técnica e permitir que recrutadores, professores ou outros estudantes compreendam as decisões arquiteturais e conceituais adotadas no projeto.

Nenhuma informação sensível está presente nesses documentos.

🛠️ Requisitos (para estudo ou extensão do projeto)

Node.js 18+

Expo CLI

Yarn ou npm

Android Studio (testes Android)

Conta Firebase configurada

Chaves de APIs externas

🎓 Contexto Acadêmico

📚 Trabalho de Conclusão de Curso — Ciência da Computação

Este projeto foi avaliado com foco em:

Capacidade técnica

Organização de código

Arquitetura de software

Integração de múltiplas tecnologias

Resolução de problemas complexos

🚫 Não recomendado para

Uso comercial direto

Deploy em produção sem refatorações

Usuários finais buscando aplicativo funcional

👥 Público-Alvo

Estudantes de desenvolvimento mobile

Avaliadores acadêmicos

Recrutadores técnicos

Desenvolvedores interessados em arquitetura React Native

📜 Licença

MIT License © 2025
Lucas Mendonça

📬 Contato

📧 Email: plucas.santos.mendonca@gmail.com

🔗 GitHub: https://github.com/PLucasMendonca

Este repositório representa um projeto acadêmico completo, com foco em arquitetura, integração e aprendizado, e não um produto comercial finalizado.