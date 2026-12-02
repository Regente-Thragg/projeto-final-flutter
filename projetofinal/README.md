# Projeto Final - Flutter

Aplicação desenvolvida em **Flutter** para a disciplina de **Programação para Dispositivos Móveis**, com suporte para execução Web/Mobile, integração com banco de dados **Supabase** e painel administrativo para gerenciamento de filmes.

## Estrutura do Projeto

```text
projeto-final-flutter/
└── projetofinal/
    ├── lib/
    │   ├── models/
    │   │   └── filme.dart          # Modelo de dados dos filmes
    │   ├── admin.dart              # Tela administrativa (CRUD de filmes)
    │   ├── main.dart               # Tela principal / timeline de filmes
    │   └── supabase_config.dart    # Configuração de conexão com o Supabase
    ├── pubspec.yaml                # Dependências e configurações do Flutter
    ├── README.md                   # Documentação geral do repositório
    └── RELATORIO.md                # Relatório de desenvolvimento e histórico de commits