# Padrao Arquitetural do Projeto

Este documento descreve o padrao arquitetural, o fluxo de execucao e as convencoes de codigo utilizadas neste projeto. O objetivo é servir como referencia para que outros projetos sigam exatamente a mesma estrutura.

---

## Arquitetura: Service Layer Architecture (Camadas com Servicos)

O projeto segue uma arquitetura em **camadas com Service Layer**, composta por:

| Camada               | Diretorio/Arquivo | Responsabilidade                                |
| -------------------- | ----------------- | ----------------------------------------------- |
| **Entry Point**      | `app.py`          | Ponto de entrada (Lambda handler), registro de rotas |
| **Routes (Controllers)** | `routes/`     | Recebem requisicoes HTTP, validam entrada, delegam para services |
| **Services**         | `services/`       | Toda a logica de negocio                        |
| **Schemas**          | `schemas/`        | Validacao de entrada e serializacao de saida (contratos da API) |
| **Models**           | `models/`         | Entidades do banco de dados (ORM)               |
| **Utils**            | `utils/`          | Funcoes transversais (auth, exceptions, serialization) |
| **Config**           | `config.py`       | Configuracoes e segredos                        |
| **Database**         | `database.py`     | Engine, sessao e ciclo de vida da conexao       |

### Por que nao e MVC/MVCS puro?

- **Nao ha Views**: Nao existem templates ou camada de apresentacao — a API retorna JSON diretamente.
- **Routes = Controllers**: Os arquivos em `routes/` atuam como controllers finos — recebem a requisicao, extraem dados, delegam ao service e retornam a resposta.
- **Services = Logica de negocio**: Toda regra de negocio, queries ao banco e validacoes de dominio ficam nos services.
- **Schemas = Contratos**: Pydantic schemas definem o que entra e o que sai da API, desacoplando o ORM da interface HTTP.

---

## Estrutura de Diretorios

```
src/
├── __init__.py                    # Vazio — marca src como pacote Python
├── app.py                         # Entry point: Lambda handler + registro de routers
├── config.py                      # Classe Config: le variaveis de ambiente / SSM
├── database.py                    # Engine SQLAlchemy, SessionLocal, context manager get_db()
│
├── models/                        # Camada de dados (ORM)
│   ├── __init__.py                # Exporta: Base, Usuario, Tarefa, StatusTarefa
│   ├── base.py                    # DeclarativeBase do SQLAlchemy
│   ├── usuario.py                 # Entidade Usuario
│   └── tarefa.py                  # Entidade Tarefa + Enum StatusTarefa
│
├── schemas/                       # Camada de validacao e serializacao
│   ├── __init__.py                # Exporta todos os schemas
│   ├── usuario.py                 # UsuarioCreate, UsuarioLogin, UsuarioResponse
│   └── tarefa.py                  # TarefaCreate, TarefaUpdate, TarefaResponse
│
├── services/                      # Camada de logica de negocio
│   ├── __init__.py                # Exporta: UsuarioService, TarefaService
│   ├── usuario_service.py         # Operacoes de usuario (criar, autenticar, buscar)
│   └── tarefa_service.py          # Operacoes de tarefa (CRUD + autorizacao)
│
├── routes/                        # Camada de rotas (controllers)
│   ├── __init__.py                # Exporta todos os routers
│   ├── health.py                  # GET / e GET /health
│   ├── usuario_routes.py          # POST /usuarios, POST /login, GET /usuarios/me
│   └── tarefa_routes.py           # CRUD /tarefas
│
└── utils/                         # Utilitarios transversais
    ├── __init__.py                # Exporta funcoes de auth + exceptions
    ├── auth.py                    # JWT, hash de senha, extracao de usuario
    ├── exceptions.py              # Hierarquia de exceptions customizadas
    └── json_serializer.py         # Serializador JSON customizado
```

---

## Papel de Cada Camada em Detalhe

### 1. Entry Point (`app.py`)

