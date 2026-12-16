# TTF API

<div align="center">

*API REST do jogo Turtle Trash Fighter: contas de jogadores, saves em múltiplos slots e configurações na nuvem*

**API em produção:** [https://ttf-api.onrender.com](https://ttf-api.onrender.com)

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.13-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

<p align="center">
  <a href="#sobre"><img src="https://img.shields.io/badge/Sobre-6366f1?style=for-the-badge&logo=book&logoColor=white" /></a>
  <a href="#funcionalidades"><img src="https://img.shields.io/badge/Funcionalidades-8b5cf6?style=for-the-badge&logo=star&logoColor=white" /></a>
  <a href="#tecnologias"><img src="https://img.shields.io/badge/Tecnologias-ec4899?style=for-the-badge&logo=stackshare&logoColor=white" /></a>
  <a href="#instalação"><img src="https://img.shields.io/badge/Instalação-10b981?style=for-the-badge&logo=download&logoColor=white" /></a>
  <a href="#endpoints"><img src="https://img.shields.io/badge/Endpoints-3b82f6?style=for-the-badge&logo=fastapi&logoColor=white" /></a>
  <a href="#segurança"><img src="https://img.shields.io/badge/Segurança-f59e0b?style=for-the-badge&logo=shield&logoColor=white" /></a>
</p>

</div>

---

## Sobre

A *TTF API* é o backend do jogo [Turtle Trash Fighter](https://github.com/pedronjm/Tecnologia-sustentavel-Turtle-trash-fighter). Ela permite que o jogador acesse o mesmo progresso de qualquer dispositivo, autenticado por login e senha.

### Fluxo de funcionamento

```
Jogo (Unity)  →  POST /auth/login  →  API gera o JWT  →  Unity guarda o token
      └──────────  PUT /saves (Authorization: Bearer <token>)  ──────────►  API persiste no PostgreSQL
```

### Responsabilidades

- *Autenticação* de jogadores com JWT
- *Saves na nuvem* em múltiplos slots por jogador
- *Configurações* de volume e teclas remapeadas por conta
- *Avatar* do jogador (upload e download de imagem)
- *Rotas administrativas* para limpeza de saves

---

## Funcionalidades

### Contas

- Cadastro e login com `login` e senha
- Senhas armazenadas com hash BCrypt
- Token JWT com validade de 120 minutos
- Upload e consulta do avatar do jogador
- Usuário administrador criado automaticamente na inicialização

### Saves

- Vários slots de save por usuário
- Personagem escolhido, dificuldade, cena e checkpoint
- Vida atual e máxima, pontuação e número de mortes
- Resíduos coletados por tipo: maçã, vidro, papel, plástico, metal e eletrônicos
- Itens coletados e inimigos derrotados, para não reaparecerem ao carregar o save
- Percentual de conclusão e indicador de tutorial

### Configurações

- Volume geral, música e efeitos sonoros
- Teclas de esquerda, direita, pular, dash, interagir, ataque curto (melee) e ataque longo (ranger)
- Restauração das configurações padrão

---

## Tecnologias

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| [Java](https://openjdk.org/) | 21 | Linguagem |
| [Spring Boot](https://spring.io/projects/spring-boot) | 3.5.13 | Framework web |
| Spring Web | - | API REST |
| Spring Security | - | Autenticação e autorização |
| Spring Data JPA / Hibernate | - | Persistência |
| [JJWT](https://github.com/jwtk/jjwt) | 0.11.5 | Geração e validação de tokens JWT |
| [PostgreSQL](https://www.postgresql.org/) | - | Banco de dados (driver `org.postgresql`) |
| [Lombok](https://projectlombok.org/) | - | Redução de código repetitivo |
| [Maven](https://maven.apache.org/) | 3.9.14 (wrapper) | Build e dependências |

### DevOps e ferramentas

- *Controle de versão:* Git e GitHub
- *Contêiner:* Docker (build em duas etapas com `eclipse-temurin:21`)
- *Hospedagem:* [Render](https://render.com/)
- *Testes manuais:* Insomnia (`insomnia-ttf-api.json`) e REST Client (`ComunicadeTTF.rest`)

---

## Instalação

### Pré-requisitos

- JDK 21
- PostgreSQL
- Git (o Maven não precisa ser instalado, o projeto inclui o `mvnw`)

### 1. Clone o repositório

```bash
git clone https://github.com/pedronjm/ttf-api.git
cd ttf-api
```

### 2. Crie o banco de dados

```bash
psql -U postgres -c "CREATE DATABASE turtle_trash_fighter;"
```

O Hibernate cria e atualiza as tabelas automaticamente (`ddl-auto: update`). O esquema de referência também está em `DatabaseSchema.sql`.

### 3. Configure as variáveis de ambiente

| Variável | Obrigatória | Padrão | Descrição |
|----------|-------------|--------|-----------|
| `DATABASE_URL` | Sim | - | URL JDBC do banco |
| `DATABASE_USERNAME` | Sim | - | Usuário do banco |
| `DATABASE_PASSWORD` | Sim | - | Senha do banco |
| `JWT_SECRET` | Recomendada | valor de desenvolvimento | Chave de assinatura dos tokens |
| `ADMIN_LOGIN` | Não | `admin` | Login do administrador |
| `ADMIN_PASSWORD` | Recomendada | valor de desenvolvimento | Senha do administrador |
| `ADMIN_NAME` | Não | `Administrador` | Nome de exibição do administrador |

> Em produção, defina sempre `JWT_SECRET` e `ADMIN_PASSWORD`. Os valores padrão existem apenas para desenvolvimento.

Linux / macOS:

```bash
export DATABASE_URL=jdbc:postgresql://localhost:5432/turtle_trash_fighter
export DATABASE_USERNAME=postgres
export DATABASE_PASSWORD=sua_senha
export JWT_SECRET=uma-chave-longa-e-aleatoria
```

PowerShell:

```powershell
$env:DATABASE_URL="jdbc:postgresql://localhost:5432/turtle_trash_fighter"
$env:DATABASE_USERNAME="postgres"
$env:DATABASE_PASSWORD="sua_senha"
$env:JWT_SECRET="uma-chave-longa-e-aleatoria"
```

### 4. Inicie a API

```bash
./mvnw spring-boot:run
```

No Windows: `mvnw.cmd spring-boot:run`.

A API estará em `http://localhost:8080`.

### Alternativa com Docker

```bash
docker build -t ttf-api .
docker run -p 8080:8080 \
  -e DATABASE_URL=jdbc:postgresql://host.docker.internal:5432/turtle_trash_fighter \
  -e DATABASE_USERNAME=postgres \
  -e DATABASE_PASSWORD=sua_senha \
  -e JWT_SECRET=uma-chave-longa-e-aleatoria \
  ttf-api
```

No Linux, acrescente `--add-host=host.docker.internal:host-gateway`.

---

## Endpoints

| Ambiente | URL base |
|----------|----------|
| Local | `http://localhost:8080` |
| Produção | `https://ttf-api.onrender.com` |

Rotas protegidas exigem o cabeçalho `Authorization: Bearer <token>`, com o token retornado no login ou no cadastro.

### Autenticação

| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| POST | `/auth/register` | Cadastra um jogador e retorna o token | Não |
| POST | `/auth/login` | Realiza login e retorna o token | Não |
| POST | `/auth/avatar` | Envia o avatar (`multipart/form-data`, campo `file`) | Sim |
| GET | `/auth/avatar` | Retorna a imagem do avatar | Sim |

### Saves

| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| GET | `/saves` | Lista todos os slots do jogador | Sim |
| GET | `/saves/{slotIndex}` | Retorna um slot | Sim |
| PUT | `/saves` | Cria ou atualiza um slot | Sim |
| DELETE | `/saves/{slotIndex}` | Exclui um slot | Sim |

### Configurações

| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| GET | `/settings` | Retorna as configurações (ou as padrão) | Sim |
| PUT | `/settings` | Cria ou atualiza as configurações | Sim |
| DELETE | `/settings` | Restaura as configurações padrão | Sim |

### Administração

| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| GET | `/admin/painel` | Verifica o acesso administrativo | Admin |
| DELETE | `/admin/saves/user/{login}` | Remove todos os saves de um usuário | Admin |
| DELETE | `/admin/saves` | Remove todos os saves | Admin |

### Exemplos

**Cadastro**

```http
POST /auth/register
Content-Type: application/json

{
  "login": "jogador1",
  "password": "senha123",
  "nome": "Jogador Um"
}
```

**Resposta (cadastro e login)**

```json
{
  "accessToken": "eyJhbGciOiJIUzM4NCJ9...",
  "login": "jogador1",
  "nome": "Jogador Um",
  "role": "USER"
}
```

**Salvar um slot**

```http
PUT /saves
Content-Type: application/json
Authorization: Bearer <token>

{
  "slotIndex": 0,
  "slotName": "Save 1",
  "selectedCharacter": "Guerreiro",
  "playTutorial": false,
  "difficulty": "NORMAL",
  "sceneName": "Fase1",
  "checkpointId": "cp_001",
  "checkpoint": 1,
  "collectedIds": ["item_1", "item_2"],
  "deadEnemyIds": ["enemy_1"],
  "completionPercent": 12.5,
  "qttAppleCollected": 0,
  "qttGlassCollected": 0,
  "qttPaperCollected": 0,
  "qttPlasticCollected": 3,
  "qttMetalCollected": 0,
  "qttElectronicsCollected": 0,
  "score": 150,
  "maxHealth": 100,
  "currentHealth": 80,
  "deathCount": 0
}
```

**Salvar configurações**

```http
PUT /settings
Content-Type: application/json
Authorization: Bearer <token>

{
  "keyEsquerda": "A",
  "keyDireita": "D",
  "keyDash": "LeftShift",
  "keyInteragir": "E",
  "keyPular": "Space",
  "keyMelee": "Mouse0",
  "keyRanger": "Mouse1",
  "volumeGeral": 1.0,
  "volumeMusica": 0.8,
  "volumeSfx": 0.8
}
```

---

## Modelo de dados

### `game_users`

Conta do jogador.

| Campo | Descrição |
|-------|-----------|
| `id` | Identificador único |
| `login` | Nome de usuário |
| `password_hash` | Senha com hash BCrypt |
| `nome` | Nome de exibição |
| `role` | Papel do usuário (`USER` ou `ADMIN`) |
| `avatar_data`, `avatar_content_type` | Imagem do avatar e seu tipo |
| `created_at_utc` | Data de criação da conta |

### `game_saves`

Um slot de save, vinculado a um usuário.

| Campo | Descrição |
|-------|-----------|
| `slot_index`, `slot_name` | Identificação do slot |
| `selected_character` | Personagem escolhido |
| `difficulty` | Dificuldade da partida |
| `scene_name`, `checkpoint`, `checkpoint_id` | Cena e último checkpoint |
| `current_health`, `max_health` | Vida atual e máxima |
| `score`, `death_count` | Pontuação e mortes |
| `qtt_*_collected` | Quantidade coletada por tipo de resíduo |
| `collected_ids_json`, `dead_enemy_ids_json` | Itens coletados e inimigos derrotados |
| `play_tutorial` | Se o tutorial deve ser jogado |
| `completion_percent` | Percentual de conclusão |
| `last_saved_at_utc` | Data e hora do último salvamento |

### `game_settings`

Configurações do jogador.

| Campo | Descrição |
|-------|-----------|
| `user_id` | Vínculo com o usuário |
| `volume_geral`, `volume_musica`, `volume_sfx` | Volumes |
| `key_esquerda`, `key_direita`, `key_pular` | Teclas de movimento |
| `key_dash`, `key_interagir`, `key_melee`, `key_ranger` | Teclas de ação |
| `last_saved_at_utc` | Data e hora da última atualização |

---

## Arquitetura

```
┌──────────────────┐   HTTP / REST + JWT   ┌──────────────────────┐   JPA   ┌────────────┐
│   Jogo (Unity)   │ ────────────────────► │   API Spring Boot    │ ──────► │ PostgreSQL │
└──────────────────┘                       └──────────────────────┘         └────────────┘
```

### Estrutura do projeto (`br.cefetmg.comunidadettf`)

```
config/       # Criação do usuário administrador
controller/   # Endpoints REST (auth, saves, settings, admin, home)
dto/          # Objetos de requisição e resposta
model/game/   # Entidades JPA (GameUser, GameSave, GameSettings)
repository/   # Acesso a dados
security/     # Configuração de segurança, filtro e serviço JWT
service/      # Regras de negócio
```

---

## Segurança

- Autenticação stateless por token JWT, validada por filtro a cada requisição
- Senhas armazenadas com hash BCrypt
- Rotas `/admin/**` restritas ao papel `ADMIN`
- Cada jogador acessa apenas os próprios saves e configurações
- CORS configurado para as requisições do jogo
- Credenciais do banco, chave JWT e senha do administrador fornecidas por variáveis de ambiente

---

## Testes

```bash
./mvnw test
```

Para testar manualmente as rotas, importe `insomnia-ttf-api.json` no Insomnia ou use o arquivo `src/main/resources/restClient/ComunicadeTTF.rest`. O teste de integração entre jogo e API fica no repositório do [jogo](https://github.com/pedronjm/Tecnologia-sustentavel-Turtle-trash-fighter) (`test_integration.py`).

---

## Projetos relacionados

- 🎮 [Turtle Trash Fighter (jogo em Unity)](https://github.com/pedronjm/Tecnologia-sustentavel-Turtle-trash-fighter)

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
- Requisição enviada e resposta recebida
- Comportamento esperado e atual
- Ambiente (local ou produção)

---

## Autores

- *Gabriel Dutra* - Desenvolvimento - [@gdutraa](https://github.com/gdutraa)
- *Pedro Nicolini* - Desenvolvimento - [@pedronjm](https://github.com/pedronjm)

Projeto acadêmico do curso de Desenvolvimento de Sistemas do *CEFET-MG, campus Timóteo*.

---

<div align="center">
<a href="#ttf-api"><img src="https://img.shields.io/badge/⬆️_Voltar_ao_Topo-6366f1?style=for-the-badge" /></a>
</div>
