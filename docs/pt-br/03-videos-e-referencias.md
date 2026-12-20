# Vídeos e referências: preparação e configuração do FSCR

> Pesquisa feita em 20/12/2026. Voltar ao [índice](README.md) · [Guia de ativação](02-guia-ativacao-fscr.md)
>
> **Resumo honesto:** até esta data, **não encontrei um vídeo oficial da Oracle que mostre passo a passo a criação da Mobile Application e do `fusionEnv.properties`.** Os vídeos oficiais são de anúncio e demonstração. Para o passo a passo, a fonte oficial é o documento Word *OAuth Setup for FSCR 26D* que vem no repositório, com 15 capturas de tela. Este guia e a [apresentação](apresentacao-ativacao-fscr.html) seguem esse documento.

## Vídeos oficiais da Oracle

| Vídeo | Onde | Conteúdo | Uso recomendado |
|---|---|---|---|
| Keynote de **Chris Leone** na Oracle AI World (anúncio do FSCR, a partir de 39:07) | [Customer Connect: FSCR takes the stage](https://community.oracle.com/customerconnect/discussion/984104/fscr-takes-the-stage-watch-chris-leone-introduce-a-new-chapter-for-fusion-implementations) | Visão e proposta de valor | Abertura de apresentação executiva |
| **Demo do FSCR** no post *New: Fusion Claw, Fusion Companion, and FSCR* | [Oracle Fusion Insider](https://blogs.oracle.com/fusioninsider/introducing-fusion-claw-fusion-companion-and-fscr) | Demonstração do agente executando skills | Mostrar o "como funciona" |
| Replay do partner briefing *Introducing Fusion Setup and Configuration Registry* | Citado em [Introducing FSCR: from spreadsheets to Fusion setup](https://blogs.oracle.com/fusioninsider/introducing-fscr-from-spreadsheets-to-fusion-setup) | Briefing técnico para parceiros | Capacitação da equipe |

> Os posts do blog e do Customer Connect não puderam ser lidos automaticamente (403/503). Os títulos e as descrições vêm dos resultados de busca. Confirme o conteúdo e a duração ao assistir.

## Vídeos da comunidade (não oficiais)

| Vídeo | Canal | Observação |
|---|---|---|
| [Oracle FSCR Fusion Presentation (Nov 2026)](https://www.youtube.com/watch?v=lYvm8fcS77g) | SpearMC Consulting | Apresentação de parceiro |
| [Oracle Fusion FSCR Explained: How AI Agents Automate Fusion Implementation](https://www.youtube.com/shorts/YstNFacRfc0) | Oracle Cloud TechSupper (Ankur) | Short introdutório |

## Documentação oficial

- [Readiness 26D: Fusion Setup and Configuration Registry](https://docs.oracle.com/en/cloud/saas/readiness/common/26d/common26d/26D-common-wn-f52522.htm): pré-requisitos (26D + WMP, `ORA_HRC_DL_ENABLE_FSCR=Y`, Mobile Application, enrollment).
- [Press release: AI World, 26/10/2026](https://www.oracle.com/news/announcement/ai-world-oracle-introduces-ai-agent-ready-fusion-applications-setup-and-configuration-to-speed-implementations-2026-10-26/)
- [OCI IAM: Adding a Mobile Application](https://docs.oracle.com/en-us/iaas/Content/Identity/applications/add-mobile-application.htm)
- [OCI IAM: Authorization Code Grant Type](https://docs.oracle.com/en-us/iaas/Content/Identity/api-getstarted/AuthCodeGT.htm)
- [Fusion: Configure OAuth (endpoints `/oauth2/v1/*`)](https://docs.oracle.com/en/cloud/saas/applications-common/26b/oaext/configure-oauth.html). O link do repositório aponta para a 26B; verifique se já existe a versão 26D.
- [Customer Connect: categoria FSCR](https://community.oracle.com/customerconnect/categories/fusion-setup-and-config-registry): dúvidas de uso. Defeitos vão para GitHub Issues do repositório oficial; problemas do produto Fusion, para o Oracle Support.

## Material de parceiros e comunidade (leitura complementar)

- [Kovaion: Fusion Setup, Reimagined](https://www.kovaion.com/blog/how-fscr-brings-ai-to-implementations/): walkthrough com Codex até o login no navegador.
- [Birlasoft: AI Agents for Oracle Fusion Setup, our FSCR POC](https://www.birlasoft.com/articles/requirements-verified-fusion-setup-oracles-fscr-showed-us-means-systems-integrators). ⚠️ Usaram um JWT com certificado próprio porque o pod de demo não tinha a rota OAuth no navegador. **Não é o caminho suportado** pelo FSCR 26D atual (PKCE com Mobile Application).
- [Substack: FSCR in Practice, PPM requirements with AI](https://arpitpaliwaloracleaierp.substack.com/p/oracle-fusion-fscr-in-practice)
- [GitHub morad1998/fscr-procurement-runbook](https://github.com/morad1998/fscr-procurement-runbook): runbook comunitário de Procurement.

## Sugestão de roteiro para gravar um vídeo interno (lacuna identificada)

Como não há vídeo oficial do passo a passo, uma gravação interna de cerca de 12 min cobre o tema:

1. (1 min) O que é o FSCR e a arquitetura em camadas: router, core, shared, pillars, project.
2. (2 min) Pré-requisitos no Fusion: patch/CWB, profile option e papéis.
3. (4 min) Console OCI: criar a Mobile Application, Authorization Code, callback, os 4 escopos, `erp_scope` e Activate.
4. (2 min) `fusionEnv.properties` e `skip-worktree`.
5. (2 min) `fusion login`: enrollment, navegador e confirmação do cache.
6. (1 min) Primeiro prompt de implementação via router.
