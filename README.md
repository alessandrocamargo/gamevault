## 🐳 Executando com Docker

O GameVault possui um ambiente de desenvolvimento containerizado com Docker Compose, permitindo executar o frontend e o backend de forma integrada.

### Pré-requisitos

- Git
- Docker
- Docker Compose v2
- Chave de acesso à API RAWG

### Configuração do ambiente

Na raiz do projeto, crie o arquivo de variáveis de ambiente a partir do modelo disponibilizado:

```bash
cp backend/.env.example backend/.env
```

Edite o arquivo `backend/.env` e informe sua chave da API RAWG:

```env
RAWG_API_KEY=sua_chave_aqui
```

### Iniciando a aplicação

```bash
docker compose up --build
```

### Endereços da aplicação

| Serviço      | Endereço                        |
| ------------ | ------------------------------- |
| Frontend     | http://localhost:5173           |
| Backend      | http://localhost:3000           |
| API de jogos | http://localhost:3000/api/games |

### Ambiente de desenvolvimento

O ambiente possui suporte à atualização automática do código:

- Frontend: Hot Module Replacement (HMR) com Vite.
- Backend: reinicialização automática com Node.js Watch Mode.
- Comunicação entre serviços através da rede interna do Docker.

Não é necessário instalar o Node.js ou as dependências diretamente na máquina.

Caso sejam adicionadas ou atualizadas dependências, reconstrua as imagens:

```bash
docker compose up --build
```

### Encerrando a aplicação

```bash
docker compose down
```

### Segurança

O arquivo `.env` não deve ser versionado, pois contém credenciais privadas de acesso à API RAWG.
