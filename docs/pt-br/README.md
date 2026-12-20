# Documentação em português: FSCR

Material de apoio criado no fork para a equipe. **Não substitui** a documentação canônica da Oracle (`core/getting-started/onboarding/`, `README.md` e `AGENTS.md`). Em caso de divergência, vale a fonte canônica.

| Documento | Conteúdo |
|---|---|
| [01-novidades-26D-1218.md](01-novidades-26D-1218.md) | O que mudou na sincronização com a release de 18/12/2026, ações obrigatórias e estado do fork |
| [02-guia-ativacao-fscr.md](02-guia-ativacao-fscr.md) | **Guia de ativação passo a passo** (6 fases), com checklist e troubleshooting |
| [03-videos-e-referencias.md](03-videos-e-referencias.md) | Vídeos oficiais e da comunidade, documentação Oracle e roteiro para um vídeo interno |
| [apresentacao-ativacao-fscr.html](apresentacao-ativacao-fscr.html) | Fluxo interativo: fases clicáveis, animação do login PKCE e capturas oficiais. Abra no navegador a partir desta pasta |
| Apresentação (slides) | Deck de 15 slides em claude.ai (privado até ser compartilhado), exportável para PPTX/PDF: <https://claude.ai/artifact/2CtffEjSXrxE7ten2FXNLX> |

## Como manter atualizado

A cada nova release da Oracle (`upstream/main`):

1. `git fetch upstream` e `git log --oneline main..upstream/main`
2. `git diff --stat main upstream/main -- README.md core/auth core/getting-started` (mudanças de ativação)
3. Atualize `01-novidades-*.md` (crie um arquivo por release) e revise as tabelas de CWB e escopos em `02-guia-ativacao-fscr.md`.
