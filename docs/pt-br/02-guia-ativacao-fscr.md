# Guia de ativação do FSCR num ambiente Oracle Fusion: passo a passo

> **Versão do guia:** 2026-12-20. Corresponde à release **FSCR 26D (atualizada em 18/12/2026)**, commit upstream `c2a9694d`.
> **Fontes canônicas (sempre vencem este guia):** [README](../../README.md),
> [FSCR Onboarding](../../core/getting-started/onboarding/SKILL.md),
> [Setup do cliente IAM](../../core/getting-started/onboarding/references/iam-client-application-setup.md),
> [Login PKCE](../../core/getting-started/onboarding/references/pkce-login-flow.md),
> [Mapa de propriedades](../../core/getting-started/onboarding/references/fusion-environment-configuration.md) e
> [Fusion OAuth Authentication](../../core/auth/fusion-oauth-authentication/SKILL.md).
>
> **Visual:** [Apresentação interativa (HTML)](apresentacao-ativacao-fscr.html), com o fluxo animado e as capturas de tela oficiais.

---

## Visão geral (6 fases)

```mermaid
flowchart LR
  A[Fase 0<br/>Pré-requisitos<br/>Fusion] --> B[Fase 1<br/>Estação local<br/>Git + Python + agente IA]
  B --> C[Fase 2<br/>OCI IAM<br/>Mobile Application]
  C --> D[Fase 3<br/>fusionEnv.properties]
  D --> E[Fase 4<br/>Enrollment de confiança<br/>+ login PKCE]
  E --> F[Fase 5<br/>Validação e<br/>primeiro projeto]
```

| Fase | Quem executa | Resultado |
|---|---|---|
| 0. Pré-requisitos Fusion | Administrador Fusion / DBA de aplicação | Release/CWB correto, perfil `ORA_HRC_DL_ENABLE_FSCR=Y`, papéis atribuídos |
| 1. Estação local | Implementador | Repositório clonado, Python 3.11+, agente de IA aberto na raiz |
| 2. OCI IAM | Administrador do Identity Domain | Mobile Application ativa, com Authorization Code, callback e escopos |
| 3. Propriedades | Implementador | `core/auth/fusionEnv.properties` preenchido |
| 4. Confiança + login | Implementador (via agente) | `~/.fusionaim/oauth-trust.json` criado e token em cache |
| 5. Validação | Implementador | `fusion login` OK e primeiro projeto criado pelo router |

---

## Fase 0: pré-requisitos no Oracle Fusion

### 0.1 Release e maintenance pack (CWB)

O FSCR exige **Oracle Fusion Applications 26D** ou uma release/maintenance pack superior. O CWB mínimo depende do grupo de skills que você vai usar (README, atualizado em 18/12/2026):

| Skills FSCR | CWB mínimo |
|---|---|
| ERP Subledger Accounting, FAH e Workflow | **18/12/2026 (1218)** |
| SCM Transit Times e Copy Inventory Organization | **11/12/2026 (1211)** |
| Payroll | **04/12/2026 (1204)** |
| Todas as demais (ERP, SCM, HCM e CX restantes) | **06/11/2026 (1106)** |