O `app.py` e o ponto de entrada da aplicacao. Ele:

- Instancia o resolver HTTP (ex: `APIGatewayHttpResolver`)
- Registra todos os routers com `app.include_router()`
- Define a funcao `lambda_handler(event, context)` que resolve as requisicoes
- Aplica decorators de observabilidade (logger, tracer)
- Contem um handler global de excecoes nao tratadas

**Regra**: O `app.py` nao contem logica de negocio — apenas orquestra.

### 2. Models (`models/`)

Representam as **entidades do banco de dados** usando SQLAlchemy 2.0+ com type hints.

**Estrutura de um model**:
- Herda de `Base` (DeclarativeBase)
- Define `__tablename__`
- Usa `Mapped[tipo]` com `mapped_column()` para cada campo
- Campos UUID como primary key (gerados automaticamente)
- Timestamps automaticos (`data_criacao`, `data_atualizacao`) com `server_default` e `onupdate`
- Relacionamentos via `relationship()` com `back_populates`

**Enums**: Definidos como classes Python `Enum` no mesmo arquivo do model que os utiliza (ex: `StatusTarefa` em `tarefa.py`).

**`base.py`**: Contem apenas a classe `Base(DeclarativeBase)` — todos os models herdam dela.

### 3. Schemas (`schemas/`)

Usam **Pydantic v2** para validacao de entrada e formatacao de saida. Desacoplam o contrato da API dos models ORM.

**Convencao de nomes por schema**:
- `{Entidade}Base` — campos comuns compartilhados
- `{Entidade}Create` — campos para criacao (herda de Base, adiciona campos obrigatorios)
- `{Entidade}Update` — campos para atualizacao (todos opcionais)
- `{Entidade}Login` — campos para autenticacao (quando aplicavel)
- `{Entidade}Response` — formato de resposta da API (inclui id, timestamps)

**Configuracoes obrigatorias em cada schema de Response**:
```python
model_config = ConfigDict(from_attributes=True)
```
Isso permite converter objetos ORM diretamente para Pydantic.

**Validacoes customizadas**: Usam `@field_validator("campo")` para regras especificas (ex: forca de senha).

### 4. Services (`services/`)

Contem **toda a logica de negocio**. Cada entidade principal tem seu proprio service.

**Padrao**:
- Classe com **metodos estaticos** (stateless)
- Recebe a sessao do banco (`db: Session`) como primeiro parametro
- Recebe dados ja validados (Pydantic schemas) como parametro
- Lanca **exceptions customizadas** do dominio (nao retorna codigos HTTP)
- Faz queries ao banco diretamente (nao ha camada repository separada)

**Exemplo de responsabilidades**:
- Verificar unicidade antes de criar
- Hash de senha antes de salvar
- Verificar propriedade/autorizacao antes de alterar/deletar
- Gerar tokens JWT apos autenticacao
- Logica de transicao de estados (ex: marcar data_conclusao ao concluir)

**Regra**: Services nunca acessam headers HTTP, nunca retornam HTTP status codes — isso e responsabilidade das routes.

### 5. Routes (`routes/`)

Atuam como **controllers finos**. Cada arquivo define um `Router()`.

**Fluxo padrao de uma rota protegida**:
1. Extrair header `Authorization` da requisicao
2. Chamar `get_current_user_id(auth_header)` para validar JWT e obter o `user_id`
3. Parsear o body JSON e validar com o schema Pydantic correspondente
4. Abrir sessao com `with get_db() as db:`
5. Chamar o metodo do service correspondente
6. Retornar resposta formatada com status code HTTP
7. Capturar exceptions customizadas e converter para respostas HTTP

**Convencao de nomes**:
- Arquivo: `{entidade}_routes.py`
- Variavel do router: `{entidade}_router` (ou `health_router` para utilitarios)
- Decorators: `@router.get("/path")`, `@router.post("/path")`, etc.

