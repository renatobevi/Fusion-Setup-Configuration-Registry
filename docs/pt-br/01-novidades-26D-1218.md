# Novidades: FSCR 26D, atualização de 18/12/2026

> Sincronização feita em **20/12/2026**: `7cc94a6c` (release de 07/12) → `c2a9694d` (upstream `oracle/main`, PR oracle#31, commit `109435cf`).
> Escala da mudança: **5.905 arquivos**, +1.064.279 / −62.731 linhas (a maior parte é conteúdo de pilar ERP e HCM).
> Voltar ao [índice](README.md) · [Guia de ativação](02-guia-ativacao-fscr.md)

## 1. O que muda para quem já usa (ações obrigatórias)

| # | Mudança | Ação |
|---|---|---|
| 1 | **CWB mínimo agora varia por skill.** ERP SLA, FAH e Workflow exigem **1218**; SCM Transit Times e Copy Inventory Org, **1211**; Payroll, **1204**; as demais, **1106** | Verifique o patch level do pod antes de usar essas skills |
| 2 | **Nova propriedade `erp_scope`** e novo serviço de login `--service erp` | Adicione o recurso/escopo **ERP** à Mobile Application e preencha `erp_scope=` no `fusionEnv.properties`, se for usar ERP |
| 3 | **Export/compare FSM não exige mais Run Book** ([prerequisites.md](../../shared/setup-export/fsm-csv-export/references/prerequisites.md)) | Nenhuma ação. Exports e comparações rodam sem Run Book ativo; imports continuam exigindo o `core.data-loader` e o Run Book |
| 4 | **`core/security/trusted_module.py`** (novo): carrega módulos somente de um checkout "confiável" (sem escrita de grupo/outros; ACLs no macOS; ACLs no Windows) | Evite clonar em pastas compartilhadas ou com permissão 777. Em Linux/macOS: `chmod -R go-w` no checkout |

## 2. Novidades por camada

### Core

- **Auth:** serviço `erp` em `OAUTH_SERVICE_CONFIG` (`fusion_auth.py`), com `erp_scope` na documentação de onboarding (properties, IAM e PKCE).
- **Run Book:** depois do `assignRunbook`, quando o retorno é `RunBookAssignmentId`, o sistema faz *polling* em `workerJourneys/action/getJourneyAllocationDetails` (a cada 2 s, por até 10 min) até sair de `ORA_CHK_PENDING`. Em estados terminais diferentes de sucesso, pede confirmação antes de reutilizar um Run Book existente e nunca repete a criação.
- **Data Loader:** suporte a **scope overlays** (ex.: país/legislação) via `task-hook data-load --scope <label>`. O escopo fica preso ao preview aprovado e uma troca exige nova validação e aprovação. O dashboard HTML template e o `data_loader_visual.py` foram removidos e o relatório (`data_loader_report.py`) foi reescrito.
- **ESS Job Submitter:** o refresh de token acontece apenas em leituras (status/recentes). **O POST de submissão nunca é repetido.** O arquivo `--output` é sempre gravado e fechado antes do exit code.
- **Artifact registry:** `project_export_storage.py` foi removido. A gravação de exports foi simplificada em `project_artifact_paths.py`.

### Shared

- **Setup export/import/compare:** todas as skills de `shared/setup-export`, `shared/setup-import` e `shared/baseline-assessment/setup-compare` ganharam seções de propósito e prerequisitos explícitos. O export task-level gera por padrão um **pacote template/spec**; os dados atuais de setup só saem quando pedidos explicitamente.
- **FSM opt-in** (`fsm_set_optin_engine.py`) e **fscr_context.py**: ajustes de contexto.

### Schemas e governança

- `schemas/skill-overlay.schema.json` (**novo**): define *scope overlays* (`kind: scope_overlay`, `extends`, `scope`, `composition`) que estendem uma skill-base por escopo (ex.: localização de país).
- `schemas/skill-manifest.schema.json`: novo campo `scope_overlays` (mapa escopo → `*/SKILL.overlay.md`). Ele só vale para skills de pilar com `task_code` e `parent_skill_id`.

### Pilares (SKILL.md: 1.309 → 1.557)

| Pilar | Antes | Agora | Destaques |
|---|---|---|---|
| **ERP** | 230 | **461** | **Project Financial Management** (+73: billing, costing, foundation, capital projects, control, internal billing), **Financials** (+99: GL, Revenue Mgmt, Expenses, Cash Mgmt, Transaction Tax, Receivables, Payables, Fixed Assets, Intercompany, Collections, Legal Structures), **Project Execution** (+25), **Grants Management** (+16), **Fusion Accounting Hub / Accounting Transformation** (+15, com `transformation-source-export`) |
| **HCM** | 457 | 461 | Novas skills em **Talent Review** (+10), **Learning** (+15, com reorganização: 38 arquivos removidos de learning-catalog), **Succession & Talent Pool** (+5), **Pulse Survey**, Benefits, Payroll (reestruturação de payroll-common e cost-accounting) |
| **SCM** | 280 | 293 | **Procurement**: Organization Structures, Procurement Foundation, FOB/Freight Terms lookups, Purchasing Messages, Channel Messages, aprovações de Work Confirmation; **Suppliers** (+3); Order Management |
| **CX** | 210 | 210 | Somente revisões de conteúdo (Sales, CDM, CPQ, Field Service, Service, Subscriptions) |

### Catálogos de conhecimento

- `knowledge/.../offering-functional-area-task-catalog.json`, `setupTasksAll.json` e `setupTasks_supplement.json` foram atualizados (novas tarefas FSM mapeadas para as skills novas).

## 3. Divergências encontradas (para acompanhamento)

| Tema | Fonte A | Fonte B | Recomendação |
|---|---|---|---|
| Patch mínimo | Readiness 26D: *WMP de 16/10/2026* | README 18/12: *CWB 1106/1204/1211/1218 por skill* | Seguir o README (mais novo e mais restritivo) |
| `fusionEnv.properties` versionado | AGENTS.md: não guardar valores de produção em arquivos rastreados | O arquivo é rastreado pelo Git | Usar `git update-index --skip-worktree` ou `--properties` com um arquivo fora do repositório |

## 4. Estado do fork

| Item | Status |
|---|---|
| `upstream` (oracle) adicionado e buscado | ✅ `upstream/main = c2a9694d` |
| `main` local e branch de trabalho (`claude/amazing-faraday-ermv79`) | ✅ fast-forward para `c2a9694d` |
| Push para `origin` (seu fork no GitHub) | ✅ `origin/main = c2a9694d` (sincronizado com a Oracle) e branch de documentação enviado (resolvido depois de vincular o app Claude do GitHub) |
| Branch `upstream/26D` | Igual ao conteúdo de `109435cf`; nenhuma pendência |
| Branch dependabot upstream | `cryptography-50.0.0` em `learning-resources` (ainda não mesclado pela Oracle) |
