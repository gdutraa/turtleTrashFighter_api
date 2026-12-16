# TTF API

<div align="center">

*API REST do jogo Turtle Trash Fighter: autenticação, saves e ranking dos jogadores*

[![[Linguagem]](https://img.shields.io/badge/[Linguagem]-[versão]-3b82f6)]([link])
[![[Framework]](https://img.shields.io/badge/[Framework]-[versão]-6DB33F)]([link])
[![[Banco]](https://img.shields.io/badge/[Banco]-4169E1)]([link])

<p align="center">
  <a href="#sobre"><img src="https://img.shields.io/badge/Sobre-6366f1?style=for-the-badge&logo=book&logoColor=white" /></a>
  <a href="#tecnologias"><img src="https://img.shields.io/badge/Tecnologias-ec4899?style=for-the-badge&logo=stackshare&logoColor=white" /></a>
  <a href="#instalação"><img src="https://img.shields.io/badge/Instalação-10b981?style=for-the-badge&logo=download&logoColor=white" /></a>
  <a href="#endpoints"><img src="https://img.shields.io/badge/Endpoints-3b82f6?style=for-the-badge&logo=fastapi&logoColor=white" /></a>
  <a href="#segurança"><img src="https://img.shields.io/badge/Segurança-f59e0b?style=for-the-badge&logo=shield&logoColor=white" /></a>
</p>

</div>

---

## Sobre

A *TTF API* é o backend do jogo [Turtle Trash Fighter](https://github.com/pedronjm/Tecnologia-sustentavel-Turtle-trash-fighter). Ela é responsável por [cadastro e login de jogadores, armazenamento de saves e pontuações e ranking global].

### Responsabilidades

- *Autenticação* dos jogadores
- *Persistência* do progresso do jogo
- *Ranking* com as melhores pontuações

---

## Tecnologias

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| [Linguagem] | [versão] | Linguagem principal |
| [Framework] | [versão] | Framework web |
| [Banco de dados] | [versão] | Persistência |
| [Biblioteca de auth] | - | Autenticação |
| [Swagger/OpenAPI, se houver] | - | Documentação |

### DevOps e ferramentas

- *Controle de versão:* Git e GitHub
- *Gerenciador de dependências:* [npm / pip / Maven]
- *Contêiner:* [Docker, se houver]
- *Hospedagem:* [Render / Railway / outro]

---

## Instalação

### Pré-requisitos

- [Linguagem e versão]
- [Banco de dados]
- [Outras ferramentas]

### 1. Clone o repositório

```bash
git clone https://github.com/pedronjm/ttf-api.git
cd ttf-api
```

### 2. Instale as dependências

```bash
[npm install | pip install -r requirements.txt | mvn install]
```

### 3. Configure as variáveis de ambiente

| Variável | Obrigatória | Padrão | Descrição |
|----------|-------------|--------|-----------|
| `PORT` | Não | `[porta]` | Porta do servidor |
| `DATABASE_URL` | Sim | - | Conexão com o banco |
| `[JWT_SECRET]` | Sim | - | Chave de assinatura dos tokens |

### 4. Inicie a API

```bash
[npm start | python main.py | mvn spring-boot:run]
```

A API estará em `http://localhost:[porta]`.

---

## Endpoints

| Ambiente | URL base |
|----------|----------|
| Local | `http://localhost:[porta]` |
| Produção | `[URL hospedada]` |

A documentação interativa fica em `[/docs | /swagger-ui.html]`.

### Autenticação

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/[auth/register]` | Cadastra um jogador |
| POST | `/[auth/login]` | Realiza login |

### Saves

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/[saves]` | Lista os saves do jogador |
| POST | `/[saves]` | Cria ou atualiza um save |
| DELETE | `/[saves/{id}]` | Exclui um save |

### Ranking

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/[ranking]` | Lista as melhores pontuações |
| POST | `/[ranking]` | Registra uma pontuação |

### Exemplo de requisição

```http
POST /[auth/login]
Content-Type: application/json

{
  "[campo]": "[valor]",
  "[campo]": "[valor]"
}
```

Resposta:

```json
{
  "token": "...",
  "[campo]": "..."
}
```

---

## Arquitetura

```
┌──────────────────┐      HTTP / REST      ┌──────────────────┐         ┌──────────────┐
│   Jogo (Unity)   │ ────────────────────► │     ttf-api      │ ──────► │ [Banco]      │
└──────────────────┘                       └──────────────────┘         └──────────────┘
```

### Estrutura do projeto

```
[src/]
├── [routes/]       # Endpoints
├── [models/]       # Entidades
├── [services/]     # Regras de negócio
└── [config/]       # Configurações
```

---

## Segurança

- [Autenticação por token]
- [Senhas armazenadas com hash]
- [Validação de entrada]
- [CORS configurado]
- Credenciais fornecidas por variáveis de ambiente

---

## Testes

O teste de integração entre jogo e API fica no repositório do [jogo](https://github.com/pedronjm/Tecnologia-sustentavel-Turtle-trash-fighter) (`test_integration.py`).

```bash
[comando de testes da API, se houver]
```

---

## Projetos relacionados

- 🎮 [Turtle Trash Fighter (jogo)](https://github.com/pedronjm/Tecnologia-sustentavel-Turtle-trash-fighter)

---

## Contribuindo

1. Faça um *fork* do projeto
2. Crie uma *branch* (`git checkout -b feature/MinhaFeature`)
3. Faça o *commit* (`git commit -m 'Adiciona MinhaFeature'`)
4. Envie a branch (`git push origin feature/MinhaFeature`)
5. Abra um *Pull Request*

---

## Reportar Bugs

Abra uma [issue](https://github.com/pedronjm/ttf-api/issues) com:

- Descrição do problema
- Passos para reproduzir
- Comportamento esperado e atual
- Requisição enviada e resposta recebida

---

## Autores

- *Pedro* - Desenvolvimento - [@pedronjm](https://github.com/pedronjm)
- *[Nome]* - [Função]

---

<div align="center">
<a href="#ttf-api"><img src="https://img.shields.io/badge/⬆️_Voltar_ao_Topo-6366f1?style=for-the-badge" /></a>
</div>