> ⚠️ **Divergência entre as fontes:** o [Readiness 26D da Oracle](https://docs.oracle.com/en/cloud/saas/readiness/common/26d/common26d/26D-common-wn-f52522.htm) cita "26D com o Weekly Maintenance Pack de **16/10/2026** ou superior". O README do repositório é mais recente e mais restritivo. **Siga a tabela acima.** Se for usar SLA/FAH/Workflow, planeje o pod para o pacote 1218.

**Como verificar:** no Fusion, acesse *Settings and Actions → About This Application* (ou peça ao administrador o histórico de patches do pod no Cloud Portal/My Services).

### 0.2 Opção de perfil

Depois de aplicar a release ou o pacote:

1. *Setup and Maintenance* → tarefa **Manage Administrator Profile Values**.
2. Pesquise o código de perfil **`ORA_HRC_DL_ENABLE_FSCR`**.
3. No nível **Site**, defina o valor **`Y`** e salve.

### 0.3 Segurança do usuário que vai operar o FSCR

O usuário que fará o login (o mesmo do navegador no PKCE) precisa de:

| Capacidade | Acesso |
|---|---|
| Run Book | Papéis de duty `ORA_PER_RUN_BOOK_TEMPLATE_BUILDER_DUTY`, `ORA_PER_RUN_BOOK_EXPLORATION_DUTY`, `ORA_PER_MY_RUN_BOOKS_ACCESS_DUTY` |
| Data Loader | Papel **Human Capital Management Integration Specialist** |
| Import CX | `CRM_SIMPLIFIEDACCOUNT_IMPORT_RWD` |
| Import FSM | `SETUP_FUNCTIONALSETUPMANAGER_IMPORT_RWD` |
| Por skill | Os papéis funcionais e o *data access* que cada operação exige (ex.: Application Implementation Consultant para FSM) |

Atribua os papéis em *Security Console* (crie um papel customizado que herde os duties acima) e rode **Import User and Role Application Security Data** se a sua organização usar esse processo.

> Lembre: o token OAuth **não** concede privilégios. Um 401/403 na API quase sempre significa falta de papel ou de data access, não erro de login.

---

## Fase 1: estação local

### 1.1 Requisitos

- **Git** e acesso ao GitHub.
- **Python 3.11 ou 3.12** (o mínimo é 3.10; 3.9 ou inferior não funciona por causa da sintaxe `str | None`).
- **Agente de IA de código** aberto na raiz do repositório. O README cita testes com *GPT 5.6 Terra Medium* no Codex. Claude Code também funciona, porque ele lê o `AGENTS.md`. Use um modelo com raciocínio adequado à atividade.
- **Navegador na mesma máquina** onde o agente roda. O callback é `127.0.0.1:8765`; um agente remoto (container/VM) **não** recebe o callback do navegador do seu desktop.

### 1.2 Clonar ou atualizar o repositório

Primeira vez (use o seu fork ou o repositório oficial):

```bash
git clone https://github.com/renatobevi/Fusion-Setup-Configuration-Registry.git
```

```bash
cd Fusion-Setup-Configuration-Registry
```

```bash
git remote add upstream https://github.com/oracle/Fusion-Setup-Configuration-Registry.git
```

Para atualizar com a Oracle a cada nova release:

```bash
git fetch upstream
```

```bash
git checkout main && git merge --ff-only upstream/main
```

```bash
git push origin main
```

(No GitHub, o botão **Sync fork** do seu fork faz o mesmo.)

### 1.3 Ambiente Python

```bash
python3 -m venv .venv && source .venv/bin/activate
```

```bash
python3 --version
```

> Algumas skills de pilar trazem `requirements.txt` próprios (ex.: `pillars/hcm/learning-management/...`). Instale-os somente quando o workflow selecionado pedir.

### 1.4 Proteja o arquivo de propriedades

O arquivo `core/auth/fusionEnv.properties` é **versionado** e não está no `.gitignore`. Ele não contém segredo (Client ID e escopos não são segredos), mas identifica o seu ambiente. Para não comitá-lo por engano:

```bash
git update-index --skip-worktree core/auth/fusionEnv.properties
```

Também é possível manter o arquivo fora do repositório e informar o caminho com `--properties` (opção do `fusion_login.py`) ou avisar ao agente qual arquivo usar.

---

## Fase 2: OCI IAM, criar o cliente OAuth público (Mobile Application)

> Executado pelo **administrador do Identity Domain** associado ao pod Fusion. As capturas oficiais estão em [`assets/oauth-setup-26d/`](../../core/getting-started/onboarding/assets/oauth-setup-26d/) e na [apresentação](apresentacao-ativacao-fscr.html).

| # | Ação no console OCI | Detalhe crítico |
|---|---|---|
| 2.1 | *Identity & Security → Domains* → Identity Domain **do Fusion** → **Integrated applications** → **Add application** | Use o domínio do pod certo (DEV/TEST/PROD têm domínios diferentes) |
| 2.2 | Escolha **Mobile Application** → **Launch workflow** | É o cliente público, **sem client secret**, usado com PKCE |
| 2.3 | Nome `FSCR`, descrição `OAuth client for FSCR` → **Submit** | O nome é só um rótulo |
| 2.4 | (Opcional) **Enforce grants as authorization** | Se ativar, atribua usuários ou grupos nas abas **Users/Groups**; sem isso, o login falha |
| 2.5 | Abra o app → aba **OAuth configuration** → **Edit OAuth configuration** | **Application ID ≠ Client ID.** Copie o Client ID de *OAuth configuration → General Information* |
| 2.6 | Marque **Authorization code**, marque **Allow non-HTTPS URLs** e cadastre o Redirect URL `http://127.0.0.1:8765/oauth/callback` | Não habilite outros grant types sem necessidade |
| 2.7 | *Token issuance policy* → **Add resources** → **Add scope**: os 4 obrigatórios | Veja a tabela abaixo |
| 2.8 | Adicione os escopos opcionais dos produtos do projeto | Veja a tabela abaixo |
| 2.9 | **Submit** → **Actions → Activate** | Confirme o status **Active** |

**Escopos obrigatórios:**

| Recurso (o nome pode variar) | Propriedade |
|---|---|
| Oracle Applications Cloud (Fusion) / Fusion Applications Cloud Service | `scope` |
| Oracle Fusion AI Cloud (Spectra) | `ai_scope` |
| Oracle Boss Cloud (Spectra) | `boss_scope` |
| spectra-fusion-common | `fusion_common_scope` |

**Escopos opcionais** (somente se o produto fizer parte da implementação):

| Recurso | Propriedades |
|---|---|
| Risk Cloud | `rmc_scope` |
| spectra-knowledge-management | `km_scope` |
| Oracle CPQ Applications Cloud (Spectra) | `cpq_scope` |
| **ERP** *(novo em 18/12/2026)* | `erp_scope` |
| Field Service: apenas o escopo que termina em `field-service-common/` | `fs_scope` e `fs_restBaseUrl` |
| CDP App (CX Unity): apenas o escopo que termina em `unitycxunity` | `cdp_scope` e `cdp_restBaseUrl` |

- `fs_restBaseUrl` e `cdp_restBaseUrl` ficam em *Oracle Cloud Services → Field Service Resource App / CDP Resource App → OAuth configuration → General Information*, no campo **Post-logout redirect URL**. Use a URL base do serviço, não o caminho de logout.
- **Copie cada escopo exatamente** como aparece no app, inclusive a `/` final quando existir. Não adicione nem remova barras e não "deduza" o escopo pelo nome do pod.

---

## Fase 3: preencher `core/auth/fusionEnv.properties`

Exemplo sintético (substitua pelos seus valores):

```properties
environment=MEU_FUSION_DEV
restBaseUrl=https://minha-instancia.fa.ocs.oraclecloud.com
clientId=CLIENT_ID_DA_MOBILE_APPLICATION
redirectUrl=http://127.0.0.1:8765/oauth/callback
# fscr required scopes
ai_scope=ESCOPO_AI_EXATO
boss_scope=ESCOPO_BOSS_EXATO
fusion_common_scope=ESCOPO_FUSION_COMMON_EXATO
scope=ESCOPO_FUSION_EXATO
# fscr optional scopes
km_scope=
rmc_scope=
cpq_scope=
fs_restBaseUrl=
fs_scope=
cdp_restBaseUrl=
cdp_scope=
erp_scope=
enableProxy=true
```

Regras de preenchimento:

| Propriedade | Regra |
|---|---|
| `environment` | Nome local livre, que **deve ser igual** ao informado no enrollment |
| `restBaseUrl` | Origem HTTPS do Fusion (`https://...`), sem rota de UI, sem `/fscmRestApi/...` e sem espaços |
| `clientId` | OAuth **Client ID** (não o Application ID) |
| `redirectUrl` | Idêntico ao cadastrado (esquema, host, porta, caminho, barra) |
| `erp_scope` | **Novo.** Necessário para `fusion_login.py --service erp` (workflows ERP, ex.: SLA/FAH) |
| `enableProxy` | `true` = suporte a proxy CDN Oracle (Express mode). Use `false` para acesso direto |
| **Não incluir** | `pkce` (o padrão já é `true`), `clientSecret`, `authorizeUrl`, `tokenUrl` ou qualquer token. Propriedades legadas de endpoint em conflito são rejeitadas |

---

## Fase 4: enrollment de confiança e login PKCE

### 4.1 Teste pelo agente (recomendado)

No agente de IA, na raiz do repositório, digite:

```text
fusion login
```

Na primeira vez (quando `~/.fusionaim/oauth-trust.json` não existe), o FSCR exibe:

> FSCR needs to enroll the trusted Fusion Environment
> Please enter the Fusion URL and a name for the environment. Also provide the Oauth Client ID so that an approved environments trust file can be created

Informe **os três valores juntos**: a Fusion URL (= `restBaseUrl`), o nome (= `environment`) e o Client ID (= `clientId`). Não são pedidos senha, segredo nem issuer.

### 4.2 Equivalente por linha de comando

```bash
python3 core/auth/fusion-oauth-authentication/scripts/fusion_auth_setup.py trust --fusion-url https://SEU_HOST_FUSION --environment MEU_FUSION_DEV --client-id SEU_CLIENT_ID
```

```bash
python3 core/auth/fusion-oauth-authentication/scripts/fusion_login.py --token-cache auto
```

Logins por serviço (cada um gera um cache próprio):

```bash
python3 core/auth/fusion-oauth-authentication/scripts/fusion_login.py --service boss
```

```bash
python3 core/auth/fusion-oauth-authentication/scripts/fusion_login.py --service fusion-common
```

```bash
python3 core/auth/fusion-oauth-authentication/scripts/fusion_login.py --service erp
```

### 4.3 O que acontece por baixo

```mermaid
sequenceDiagram
  actor U as Usuário
  participant L as fusion_login.py
  participant T as ~/.fusionaim/oauth-trust.json
  participant I as OCI IAM (IdP)
  participant C as Cache de token (fora do repo)
  participant F as Fusion REST
  L->>T: Verifica ambiente, client e endpoints fixados
  L->>L: Gera state + code_verifier + challenge S256
  L->>L: Abre listener 127.0.0.1:8765 (espera de 300 s)
  L->>U: Abre o navegador com a URL de autorização
  U->>I: Login + MFA/consentimento
  I-->>L: Callback com code + state
  L->>I: Troca o code + verifier por um token (sem secret)
  I-->>L: access_token
  L->>C: Salva o token (perfil/serviço)
  Note over L,C: Só confie na mensagem final do script,<br/>não na página "Authorization complete"
  C-->>F: Skills roteadas usam o Bearer token
```

- O enrollment descobre o issuer seguindo até 8 redirects *same-origin* do Fusion em 30 s, sem enviar credenciais.
- A política fixa a origem, o issuer, o Client ID e os paths `/oauth2/v1/authorize` e `/oauth2/v1/token` (diretório com modo 0700, arquivo com modo 0600).
- Para trocar um enrollment existente, use `--replace`. Para ambientes adicionais, peça ao agente "enroll another environment".

---

## Fase 5: validação e primeiro uso

1. A mensagem final do `fusion login` deve confirmar a gravação do cache. **Não** basta a página do navegador.
2. Peça ao agente: *"Introduce me to FSCR and explain what I can do with it."* (rota de onboarding).
3. Inicie a implementação: *"Start an Oracle Fusion implementation for <objetivo>"*. O agente usa o [implementation router](../../router/implementation-router/SKILL.md), cria `project/<id>` a partir de `project/_template` e segue os gates de aprovação.
4. Dúvidas de validação/prevalidação: [validation rules FAQ](../../knowledge/validation-rules/README.md).

### Checklist final

- [ ] Pod em 26D com o CWB mínimo das skills planejadas
- [ ] `ORA_HRC_DL_ENABLE_FSCR = Y` (Site)
- [ ] Usuário com os duties de Run Book, Integration Specialist, os privilégios de import CX/FSM e os papéis funcionais
- [ ] Mobile Application **ativa**, com Authorization Code e o callback `127.0.0.1:8765`
- [ ] Os 4 escopos obrigatórios e os opcionais do projeto (incluindo `erp_scope`, se houver ERP SLA/FAH/Workflow)
- [ ] Usuário ou grupo atribuído (se "Enforce grants" estiver ativo)
- [ ] `fusionEnv.properties` preenchido e protegido com `skip-worktree`
- [ ] Python 3.11+ e agente aberto na raiz do repositório
- [ ] `fusion login` concluído com cache gravado
- [ ] Primeiro projeto criado via router

---

## Solução de problemas

| Sintoma | Causa provável | Próximo passo |
|---|---|---|
| Propriedade ausente ou em branco | Serviço sem escopo/base URL | Preencha a propriedade do serviço (tabela da Fase 3) |
| Client/ambiente não enrolado, ou origem divergente | `environment`/`clientId`/URL diferentes do enrollment | Refaça o enrollment com `--replace` pelo agente. Nunca edite a política manualmente |
| `redirect_uri mismatch` | Barra, porta ou host diferentes | Compare caractere a caractere com o IAM |
| Login negado com "Enforce grants" ativo | Usuário não atribuído | Admin atribui o usuário ou grupo nas abas Users/Groups |
| `invalid_scope` | Escopo copiado errado (barra final) ou recurso não adicionado | Copie de novo de *OAuth configuration* |
| `invalid_client` | Client ID errado (usou o Application ID?) ou app inativo | Confira o *General Information* e o status Active |
| Navegador não volta / timeout de 300 s | Agente roda em máquina remota, porta 8765 ocupada ou firewall | Rode o agente localmente e libere a porta 8765 |
| API 401/403 com token válido | Faltam papéis ou data access no Fusion | Trate como auth/authz e revise os papéis da Fase 0.3 |
| Skill ERP SLA/FAH falha com o pod em 1106 | CWB insuficiente | Aplique o 1218 |

Classes de falha do repositório (use-as nos diagnósticos): *input validation, catalog mismatch, auth/authz, transport/environment, Fusion API, process timeout, process failed, artifact persistence, approval blocker*.

---

## Regras de segurança (resumo do AGENTS.md)

- Nunca guarde segredos, tokens ou chaves no repositório ou em `project/`. O cache de token fica fora do repositório.
- Exports FSM ficam em `project/<id>/exports/` e **não** são versionados.
- Ações externas só acontecem pelo workflow roteado (router → skill → gates de aprovação). Um navegador, uma chamada REST direta ou o próprio `fusion login` não servem de atalho para executar configuração.
- Não há rollback automático no Fusion: confirme o ambiente-alvo antes de executar.

## Veja também

- [Novidades da release 26D (18/12/2026)](01-novidades-26D-1218.md)
- [Vídeos e referências oficiais](03-videos-e-referencias.md)
- [Apresentação interativa](apresentacao-ativacao-fscr.html)
