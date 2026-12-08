# SAEPVision 📷

Galeria de fotos onde fotógrafos publicam imagens e usuários curtem.

Este projeto nasceu como uma atividade escolar do curso Técnico em Informática
para Internet (SENAI), na Avaliação Prática de Desempenho dos Estudantes (SAEP).
Hoje utilizo o projeto como parte do meu portfólio profissional, para demonstrar
minhas habilidades em desenvolvimento web.

## Tecnologias

- Node.js + Express
- MySQL (mysql2)
- HTML, CSS e JavaScript puro

## Funcionalidades

- Login e logout
- Galeria com todas as fotos e busca por fotógrafo (`@fotografo1`)
- Curtir / descurtir fotos
- Fotógrafo pode cadastrar e excluir suas próprias fotos
- Perfil com total de publicações e curtidas

## Como rodar

1. Rode o `schema.sql` no MySQL Workbench (cria o banco `saepvision` com dados de teste).
2. Instale as dependências:
   ```bash
   npm install
   ```
3. Inicie o servidor:
   ```bash
   npm start
   ```
4. Acesse http://localhost:3000

> A conexão com o banco fica no `server.js` (padrão: `localhost`, usuário `root`, senha `1234`).
> Dá pra trocar pelas variáveis `DB_HOST`, `DB_USER`, `DB_PASS` e `DB_NAME`.

## Logins de teste

| Tipo      | E-mail               | Senha  |
|-----------|----------------------|--------|
| Fotógrafo | fotografo1@email.com | 123456 |
| Usuário   | usuario1@gmail.com   | 123456 |

## Estrutura

```
server.js        → servidor e rotas da API
schema.sql       → banco de dados
public/
  index.html     → página
  css/style.css  → estilos
  js/app.js      → lógica do front
```