**Regra**: Routes nao contem logica de negocio — apenas orquestram chamadas ao service e tratam HTTP.

### 6. Utils (`utils/`)

Funcoes transversais usadas em multiplas camadas.

**`auth.py`** — Autenticacao e autorizacao:
- `hash_password(senha)` — hash com bcrypt
- `verify_password(senha, hash)` — verificacao bcrypt
- `create_access_token(payload)` — gera JWT com expiracao
- `decode_access_token(token)` — decodifica e valida JWT
- `get_current_user_id(auth_header)` — extrai Bearer token, decodifica, retorna user_id

**`exceptions.py`** — Hierarquia de exceptions:
```
AppException (base: message + status_code)
├── UnauthorizedException (401)
├── ForbiddenException (403)
├── NotFoundException (404)
├── ConflictException (409)
└── ValidationException (422)
```
Os services lancam essas exceptions; as routes capturam e convertem para respostas HTTP.

**`json_serializer.py`** — Serializador customizado:
- Converte tipos nao-nativos do JSON: `datetime` → ISO string, `UUID` → string, `Enum` → `.value`, `Decimal` → float, Pydantic models → `model_dump()`
- Usado como serializador padrao no resolver HTTP

### 7. Config (`config.py`)

Classe `Config` que centraliza toda configuracao:
- Le variaveis de ambiente que apontam para AWS SSM Parameter Store
- Properties com `@lru_cache` para evitar chamadas repetidas ao SSM
- Instanciada como singleton: `config = Config()` no final do arquivo
- Importada como `from src.config import config`

### 8. Database (`database.py`)

Gerencia o ciclo de vida da conexao com o banco:
- `engine`: SQLAlchemy engine com connection pooling configurado para Lambda
- `SessionLocal`: Factory de sessoes (autocommit=False, autoflush=False)
- `get_db()`: **Context manager** que fornece uma sessao, faz commit no sucesso e rollback em caso de erro
- `init_db()`: Cria todas as tabelas (chamada na inicializacao)

---

## Padrao dos `__init__.py`

Todos os `__init__.py` seguem o mesmo padrao:

1. **Importam** os simbolos publicos do modulo
2. **Declaram `__all__`** — lista explicita do que e exportado
3. **Nao contem logica** — apenas imports e `__all__`

### Por que usar `__all__`?

- Define explicitamente a interface publica do pacote
- Controla o que `from pacote import *` exporta
- Serve como documentacao viva do que o modulo disponibiliza
- Evita vazamento de imports internos

### Exemplo padrao:

```python
from .usuario import Usuario
from .tarefa import Tarefa, StatusTarefa
from .base import Base

__all__ = [
    "Base",
    "Usuario",
    "Tarefa",
    "StatusTarefa",
]
```

### `__init__.py` por diretorio:

| Diretorio   | Exporta                                                                 |
| ----------- | ----------------------------------------------------------------------- |
| `src/`      | Vazio (apenas marca como pacote)                                        |
| `models/`   | `Base`, `Usuario`, `Tarefa`, `StatusTarefa`                             |
| `schemas/`  | Todos os schemas: `UsuarioCreate`, `UsuarioLogin`, `UsuarioResponse`, `TarefaCreate`, `TarefaUpdate`, `TarefaResponse` |
| `services/` | `UsuarioService`, `TarefaService`                                       |
| `routes/`   | `health_router`, `usuario_router`, `tarefa_router`                      |
| `utils/`    | Funcoes de auth + classes de exception                                  |

---

## Fluxo Completo de uma Requisicao

