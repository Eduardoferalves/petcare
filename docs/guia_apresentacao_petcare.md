# 🐾 Relatório Técnico Completo e Guia de Apresentação — API REST PetCare (PHP)

Este documento reúne **tudo o que você precisa dominar para apresentar a API PetCare hoje**, com base no código atualizado do repositório (`commit 58192c9`) e na especificação oficial do professor ([Trabalho1_PHP_PetCare.docx](file:///C:/xampp/htdocs/petcare/Trabalho1_PHP_PetCare.docx)).

> [!TIP]
> **Onde está o maior peso da nota (25%)?**  
> O critério **Segurança com token** vale **25% da nota da A3** — e o enunciado alerta explicitamente: *"SQL montado colando valores do cliente zera o critério de segurança, mesmo que o token funcione."* Por isso, a Seção 3 deste guia disseca cada arquivo, classe, método e linha SQL ligada à autenticação e proteção contra SQL Injection.

---

## 1. Visão Geral do Projeto e Alinhamento com a Especificação

A **PetCare API** é uma API RESTful desenvolvida em **PHP 8.2+ puro (sem frameworks)**, estruturada em **Programação Orientada a Objetos (POO)**, com persistência em **MySQL/MariaDB (`InnoDB`) via PDO** e **autenticação stateful via Bearer Token**.

* **Domínio:** Gestão de **Tutores** (donos) e **Pets** (pacientes) de uma clínica veterinária.
* **Política de Acesso:**
  * **Leitura pública (`GET`):** qualquer pessoa (site/recepção) pode consultar tutores, pets, pets por tutor e filtrar pets por espécie.
  * **Escrita protegida (`POST`, `PUT`, `DELETE` e `POST /logout`):** exige funcionário autenticado enviando `Authorization: Bearer <token>`.
* **Reaproveitamento no Trabalho 2 (FastAPI):** o banco [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql) concentra chaves, unicidades e regras de integridade diretamente no MySQL `InnoDB`, e todas as respostas de erro já seguem o formato padrão do FastAPI: `{"detail": "..."}` ou `{"detail": ["erro 1", "erro 2"]}`.

### Mapa de Critérios da Avaliação (Nota A3)

| Critério da Especificação | Peso | Como o projeto atende | Onde mostrar na apresentação |
| :--- | :---: | :--- | :--- |
| **Banco de dados** | **15%** | Script idempotente (`DROP`/`CREATE`), 4 tabelas, `PK`, `FK`, `UNIQUE`, `NOT NULL`, `INDEX`, 6 tutores, 10 pets, 2 usuários com Bcrypt. | [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql) e [`MER.md`](file:///C:/xampp/htdocs/petcare/docs/MER.md) |
| **CRUD de tutores** | **15%** | Todas as 6 rotas (`GET`, `GET /{id}`, `GET /{id}/pets`, `POST`, `PUT`, `DELETE`) com status `200`, `201`, `204`, `404`, `409`, `422`. | [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L68-L146), [`TutorRepositorio.php`](file:///C:/xampp/htdocs/petcare/src/TutorRepositorio.php) |
| **CRUD de pets** | **20%** | Todas as 5 rotas, `INNER JOIN` trazendo `tutor_nome`, filtro `?especie=` validado (`422` se inválido). | [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L152-L227), [`PetRepositorio.php`](file:///C:/xampp/htdocs/petcare/src/PetRepositorio.php) |
| **Segurança com token** | **25%** | Bcrypt (`password_hash`/`password_verify`), proteção anti-timing attack, token CSPRNG 64 hex (`random_bytes(32)`), validade de 2h no SGBD, `exigirToken()` único, `logout` com revogação real, `.htaccess` + 100% *Prepared Statements* reais. | [`AutenticacaoServico.php`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php), [`.htaccess`](file:///C:/xampp/htdocs/petcare/.htaccess) |
| **Validação e erros** | **15%** | Acumula todos os erros em `422`, trata duplicidade/FK em `409`, inexistente em `404`, JSON malformado/não-objeto em `400`, boundary global evitando vazamento de stack trace (`500`). | [`ApiException.php`](file:///C:/xampp/htdocs/petcare/src/ApiException.php), [`Http.php`](file:///C:/xampp/htdocs/petcare/src/Http.php), [`Tutor.php`](file:///C:/xampp/htdocs/petcare/src/Tutor.php), [`Pet.php`](file:///C:/xampp/htdocs/petcare/src/Pet.php) |
| **Organização** | **10%** | Arquitetura POO limpa (1 classe/interface por arquivo em `src/`), `README.md` completo, `docs/MER.md` formal e 48 cenários prontos em `requisicoes.http`. | [`README.md`](file:///C:/xampp/htdocs/petcare/README.md), [`requisicoes.http`](file:///C:/xampp/htdocs/petcare/requisicoes.http) |

---

## 2. Como o Projeto Funciona por Dentro (Arquitetura e Fluxo)

### 2.1. Fluxo Completo de uma Requisição HTTP

Toda requisição chega ao Apache do XAMPP e percorre um pipeline bem definido, com separação clara entre **roteamento**, **segurança**, **domínio/validação**, **persistência** e **tratamento de erros**:

```mermaid
flowchart TD
    A["Cliente HTTP (Thunder Client / REST Client)"] --> B["Apache + .htaccess"]
    B -->|"Repassa Authorization e redireciona URL"| C["index.php (Front Controller)"]
    C --> D["Registra set_exception_handler global"]
    D --> E["BancoDados::conectar() -> PDO"]
    E --> F{"Rota protegida?"}
    F -->|"Sim (POST/PUT/DELETE)"| G["AutenticacaoServico::exigirToken()"]
    G -->|"Sem header / Inválido / Expirado"| ERR["throw ApiException (401)"]
    G -->|"Token válido no MySQL"| H["Http::lerCorpoJson() (se POST/PUT)"]
    F -->|"Não (GET ou POST /login)"| H2["Executa rota pública ou /login"]
    H -->|"JSON inválido ou > 1MB"| ERR400["throw ApiException (400)"]
    H --> I["Entidade::criarDeRequisicao() + Http::validarOuResponderErro()"]
    I -->|"Lista de erros não vazia"| ERR422["throw ApiException (422)"]
    I --> J["TutorRepositorio / PetRepositorio (PDO Prepared Statements)"]
    J -->|"Erro MySQL 1062 / 1451 / 1452 ou rowCount 0"| ERRDB["throw ApiException (409 / 422 / 404)"]
    J --> K["Http::responder(dados, status)"]
    H2 --> K
    ERR --> EX["set_exception_handler em index.php"]
    ERR400 --> EX
    ERR422 --> EX
    ERRDB --> EX
    EX --> K
    K --> L["Resposta JSON + Headers de Segurança"]
```

### 2.2. Inventário Completo de Arquivos, Classes e Responsabilidades

#### Raiz e Infraestrutura Web / Banco

| Arquivo | Papel no Projeto | Pontos-Chave para Explicar |
| :--- | :--- | :--- |
| [`.htaccess`](file:///C:/xampp/htdocs/petcare/.htaccess) | Configuração do Apache | `Options -Indexes` (bloqueia listagem de pastas), UTF-8 padrão, bloqueio do diretório `.git` (`[F,L]`), **repasse do header `Authorization`** (linha 10) e redirecionamento de todas as rotas inexistentes como arquivo físico para [`index.php`](file:///C:/xampp/htdocs/petcare/index.php) (`[QSA,L]`). |
| [`index.php`](file:///C:/xampp/htdocs/petcare/index.php) | Front Controller e Roteador | Define timezone `America/Sao_Paulo` (L3), configura `set_exception_handler` global (L17-23), instancia `Http`, `BancoDados`, `AutenticacaoServico`, `TutorRepositorio` e `PetRepositorio` (L16-30), normaliza `$base` e `$caminho` (L33-45), despacha as 13 rotas via `if` + `preg_match` e tem fallback `404` na L233. |
| [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql) | Schema físico + Seeds | Idempotente (`DROP DATABASE IF EXISTS petcare`). Cria 4 tabelas `InnoDB` (`utf8mb4`): `tutores`, `pets` (`ON DELETE RESTRICT`), `usuarios`, `tokens` (`ON DELETE CASCADE`, `CHAR(64) ascii_bin`, índice em `expira_em`). Insere 6 tutores (tutor `6` sem pets para teste de `DELETE 204`), 10 pets e 2 usuários. |
| [`requisicoes.http`](file:///C:/xampp/htdocs/petcare/requisicoes.http) | Suíte de 48 testes HTTP | Cobre todos os casos de sucesso e erro (`400`, `401`, `404`, `409`, `422`). Usa `# @name login` e `@token = {{login.response.body.token}}` para propagar o token automaticamente no REST Client. |
| [`README.md`](file:///C:/xampp/htdocs/petcare/README.md) | Documentação principal | Passo a passo de instalação no XAMPP, credenciais de teste, árvore POO, justificativa do `ON DELETE RESTRICT`, tabela de endpoints e instruções de teste. |
| [`MER.md`](file:///C:/xampp/htdocs/petcare/docs/MER.md) | Modelagem Formal de Dados | Diagrama Mermaid ER, minimundo, entidades fortes com dependência existencial, algoritmo de 8 passos (Elmasri & Navathe), dicionário de dados físico, 1FN/2FN/3FN e engenharia de collation/segurança. |

#### Camada POO em `src/` (13 arquivos — 1 classe ou interface por arquivo)

| Arquivo | Tipo POO | Relação | Responsabilidade e Métodos Principais |
| :--- | :--- | :--- | :--- |
| [`Serializavel.php`](file:///C:/xampp/htdocs/petcare/src/Serializavel.php) | `interface` | Contrato | Exige `toArray(): array` para serialização JSON polimórfica. |
| [`Validavel.php`](file:///C:/xampp/htdocs/petcare/src/Validavel.php) | `interface` | Contrato | Exige `validar(): array` retornando lista de mensagens de erro. |
| [`EntidadeBase.php`](file:///C:/xampp/htdocs/petcare/src/EntidadeBase.php) | `abstract class` | `implements Validavel, Serializavel` | Superclasse de `Tutor` e `Pet`. Mantém `protected ?int $id`, valida invariante `$id > 0` no construtor e `setId()`, e declara `validar()` e `toArray()` como abstratos. |
| [`Tutor.php`](file:///C:/xampp/htdocs/petcare/src/Tutor.php) | `class` | `extends EntidadeBase` | Entidade de domínio. Possui fábricas `criarDeRequisicao()` (L29) e `deLinhaBanco()` (L59), `validar()` (L84 — nome 2..100, telefone 1..30, email válido até 150) e `toArray()` (L107). Rastreia campos com tipo inválido via `$camposTipoInvalido`. |
| [`Pet.php`](file:///C:/xampp/htdocs/petcare/src/Pet.php) | `class` | `extends EntidadeBase` | Entidade de domínio. Constante `ESPECIES_VALIDAS` (L11), `especieValida()` (L144), `criarDeRequisicao()` (L43), `deLinhaBanco()` (L95), `validar()` (L149 — nome 2..60, espécie fechada, raça opcional até 60, peso finito `0.01..200`, data real `AAAA-MM-DD` entre `1000-01-01` e hoje em SP, `tutor_id > 0`) e `toArray()` (L203 — inclui `tutor_nome` apenas quando carregado via `JOIN`). |
| [`CredencialLogin.php`](file:///C:/xampp/htdocs/petcare/src/CredencialLogin.php) | `class` | `implements Validavel` | Value Object da entrada de `POST /login`. Fábrica `criarDeRequisicao()` (L22) e `validar()` (L55 — email válido até 150 chars e senha obrigatória até 255 bytes). |
| [`RepositorioBase.php`](file:///C:/xampp/htdocs/petcare/src/RepositorioBase.php) | `abstract class` | Base de persistência | Recebe e expõe `protected PDO $pdo` para os repositórios CRUD. |
| [`TutorRepositorio.php`](file:///C:/xampp/htdocs/petcare/src/TutorRepositorio.php) | `class` | `extends RepositorioBase` | CRUD SQL de tutores (`listarTodos`, `buscarPorId`, `existe`, `criar`, `atualizar`, `excluir`). Converte MySQL `1062` → `409` ("E-mail já cadastrado"), `1451` → `409` (possui pets vinculados) e `rowCount() === 0` → `404`. |
| [`PetRepositorio.php`](file:///C:/xampp/htdocs/petcare/src/PetRepositorio.php) | `class` | `extends RepositorioBase` | CRUD SQL de pets (`listarTodos(?string $especieFiltro)` com `INNER JOIN`, `listarPorTutor`, `buscarPorId` com `INNER JOIN`, `existe`, `criar`, `atualizar`, `excluir`). Converte MySQL `1452` → `422` (`tutor_id` inexistente), `1451` → `409`, `rowCount() === 0` → `404`. |
| [`AutenticacaoServico.php`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php) | `class` | Composição (`private PDO $pdo`) | **Núcleo da Segurança com Token.** Implementa `obterCabecalhoAuthorization()`, `extrairTokenDeCabecalho()`, `extrairBearerToken()`, `exigirToken()`, `login()` e `logout()`. |
| [`BancoDados.php`](file:///C:/xampp/htdocs/petcare/src/BancoDados.php) | `final class` | Infraestrutura | Cria conexão `PDO` com suporte a variáveis de ambiente (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`), fallback automático de porta `3306 → 3307` apenas para erros de rede (`2002`, `2003`, `2006`), `ATTR_EMULATE_PREPARES => false`, `MYSQL_ATTR_FOUND_ROWS => true`, timezone `-03:00` e `STRICT_TRANS_TABLES`. |
| [`Http.php`](file:///C:/xampp/htdocs/petcare/src/Http.php) | `final class` | Camada HTTP | `responder()` (headers de segurança, `204` sem corpo, polimorfismo com `Serializavel`, `JSON_THROW_ON_ERROR`), `lerCorpoJson()` (limite 1 MB + exige objeto JSON `stdClass` → `400`), `validarOuResponderErro(Validavel $objeto, array $errosAdicionais = [])` (polimorfismo com `Validavel` → `422`). |
| [`ApiException.php`](file:///C:/xampp/htdocs/petcare/src/ApiException.php) | `class` | `extends RuntimeException` | Exceção de aplicação com `$status` e `$detail`. Fábricas semânticas: `requisicaoInvalida` (400), `naoAutenticado` (401), `naoEncontrado` (404), `conflito` (409) e `validacao` (422). |

### 2.3. Como Explicar os Pilares de POO Aplicados (Se o Professor Perguntar)

1. **Encapsulamento:** Todos os atributos das entidades (`$nome`, `$email`, `$pesoKg`, etc.) são `private`, acessados somente via getters; `EntidadeBase` protege `$id` impedindo IDs `<= 0` via `InvalidArgumentException`.
2. **Abstração e Herança:** `EntidadeBase` fatorou o estado e comportamento comuns de `Tutor` e `Pet`; `RepositorioBase` fatorou o `protected PDO $pdo` de `TutorRepositorio` e `PetRepositorio`.
3. **Interfaces e Polimorfismo:**
   * [`Http::responder()`](file:///C:/xampp/htdocs/petcare/src/Http.php#L24-L42) verifica `if ($dados instanceof Serializavel) { $dados = $dados->toArray(); }` — trata `Tutor` e `Pet` uniformemente sem precisar saber qual classe concreta chegou.
   * [`Http::validarOuResponderErro(Validavel $objeto)`](file:///C:/xampp/htdocs/petcare/src/Http.php#L69-L75) aceita qualquer classe que assine `Validavel` (`Tutor`, `Pet`, `CredencialLogin`).
4. **Composição sobre Herança (SOLID):** Note que [`AutenticacaoServico`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php#L10-L17) **não herda** de `RepositorioBase` — ele recebe `private PDO $pdo` por composição, pois semanticamente é um *Serviço de Autenticação*, não um *Repositório CRUD*.
5. **Desacoplamento de Erros (`ApiException` + Global Handler):** Os repositórios e o serviço de autenticação **não** chamam `echo`/`exit` diretamente; eles lançam `ApiException`, e o handler global em [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L17-L23) traduz tudo para resposta HTTP JSON limpa.

---

## 3. Mergulho Profundo: Segurança com Token (Onde Está e Como Funciona)

Esta é a seção mais importante para sua apresentação (**25% da nota**).

### 3.1. Conceito: Autenticação Stateful via Bearer Token Opaco

* **O que é:** Ao fazer login, o servidor gera uma chave aleatória de **256 bits** (64 caracteres hexadecimais) sem nenhum dado pessoal embutido (chamada de **token opaco**) e a salva na tabela `tokens` do MySQL junto com `usuario_id` e `expira_em`.
* **Por que é *stateful* (salvo no banco)?** Porque o estado da sessão existe no banco de dados. A grande vantagem sobre um JWT puro é a **revogação instantânea**: ao chamar `POST /logout` (ou excluir o usuário no banco via `ON DELETE CASCADE`), o registro some da tabela `tokens` e o token deixa de funcionar no mesmo milissegundo.
* **Formato do cabeçalho HTTP (RFC 6750):** `Authorization: Bearer <64_caracteres_hex>`.

### 3.2. Diagrama de Sequência das 4 Etapas (Especificação vs Implementação)

```mermaid
sequenceDiagram
    participant C as Cliente HTTP
    participant A as Apache (.htaccess)
    participant I as index.php
    participant S as AutenticacaoServico
    participant DB as MySQL (usuarios / tokens)

    Note over C,DB: ETAPA 1 — LOGIN (POST /login)
    C->>A: POST /login {"email", "senha"}
    A->>I: Encaminha para index.php
    I->>S: login(CredencialLogin)
    S->>S: validar() -> 422 se inválido
    S->>DB: SELECT id, nome, email, senha_hash FROM usuarios WHERE email = ?
    S->>S: password_verify(senha, hash ou DUMMY_BCRYPT_HASH)
    alt Credenciais inválidas
        S-->>C: 401 {"detail": "E-mail ou senha inválidos"}
    else Credenciais válidas
        S->>DB: DELETE FROM tokens WHERE expira_em <= NOW()
        S->>S: $token = bin2hex(random_bytes(32))
        S->>DB: INSERT INTO tokens (..., DATE_ADD(NOW(), INTERVAL 2 HOUR))
        S-->>C: 200 {"token", "tipo": "Bearer", "expira_em"}
    end

    Note over C,DB: ETAPAS 2 e 3 — USO E VERIFICAÇÃO (ex.: POST /tutores)
    C->>A: POST /tutores + Header "Authorization: Bearer <token>"
    A->>I: Injeta HTTP_AUTHORIZATION via RewriteRule
    I->>S: exigirToken() (1a instrucao da rota!)
    S->>S: obterCabecalhoAuthorization() -> null? 401 "Token não informado"
    S->>S: extrairTokenDeCabecalho() -> regex [0-9a-f]{64} -> null? 401 "Token inválido ou expirado"
    S->>DB: SELECT ... FROM tokens t INNER JOIN usuarios u WHERE t.token = ? AND t.expira_em > NOW()
    alt Não encontrado ou expirado
        S-->>C: 401 {"detail": "Token inválido ou expirado"}
    else Válido
        S-->>I: Retorna dados do operador autenticado
        I-->>C: Executa rota e retorna 201/200/204
    end

    Note over C,DB: ETAPA 4 — LOGOUT (POST /logout)
    C->>A: POST /logout + Header "Authorization: Bearer <token>"
    A->>I: Encaminha com HTTP_AUTHORIZATION
    I->>S: logout() -> chama exigirToken()
    S->>DB: DELETE FROM tokens WHERE token = ?
    I-->>C: 204 No Content (sem corpo)
    C->>I: Reenvia mesmo token em rota protegida
    I-->>C: 401 {"detail": "Token inválido ou expirado"}
```

### 3.3. Mapeamento Cirúrgico: Todos os Arquivos, Classes, Métodos e Linhas Envolvidos

A segurança com token **não** está em um único lugar — ela funciona em **8 peças coordenadas** distribuídas pelo projeto:

#### Peça 1 — Repasse do Cabeçalho no Apache: [`.htaccess`](file:///C:/xampp/htdocs/petcare/.htaccess#L9-L13)
* **Linha 10:** `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]`
* **Por que existe:** No Apache do XAMPP (especialmente sob CGI/FastCGI ou configurações padrão), o cabeçalho `Authorization` é descartado antes de chegar ao array `$_SERVER` do PHP. Essa diretiva captura `%{HTTP:Authorization}` e o grava na variável de ambiente `HTTP_AUTHORIZATION` (que o Apache às vezes prefixa como `REDIRECT_HTTP_AUTHORIZATION` após rewrites internos).
* **Bônus de segurança no mesmo arquivo:** `Options -Indexes` (L1) impede navegação nos diretórios, e `RewriteRule ^\.git - [F,L]` (L11) retorna `403 Forbidden` se alguém tentar baixar `/.git/config` pelo navegador.

#### Peça 2 — Estrutura de Tabelas e Hashes: [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql#L47-L70) e [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql#L98-L103)
* **Tabela `usuarios` (L47-53):**
  * `email VARCHAR(150) NOT NULL` com `CONSTRAINT uq_usuarios_email UNIQUE (email)`.
  * `senha_hash VARCHAR(255) NOT NULL` — armazena exclusivamente o hash Bcrypt (`$2y$10$...`), nunca senha em texto puro. `VARCHAR(255)` segue a recomendação oficial do PHP para suportar migração futura para `Argon2id`.
  * **Seeds (L101-103):** dois usuários (`admin@petcare.com.br` e `recepcao@petcare.com.br`), ambos com senha `123456`, porém com **hashes completamente diferentes** no banco porque `password_hash()` gera um *salt* aleatório único de 128 bits para cada usuário!
* **Tabela `tokens` (L59-70):**
  * `token CHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL` + `CONSTRAINT uq_tokens_token UNIQUE (token)`:
    * `CHAR(64)` + `ascii`: ocupa exatamente **64 bytes fixos** (contra 256 bytes se fosse `utf8mb4`), acelerando buscas no índice único.
    * `COLLATE ascii_bin`: impõe comparação **binária case-sensitive** (enquanto o resto do banco usa `utf8mb4_unicode_ci`, que é *case-insensitive*).
  * `expira_em DATETIME NOT NULL` + `INDEX idx_tokens_expira_em (expira_em)`: acelera a limpeza periódica de tokens vencidos.
  * `FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE ON UPDATE CASCADE`: se um funcionário for demitido/removido da tabela `usuarios`, todos os seus tokens ativos são revogados automaticamente em cascata.

#### Peça 3 — Sincronização de Relógio e Blindagem SQL no PDO: [`BancoDados.php`](file:///C:/xampp/htdocs/petcare/src/BancoDados.php#L31-L38) e [`BancoDados.php`](file:///C:/xampp/htdocs/petcare/src/BancoDados.php#L70)
* **Linha 34:** `PDO::ATTR_EMULATE_PREPARES => false` — obriga o MySQL a compilar os *Prepared Statements* nativamente no servidor de banco (em vez de o PHP interpolar strings), oferecendo proteção máxima contra SQL Injection.
* **Linha 70:** `$pdo->exec("SET time_zone = '-03:00', sql_mode = ...")` — alinha o `NOW()` do MySQL com `date_default_timezone_set('America/Sao_Paulo')` ([`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L3)), evitando que tokens expirem antes ou depois da hora por diferença de fuso horário.

#### Peça 4 — Validação da Entrada de Login: [`CredencialLogin.php`](file:///C:/xampp/htdocs/petcare/src/CredencialLogin.php#L9-L76)
* **`criarDeRequisicao(array $dados)` (L22-43):** verifica se `email` e `senha` existem e são `string` (`is_string`). Se o cliente enviar número, booleano ou array (ex: `{"senha": ["hack"]}`), marca `$camposTipoInvalido` sem quebrar a aplicação.
* **`validar()` (L55-75):** exige `email` válido (`FILTER_VALIDATE_EMAIL`) com até 150 caracteres e `senha` não vazia com até 255 bytes. Erros retornam `422 Unprocessable Entity`.

#### Peça 5 — O Motor de Autenticação: [`AutenticacaoServico.php`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php#L10-L151)

Aqui está cada componente dentro da classe `AutenticacaoServico`:

1. **`DUMMY_BCRYPT_HASH` (L13) — Proteção contra Timing Attack / Enumeração de E-mails:**
   * Quando alguém tenta fazer login com um e-mail que **não existe**, `password_verify()` normalmente nem rodaria, respondendo em ~1 ms, enquanto um e-mail existente com senha errada demoraria ~60 ms (custo do Bcrypt). Um atacante conseguiria medir esse tempo para descobrir quais e-mails existem!
   * Solução implementada nas **linhas 114-119**: se `$usuario` for `false`, o código passa `self::DUMMY_BCRYPT_HASH` para `password_verify()`, equalizando o tempo de resposta, e nos dois casos lança exatamente a mesma mensagem: `ApiException::naoAutenticado('E-mail ou senha inválidos')` (`401`).

2. **`obterCabecalhoAuthorization()` (L22-42) — Leitura Robusta do Header:**
   * Tenta em ordem de prioridade:
     1. `$_SERVER['HTTP_AUTHORIZATION']` (preenchido pelo `.htaccess`);
     2. `$_SERVER['REDIRECT_HTTP_AUTHORIZATION']` (usado pelo Apache após rewrite interno);
     3. `getallheaders()` buscando a chave `'Authorization'` sem diferenciar maiúsculas/minúsculas (`strcasecmp`).
   * Se não encontrar (ou estiver vazio), retorna `null`.

3. **`extrairTokenDeCabecalho(string $cabecalho)` (L44-51) — Parsing Estrito do Bearer Token:**
   * Aplica a regex `/^(?i:Bearer)\s+([0-9a-f]{64})$/`.
   * Aceita o esquema `Bearer` em qualquer caixa (`Bearer`, `bearer`, `BEARER`), mas exige que o token tenha **exatamente 64 caracteres hexadecimais minúsculos** (`[0-9a-f]{64}`).
   * **Vantagem:** tokens lixo/malformados (ex: `Bearer token_invalido_1234567890` ou `Basic abc`) são barrados na memória com `401` antes mesmo de fazer uma consulta ao banco de dados!

4. **`extrairBearerToken()` (L56-64):**
   * Método público utilitário que combina `obterCabecalhoAuthorization()` + `extrairTokenDeCabecalho()`.

5. **`exigirToken(): array` (L70-96) — O "Porteiro" das Rotas Protegidas:**
   * **Passo 1 (L72-75):** lê o cabeçalho bruto. Se `null` → lança `401` com **`"Token não informado"`**.
   * **Passo 2 (L77-80):** extrai e valida formato do Bearer token. Se `null` → lança `401` com **`"Token inválido ou expirado"`**.
   * **Passo 3 (L82-89):** executa *Prepared Statement*:
     ```sql
     SELECT t.id AS token_id, t.token, t.expira_em, u.id AS usuario_id, u.nome, u.email
     FROM tokens t
     INNER JOIN usuarios u ON u.id = t.usuario_id
     WHERE t.token = ? AND t.expira_em > NOW()
     ```
     *Note:* `u.senha_hash` **nunca** é selecionada; o `INNER JOIN` garante também que o usuário ainda existe; e `t.expira_em > NOW()` valida a expiração em tempo real usando o relógio do SGBD.
   * **Passo 4 (L91-95):** se não encontrar linha válida → lança `401` com **`"Token inválido ou expirado"`**. Caso contrário, retorna o array do operador autenticado.

6. **`login(CredencialLogin $credencial): array` (L101-139) — Emissão de Token:**
   * Valida campos (`$credencial->validar()`) → se houver erros, lança `422` (`ApiException::validacao`).
   * Busca usuário pelo e-mail via *Prepared Statement* (L108-112).
   * Confere senha com `password_verify()` + `DUMMY_BCRYPT_HASH` (L114-119) → falha retorna `401 "E-mail ou senha inválidos"`.
   * **Limpeza oportunista (L122):** `DELETE FROM tokens WHERE expira_em <= NOW()` remove tokens antigos já expirados usando o índice `idx_tokens_expira_em`.
   * **Geração CSPRNG (L124):** `$token = bin2hex(random_bytes(32));` — 32 bytes de entropia criptográfica do SO convertidos em 64 caracteres hexadecimais. Jamais derivado de `id`, `email` ou `senha`.
   * **Validade de 2 horas calculada no SGBD (L125-128):**
     ```sql
     INSERT INTO tokens (usuario_id, token, expira_em) VALUES (?, ?, DATE_ADD(NOW(), INTERVAL 2 HOUR))
     ```
     *(Usar `DATE_ADD(NOW(), INTERVAL 2 HOUR)` elimina qualquer risco de deriva entre o relógio do PHP e o relógio do MySQL!)*
   * Recupera o `expira_em` exato gravado (L130-132) e retorna `['token' => $token, 'tipo' => 'Bearer', 'expira_em' => $expiraEm]`.

7. **`logout(): void` (L144-150) — Revogação Imediata:**
   * Chama `$autenticado = $this->exigirToken()` (L146) — garante que sem token ou com token já inválido/revogado o `POST /logout` retorne `401`.
   * Executa `DELETE FROM tokens WHERE token = ?` (L148-149). Na mesma hora, o token deixa de existir no banco e qualquer tentativa futura com ele retorna `401 "Token inválido ou expirado"`.

#### Peça 6 — Onde `exigirToken()`, `login()` e `logout()` são Aplicados no Roteador: [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L51-L227)

| Rota | Linha em `index.php` | Proteção Aplicada | Observação Importante |
| :--- | :---: | :--- | :--- |
| `POST /login` | [L51-57](file:///C:/xampp/htdocs/petcare/index.php#L51-L57) | Pública → `$autenticacao->login($credencial)` | Emite novo Bearer Token (`200`). |
| `POST /logout` | [L59-62](file:///C:/xampp/htdocs/petcare/index.php#L59-L62) | Protegida → `$autenticacao->logout()` | Chama `exigirToken()` internamente; revoga e retorna `204`. |
| `GET /tutores` | [L69-76](file:///C:/xampp/htdocs/petcare/index.php#L69-L76) | Pública | Sem token. |
| `GET /tutores/{id}` | [L79-89](file:///C:/xampp/htdocs/petcare/index.php#L79-L89) | Pública | Sem token. |
| `GET /tutores/{id}/pets` | [L92-108](file:///C:/xampp/htdocs/petcare/index.php#L92-L108) | Pública | Sem token. |
| `POST /tutores` | [L111-120](file:///C:/xampp/htdocs/petcare/index.php#L111-L120) | **Protegida** → `$autenticacao->exigirToken()` (**L112**) | 1ª instrução antes de ler JSON ou validar. |
| `PUT /tutores/{id}` | [L123-137](file:///C:/xampp/htdocs/petcare/index.php#L123-L137) | **Protegida** → `$autenticacao->exigirToken()` (**L124**) | 1ª instrução antes de checar `404` ou ler JSON. |
| `DELETE /tutores/{id}` | [L140-146](file:///C:/xampp/htdocs/petcare/index.php#L140-L146) | **Protegida** → `$autenticacao->exigirToken()` (**L141**) | 1ª instrução antes de excluir no banco. |
| `GET /pets` | [L153-173](file:///C:/xampp/htdocs/petcare/index.php#L153-L173) | Pública | Sem token; aceita `?especie=`. |
| `GET /pets/{id}` | [L176-185](file:///C:/xampp/htdocs/petcare/index.php#L176-L185) | Pública | Sem token; inclui `tutor_nome` via `JOIN`. |
| `POST /pets` | [L192-201](file:///C:/xampp/htdocs/petcare/index.php#L192-L201) | **Protegida** → `$autenticacao->exigirToken()` (**L193**) | 1ª instrução antes de ler JSON ou validar. |
| `PUT /pets/{id}` | [L204-218](file:///C:/xampp/htdocs/petcare/index.php#L204-L218) | **Protegida** → `$autenticacao->exigirToken()` (**L205**) | 1ª instrução antes de checar `404` ou ler JSON. |
| `DELETE /pets/{id}` | [L221-227](file:///C:/xampp/htdocs/petcare/index.php#L221-L227) | **Protegida** → `$autenticacao->exigirToken()` (**L222**) | 1ª instrução antes de excluir no banco. |

> [!IMPORTANT]
> **Ordem de verificação nas rotas protegidas:**  
> Em todas as rotas `POST`, `PUT` e `DELETE` de tutores e pets, `$autenticacao->exigirToken()` é **sempre a primeira linha executada** — antes de ler o corpo JSON (`400`), antes de consultar existência (`404`) e antes de validar campos (`422`). Isso atende literalmente à exigência do enunciado (*"Antes de qualquer outra coisa, a rota protegida confere o token"*) e impede que usuários não autenticados sondem quais IDs existem no banco.

#### Peça 7 — Tradução Centralizada de Erros `401`: [`ApiException.php`](file:///C:/xampp/htdocs/petcare/src/ApiException.php#L38-L41) + [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L17-L23)
* Quando `AutenticacaoServico` lança `throw ApiException::naoAutenticado(...)`, a exceção sobe até o `set_exception_handler` em [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L17-L23), que chama `$http->responder(['detail' => $e->getDetail()], $e->getStatus())`, entregando o status `401` e o JSON `{"detail": "..."}`.
* Qualquer erro inesperado (ex.: queda do MySQL) cai na linha 21-22: registra o erro técnico apenas no log interno (`error_log`) e retorna `500 {"detail": "Erro interno do servidor"}` **sem vazar senhas, queries ou caminhos de arquivo para o cliente**.

#### Peça 8 — Cabeçalhos HTTP Defensivos: [`Http.php`](file:///C:/xampp/htdocs/petcare/src/Http.php#L27-L29)
* Toda resposta (incluindo o retorno do `POST /login` com o token) envia:
  * `Cache-Control: no-store` — impede que navegadores ou proxies intermediários armazenem em cache o token retornado no login;
  * `X-Content-Type-Options: nosniff` — impede MIME-sniffing;
  * `X-Frame-Options: DENY` — impede incorporação em iframes (clickjacking).

---

## 4. Regras de Validação, Integridade e Códigos HTTP

### 4.1. Resumo das Validações (`422 Unprocessable Entity`)

Todos os erros de um payload inválido são **acumulados em uma lista** em `{"detail": [...]}` (nunca para no primeiro erro):

* **Login ([`CredencialLogin.php`](file:///C:/xampp/htdocs/petcare/src/CredencialLogin.php#L55-L75)):**
  * `email`: obrigatório, string, formato válido (`FILTER_VALIDATE_EMAIL`), até 150 caracteres.
  * `senha`: obrigatória, string não vazia, até 255 bytes.
* **Tutor ([`Tutor.php`](file:///C:/xampp/htdocs/petcare/src/Tutor.php#L84-L105)):**
  * `nome`: obrigatório, string, entre **2 e 100 caracteres** (após `trim()`, suporte UTF-8 via flag `/u`).
  * `telefone`: obrigatório, string, entre **1 e 30 caracteres** (após `trim()`).
  * `email`: obrigatório, string, formato válido (`FILTER_VALIDATE_EMAIL`), até **150 caracteres**.
* **Pet ([`Pet.php`](file:///C:/xampp/htdocs/petcare/src/Pet.php#L149-L201) + [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L187-L189)):**
  * `nome`: obrigatório, string, entre **2 e 60 caracteres** (após `trim()`).
  * `especie`: obrigatória, valor exato em `['cachorro', 'gato', 'ave', 'roedor', 'outro']` (validado também no filtro `GET /pets?especie=`, rejeitando inclusive se enviarem array `?especie[]=cachorro`).
  * `raca`: opcional (`null`, omitida ou string vazia vira `null`); se enviada, deve ser string com no máximo **60 caracteres**.
  * `peso_kg`: obrigatório, numérico JSON (`int` ou `float` — string `"12.5"` é rejeitada!), finito (`is_finite`), entre **`0.01` e `200`** (o mínimo `0.01` impede que valores como `0.001` sejam arredondados para `0.00` pelo `DECIMAL(5,2)`).
  * `data_nascimento`: obrigatória, string no formato exato `AAAA-MM-DD`, data real de calendário (rejeita `2024-02-31`), `>= 1000-01-01` e **não futura** (`<= hoje` em `America/Sao_Paulo`).
  * `tutor_id`: obrigatório, inteiro positivo (`is_int` e `> 0`) e **deve existir na tabela `tutores`** (verificado via closure `$errosTutorInexistente` em [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L187-L189) e reforçado pelo `catch` de erro MySQL `1452` em [`PetRepositorio.php`](file:///C:/xampp/htdocs/petcare/src/PetRepositorio.php#L106-L108)).

### 4.2. Diferenciais Técnicos de Engenharia (Pontos Extras na Apresentação!)

Vale muito a pena citar brevemente estes detalhes que elevam a qualidade do código:
1. **Proteção Anti-TOCTOU no `DELETE` e `UPDATE`:** em vez de fazer um `SELECT` e depois um `DELETE` (suscetível a condição de corrida entre duas requisições), [`TutorRepositorio::excluir()`](file:///C:/xampp/htdocs/petcare/src/TutorRepositorio.php#L97-L112) e [`PetRepositorio::excluir()`](file:///C:/xampp/htdocs/petcare/src/PetRepositorio.php#L147-L162) executam o `DELETE` diretamente e checam `$stmt->rowCount() === 0` para lançar `404`. No `UPDATE`, a opção `PDO::MYSQL_ATTR_FOUND_ROWS => true` ([`BancoDados.php`](file:///C:/xampp/htdocs/petcare/src/BancoDados.php#L37)) garante que `rowCount()` conte registros *encontrados* e não apenas *modificados*, evitando falso `404` quando um `PUT` reenvia os mesmos dados!
2. **Validação estrita do JSON de entrada:** [`Http::lerCorpoJson()`](file:///C:/xampp/htdocs/petcare/src/Http.php#L48-L61) impõe limite de **1 MB** (`MAX_BYTES_CORPO = 1048576`), verifica `json_last_error()` e garante que a raiz do JSON seja um **objeto** (`$objeto instanceof stdClass`) — rejeitando arrays como `[1, 2, 3]` ou strings puras com `400 Bad Request`.
3. **3ª Forma Normal (3FN) aplicada na prática:** `GET /pets` e `GET /pets/{id}` entregam `tutor_nome` no JSON, mas a tabela `pets` **não duplica** o nome do tutor; ele é projetado em tempo real via `INNER JOIN tutores t ON t.id = p.tutor_id` ([`PetRepositorio.php`](file:///C:/xampp/htdocs/petcare/src/PetRepositorio.php#L20-L32)). Se o tutor alterar seu nome em `PUT /tutores/{id}`, todos os seus pets passam a refletir o novo nome instantaneamente.

---

## 5. Roteiro Passo a Passo: Como Apresentar Hoje (8 a 12 minutos)

### 5.1. Checklist Pré-Apresentação (Faça 5 minutos antes!)

1. Abra o **XAMPP Control Panel** e confirme **Apache** e **MySQL** em verde (**Running**).
2. Abra `http://localhost/phpmyadmin`, vá na aba **SQL**, cole [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql) e clique em **Executar** — isso garante o banco 100% zerado (6 tutores, 10 pets, 2 usuários, 0 tokens).
3. No **VS Code**, deixe **apenas 5 abas abertas** nessa ordem para navegar com agilidade:
   1. [`README.md`](file:///C:/xampp/htdocs/petcare/README.md) (visão geral / tabela de rotas)
   2. [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql) (ou [`MER.md`](file:///C:/xampp/htdocs/petcare/docs/MER.md) com o diagrama visual renderizado)
   3. [`index.php`](file:///C:/xampp/htdocs/petcare/index.php) (roteador + handler global)
   4. [`AutenticacaoServico.php`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php) + [`.htaccess`](file:///C:/xampp/htdocs/petcare/.htaccess) (segurança com token)
   5. [`requisicoes.http`](file:///C:/xampp/htdocs/petcare/requisicoes.http) (ou aba do **Thunder Client**) para rodar os testes ao vivo.
4. Aumente o zoom do VS Code (`Ctrl` + `+`) para que o professor e a turma leiam o código e o JSON sem esforço.

### 5.2. Estrutura Sugerida da Fala (5 Blocos)

#### Bloco 1 — Abertura e Arquitetura (1–2 min)
* **O que falar:** *"Desenvolvemos a API REST da Clínica Veterinária PetCare em PHP 8.2 puro, sem frameworks, rodando no Apache do XAMPP com MySQL InnoDB via PDO. Em vez de concentrar tudo em um único arquivo procedural, estruturamos o projeto em Orientação a Objetos dentro de `src/` com 1 arquivo por classe/interface, usando `index.php` como Front Controller e roteador manual."*
* **O que mostrar:** Árvore de arquivos no [`README.md`](file:///C:/xampp/htdocs/petcare/README.md#L45-L68) e o topo de [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L15-L45) (destacando o `set_exception_handler` com `ApiException` e o cálculo de `$base` e `$caminho`).

#### Bloco 2 — Banco de Dados e Integridade (2 min)
* **O que falar:** *"Nosso banco `petcare` tem 4 tabelas normalizadas até a 3FN e foi projetado para ser reaproveitado diretamente no Trabalho 2 em FastAPI. Destacamos duas políticas referenciais diferentes:"*
  * **`pets.tutor_id → tutores.id` com `ON DELETE RESTRICT`:** *"Impede apagar um tutor que tenha pets vinculados para proteger o histórico clínico; o MySQL dispara o erro `1451` e a API devolve `409 Conflict`."*
  * **`tokens.usuario_id → usuarios.id` com `ON DELETE CASCADE`:** *"Como tokens são sessões temporárias, se um funcionário for removido, todas as suas sessões são revogadas automaticamente."*
* **O que mostrar:** Diagrama ER em [`MER.md`](file:///C:/xampp/htdocs/petcare/docs/MER.md#L39-L74) e as 4 tabelas em [`banco.sql`](file:///C:/xampp/htdocs/petcare/banco.sql#L16-L70) (apontar também que os 2 usuários de teste têm senha `123456` com hashes Bcrypt diferentes).

#### Bloco 3 — Explicação da Segurança com Token no Código (2–3 min)
* **O que falar:** *"Para a segurança com token — que protege todas as rotas `POST`, `PUT`, `DELETE` e o `/logout` — seguimos exatamente o fluxo em 4 etapas da especificação:"*
  1. **Apache ([`.htaccess`](file:///C:/xampp/htdocs/petcare/.htaccess#L10)):** mostrar a linha `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]` explicando que o XAMPP não envia o header `Authorization` ao `$_SERVER` por padrão.
  2. **Login ([`AutenticacaoServico::login()`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php#L101-L139)):** valida `CredencialLogin` (`422`), busca usuário via *Prepared Statement*, confere senha com `password_verify()` (destacar o `DUMMY_BCRYPT_HASH` contra *timing attack* e a mensagem unificada `"E-mail ou senha inválidos"`), limpa tokens vencidos, gera o token aleatório de 64 chars com `bin2hex(random_bytes(32))` e salva com `DATE_ADD(NOW(), INTERVAL 2 HOUR)` usando o relógio do próprio MySQL.
  3. **Verificação ([`AutenticacaoServico::exigirToken()`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php#L70-L96)):** mostrar que ela é chamada como **primeira linha** de cada rota protegida em [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L112). Sem header → `401 "Token não informado"`. Formato inválido ou ausente/expirado no banco (`WHERE t.token = ? AND t.expira_em > NOW()`) → `401 "Token inválido ou expirado"`.
  4. **Logout ([`AutenticacaoServico::logout()`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php#L144-L150)):** exige token válido, apaga a linha da tabela `tokens` e retorna `204`.
  5. **Anti-SQL Injection:** apontar [`BancoDados.php`](file:///C:/xampp/htdocs/petcare/src/BancoDados.php#L34) (`ATTR_EMULATE_PREPARES => false`) e os `?` em todos os `prepare()` dos repositórios.

#### Bloco 4 — Demonstração ao Vivo (Sequência Cirúrgica de Testes) (3–4 min)
Não precisa rodar todos os 48 testes — escolha **12 a 14 requisições estratégicas** de [`requisicoes.http`](file:///C:/xampp/htdocs/petcare/requisicoes.http) que provam **100% dos critérios** em sequência lógica:

| Ordem | Cenário (`requisicoes.http`) | O que comprova para o professor | Status Esperado |
| :---: | :--- | :--- | :---: |
| 1 | **`2.1`** `GET /tutores` | Rota pública funciona sem token, retorna `total` e lista. | `200 OK` |
| 2 | **`4.2`** `GET /pets?especie=cachorro` e **`4.4`** `?especie=dinossauro` | Filtro opcional por espécie funcionando + validação `422` de espécie inválida. | `200` e `422` |
| 3 | **`4.5`** `GET /pets/1` | `INNER JOIN` retornando `tutor_nome` sem duplicar coluna na tabela `pets` (3FN). | `200 OK` |
| 4 | **`3.2`** `POST /tutores` *(sem token)* | Bloqueio imediato antes de qualquer operação: `"Token não informado"`. | `401 Unauthorized` |
| 5 | **`3.3`** `POST /tutores` *(token inválido)* | Bloqueio por token inválido: `"Token inválido ou expirado"`. | `401 Unauthorized` |
| 6 | **`1.2`** e **`1.3`** `POST /login` *(senha errada e e-mail inexistente)* | Ambos retornam a **mesma mensagem** `"E-mail ou senha inválidos"`. | `401 Unauthorized` |
| 7 | **`1.1`** `POST /login` *(admin@petcare.com.br / 123456)* | Gera token aleatório de 64 chars + `tipo: "Bearer"` + `expira_em` (+2h). *(No REST Client já preenche `@token`!)* | `200 OK` |
| 8 | **`3.1`** `POST /tutores` *(com token)* | Criação autenticada retornando o tutor com `id` gerado (`lastInsertId`). | `201 Created` |
| 9 | **`3.4`** `POST /tutores` *(e-mail repetido)* | Constraint `UNIQUE` (erro MySQL `1062`) → `"E-mail já cadastrado"`. | `409 Conflict` |
| 10 | **`5.4`** `POST /pets` *(vários campos inválidos)* | Validação acumulada retornando **lista completa de erros** (incluindo `tutor_id` inexistente). | `422 Unprocessable Entity` |
| 11 | **`5.6`** `POST /pets` *(JSON malformado)* | Tratamento de corpo que não é JSON válido. | `400 Bad Request` |
| 12 | **`3.12`** `DELETE /tutores/1` *(tem pets)* e **`3.13`** `DELETE /tutores/6` *(sem pets)* | Prova prática da política `ON DELETE RESTRICT` (`409 Conflict`) vs exclusão permitida (`204 No Content`). | `409` e `204` |
| 13 | **`6.2`** `POST /logout` → **`6.3`** reuso do mesmo token | Prova de revogação real no banco: logout retorna `204`, e 1 segundo depois o mesmo token já dá `401`! | `204` e `401` |
| 14 | **`6.4`** `GET /consultas` | Fallback para rota inexistente: `"Rota não encontrada"`. | `404 Not Found` |

> [!TIP]
> **Jogada de mestre se o professor perguntar sobre expiração do token:**  
> Você pode provar a expiração em 10 segundos sem esperar 2 horas! Faça login (`1.1`), abra a aba SQL no phpMyAdmin e rode:
> ```sql
> UPDATE tokens SET expira_em = DATE_SUB(NOW(), INTERVAL 1 MINUTE);
> ```
> Em seguida, tente rodar `POST /tutores` com aquele token — a API responderá na hora `401 {"detail": "Token inválido ou expirado"}`!

#### Bloco 5 — Encerramento (30 seg)
* **O que falar:** *"O projeto já está com o repositório limpo no GitHub, documentação completa no `README.md` e modelagem formal em `docs/MER.md`, além dos 48 cenários automatizados em `requisicoes.http`, e o banco `petcare` já está pronto para ser reutilizado no Trabalho 2 com FastAPI. Estamos à disposição para perguntas."*

---

## 6. Guia de Arguição: Perguntas Prováveis do Professor e Respostas Prontas

### 1. *"Como funciona exatamente a segurança com token de vocês?"*
> **Resposta:** Usamos autenticação *stateful* com *Bearer Token* opaco. No `POST /login`, validamos a senha contra o hash Bcrypt da tabela `usuarios` usando `password_verify()`, geramos 32 bytes aleatórios criptograficamente seguros com `bin2hex(random_bytes(32))` (64 caracteres hexadecimais) e gravamos na tabela `tokens` com validade de 2 horas calculada no próprio MySQL (`DATE_ADD(NOW(), INTERVAL 2 HOUR)`). Em toda rota protegida (`POST`, `PUT`, `DELETE` e `/logout`), a primeira linha chama `AutenticacaoServico::exigirToken()`, que lê o cabeçalho `Authorization` (viabilizado pelo `.htaccess`), valida o formato `Bearer <64 hex>` e consulta `tokens INNER JOIN usuarios WHERE t.token = ? AND t.expira_em > NOW()`. No `POST /logout`, apagamos o token do banco, invalidando-o imediatamente.

### 2. *"Por que foi necessário colocar aquela regra do `HTTP_AUTHORIZATION` no `.htaccess`?"*
> **Resposta:** Porque no Apache do XAMPP o cabeçalho HTTP `Authorization` não é repassado automaticamente para `$_SERVER` por questões de segurança legada do CGI/Apache. A diretiva `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]` copia o cabeçalho para `$_SERVER['HTTP_AUTHORIZATION']`. Além disso, em [`AutenticacaoServico::obterCabecalhoAuthorization()`](file:///C:/xampp/htdocs/petcare/src/AutenticacaoServico.php#L22-L42), implementamos fallback para `REDIRECT_HTTP_AUTHORIZATION` e `getallheaders()` para funcionar em qualquer configuração de Apache.

### 3. *"Como vocês garantem que não existe risco de SQL Injection?"*
> **Resposta:** Nenhuma variável vinda do cliente é concatenada em SQL. Todas as queries parametrizadas usam `PDO::prepare()` com placeholders `?` e passagem dos valores via `execute([...])`. Além disso, em [`BancoDados.php`](file:///C:/xampp/htdocs/petcare/src/BancoDados.php#L34), configuramos `PDO::ATTR_EMULATE_PREPARES => false`, garantindo que o MySQL prepare a instrução nativamente no servidor (separando 100% o plano de execução SQL dos dados enviados).

### 4. *"O que é aquele `DUMMY_BCRYPT_HASH` em `AutenticacaoServico.php`?"*
> **Resposta:** É uma proteção contra ataque de temporização (*timing attack*) na rota de login. Se o e-mail não existir no banco e pulássemos o `password_verify()`, a resposta seria muito mais rápida do que quando o e-mail existe e a senha está errada, permitindo a um atacante descobrir quais e-mails estão cadastrados. Rodando `password_verify()` contra o hash dummy quando o usuário não existe, o tempo de resposta fica equivalente nos dois casos, reforçando a mensagem única `"E-mail ou senha inválidos"`.

### 5. *"Por que vocês calcularam a expiração de 2 horas no MySQL (`DATE_ADD(NOW(), INTERVAL 2 HOUR)`) em vez de usar `date()` do PHP?"*
> **Resposta:** Porque a checagem no `exigirToken()` usa `AND t.expira_em > NOW()` no MySQL. Se a gravação usasse o relógio do PHP e a validação usasse o relógio do MySQL, qualquer diferença de fuso ou sincronização entre os servidores causaria bugs de expiração. Calculando ambos no SGBD (com `SET time_zone = '-03:00'`), a fonte de tempo é única e consistente.

### 6. *"Por que a coluna `tokens.token` usa `CHAR(64) CHARACTER SET ascii COLLATE ascii_bin`?"*
> **Resposta:** Como `bin2hex(random_bytes(32))` gera sempre exatamente 64 caracteres hexadecimais ASCII (`0-9`, `a-f`), usar `CHAR(64) ascii` fixa o armazenamento em 64 bytes por registro/índice (4x menos que `utf8mb4`). E `COLLATE ascii_bin` força comparação binária *case-sensitive* exata (o padrão `utf8mb4_unicode_ci` do banco é *case-insensitive*).

### 7. *"Por que vocês escolheram `ON DELETE RESTRICT` para `pets` e `ON DELETE CASCADE` para `tokens`?"*
> **Resposta:** São naturezas de dados diferentes. Um pet representa um prontuário clínico veterinário que não deve ser perdido por uma exclusão acidental do tutor — por isso usamos `ON DELETE RESTRICT` e devolvemos `409 Conflict` ao interceptar o erro MySQL `1451`. Já um token é apenas uma sessão efêmera de acesso: se o usuário operador for excluído, `ON DELETE CASCADE` revoga automaticamente todas as suas sessões ativas.

### 8. *"Como funciona o `ApiException` e o `set_exception_handler` no `index.php`?"*
> **Resposta:** Em vez de os repositórios e serviços dependerem da camada HTTP (chamando `echo`/`exit` diretamente), eles lançam `ApiException` com o código HTTP e o `detail` (ex: `ApiException::conflito(...)`, `ApiException::naoAutenticado(...)`). O `set_exception_handler` no [`index.php`](file:///C:/xampp/htdocs/petcare/index.php#L17-L23) captura qualquer `ApiException` e responde JSON padronizado; e se ocorrer um erro inesperado (como erro de sintaxe ou queda do banco), loga internamente via `error_log()` e retorna um `500` genérico sem expor detalhes sensíveis ao cliente.

### 9. *"Por que no `DELETE /tutores/{id}` e `DELETE /pets/{id}` vocês não chamam `existe($id)` antes de deletar?"*
> **Resposta:** Para evitar condição de corrida (*TOCTOU — Time-of-Check to Time-of-Use*) e economizar uma consulta extra ao banco. Executamos o `DELETE` diretamente: se violar FK (`1451`), lançamos `409 Conflict`; se `$stmt->rowCount() === 0`, significa que o ID não existia e lançamos `404 Not Found`. No `UPDATE`, habilitamos `PDO::MYSQL_ATTR_FOUND_ROWS => true` para que `rowCount()` retorne `1` mesmo quando o `PUT` envia valores idênticos aos já salvos (evitando falso `404`).

### 10. *"Como esse projeto aproveita os pilares de POO?"*
> **Resposta:** Aplicamos encapsulamento (`private`/`protected` com validação de invariante em `EntidadeBase`), abstração e herança (`EntidadeBase` → `Tutor`/`Pet`; `RepositorioBase` → `TutorRepositorio`/`PetRepositorio`), interfaces e polimorfismo (`Serializavel` consumido polimorficamente em `Http::responder()` e `Validavel` em `Http::validarOuResponderErro()`), e composição em `AutenticacaoServico` (que recebe `PDO` sem herdar de `RepositorioBase`, respeitando responsabilidade única).
