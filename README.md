# Learning Roadmap Manager - Frontend

Interface web (SPA) do sistema Learning Roadmap Manager, desenvolvida em HTML, CSS e JavaScript puros. Permite ao usuário criar e gerenciar roadmaps de aprendizado de forma visual e interativa, com estética estilo cyberpunk.

Este projeto é o **frontend** do sistema, entregue como MVP da primeira fase da pós-graduação em Engenharia de Software.

## Design

Interface inspirada em estética **cyberpunk**, com paleta de cores em preto e roxo neon (#b967ff), focada em uma experiência limpa e moderna.

## Tecnologias

- **HTML5**
- **CSS3** (com Grid e Flexbox nativos, sem frameworks)
- **JavaScript** (vanilla, sem frameworks SPA)
- **Fetch API** para comunicação com o backend

## Estrutura do projeto

```
roadmap-manager-frontend/
└── index.html   # Single Page Application completa
```

Toda a aplicação está contida em um único arquivo `index.html` — HTML, CSS e JavaScript integrados.

## Instalação e execução

### Pré-requisito

O **backend precisa estar rodando** antes de abrir o frontend. Instruções no repositório:  
`https://github.com/SEU_USUARIO/roadmap-manager-api`

### Passos

1. Clone o repositório:
```bash
git clone https://github.com/SEU_USUARIO/roadmap-manager-frontend.git
cd roadmap-manager-frontend
```

2. Abra o arquivo `index.html` **diretamente no navegador**:
- Clique duas vezes no arquivo, ou
- Arraste o arquivo para uma janela do Chrome, Firefox ou Edge

Não é necessário servidor local nem extensões.

## Funcionalidades

### Tela 1 — Meus Roadmaps
- Lista todos os roadmaps cadastrados em cards
- Mostra a barra de progresso geral de cada roadmap (média dos tópicos)
- Botões para ver tópicos ou deletar

### Tela 2 — Novo Roadmap
- Formulário para criar um novo roadmap com nome e descrição

### Tela 3 — Tópicos
- Lista os tópicos de um roadmap específico
- Cada tópico contém:
  - Status (to learn / in progress / done) atualizado automaticamente
  - Barra de progresso calculada com base nos subtópicos concluídos
  - Checklist de subtópicos com checkbox interativo
  - Campo para adicionar comentário pessoal
  - Botão para deletar o tópico

## Integração com a API

O frontend consome todas as rotas da API do backend (`http://127.0.0.1:5000`):

- Cria, lista e deleta roadmaps
- Cria, lista e deleta tópicos
- Atualiza status e comentários dos tópicos
- Cria, marca, desmarca e deleta subtópicos
- Recalcula progresso automaticamente ao interagir com subtópicos

## Autor

Guilherme Botin Moraes — Pós-Graduação em Engenharia de Software