```
Requisicao HTTP
       │
       ▼
   app.py (lambda_handler)
       │
       ▼
   APIGatewayHttpResolver.resolve()
       │  (match de metodo + path)
       ▼
   routes/{entidade}_routes.py
       │
       ├─ 1. Extrair Authorization header
       ├─ 2. get_current_user_id() → valida JWT → retorna user_id
       ├─ 3. Parsear body → validar com Schema Pydantic
       ├─ 4. with get_db() as db:
       │        │
       │        ▼
       │     services/{entidade}_service.py
       │        │
       │        ├─ Executa logica de negocio
       │        ├─ Faz queries no banco via db (Session)
       │        ├─ Lanca AppException se houver erro de dominio
       │        │
       │        ▼
       │     Retorna objeto ORM ou dados
       │
       ├─ 5. Converter para Response schema (Pydantic)
       ├─ 6. Retornar JSON + status code
       │
       ▼
   json_serializer (serializa datetime, UUID, Enum, etc.)
       │
       ▼
   Resposta HTTP
```

---

## Convencoes de Nomenclatura

### Arquivos

| Tipo     | Padrao                     | Exemplo              |
| -------- | -------------------------- | -------------------- |
| Model    | `{entidade}.py`            | `usuario.py`         |
| Schema   | `{entidade}.py`            | `usuario.py`         |
| Service  | `{entidade}_service.py`    | `usuario_service.py` |
| Route    | `{entidade}_routes.py`     | `usuario_routes.py`  |
| Util     | `{funcionalidade}.py`      | `auth.py`            |

### Classes

| Tipo      | Padrao                          | Exemplo              |
| --------- | ------------------------------- | -------------------- |
| Model     | `PascalCase`                    | `Usuario`, `Tarefa`  |
| Enum      | `PascalCase`                    | `StatusTarefa`       |
| Service   | `PascalCase` + `Service`        | `UsuarioService`     |
| Schema    | `PascalCase` + sufixo de acao   | `TarefaCreate`, `TarefaResponse` |
| Exception | `PascalCase` + `Exception`      | `NotFoundException`  |

### Funcoes e Metodos

- Sempre `snake_case`
- Exemplos: `create_usuario()`, `hash_password()`, `get_current_user_id()`

### Variaveis

- `snake_case` para variaveis locais e parametros
- `UPPER_CASE` para constantes (ex: `JWT_ALGORITHM`, `JWT_EXPIRATION_HOURS`)

### Campos do Banco (colunas)

- `snake_case` em portugues: `nome`, `email`, `senha_hash`, `criado_por`, `data_criacao`

---

## Padroes de Design Utilizados

### 1. Service Layer Pattern
Toda logica de negocio encapsulada em classes de servico com metodos estaticos.

### 2. Context Manager para Database
```python
with get_db() as db:
    # sessao automaticamente comitada ou revertida
```

### 3. Hierarquia de Exceptions de Dominio
Services lancam exceptions semanticas; routes convertem para HTTP.

### 4. Schema como Contrato (DTO Pattern)
Pydantic schemas separam a API dos models ORM. Entrada e saida tem schemas distintos.

### 5. Singleton para Configuracao
Uma instancia global de `Config` com caching de propriedades.

### 6. Stateless Services
Metodos estaticos sem estado — recebem tudo via parametro.

### 7. Observabilidade via Decorators
Logger e tracer aplicados via decorators nos handlers.

---

## Regras para Seguir este Padrao

1. **Novas entidades**: Criar model, schema(s), service e route — um arquivo por entidade em cada camada.
2. **Logica de negocio**: Sempre no service, nunca na route.
3. **Validacao de entrada**: Sempre via Pydantic schema, nunca manual na route.
4. **Acesso ao banco**: Sempre via `get_db()` context manager, sempre passando `db` ao service.
5. **Erros de dominio**: Sempre lancar exceptions customizadas de `utils/exceptions.py`.
6. **Exports**: Sempre atualizar `__init__.py` com imports e `__all__` ao criar novos modulos.
7. **Autenticacao**: Rotas protegidas sempre chamam `get_current_user_id()` no inicio.
8. **Serializacao**: Usar `{Entidade}Response` para formatar toda saida da API.
9. **Nomes**: Seguir as convencoes de nomenclatura descritas acima.
10. **`__init__.py`**: Nunca colocar logica — apenas imports e `__all__`.
