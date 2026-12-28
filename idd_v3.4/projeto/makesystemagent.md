# makesystemagent.md — Registro Consolidado de Alterações por Agentes

**Projeto:** Hub Central de Gestão e Integração de Marketplaces — painel multi-tenant de catálogo, preços, estoque e pedidos
**Versão do modelo:** 3.4 (Documento ④, alinhado ao `agent_instructions_django.md` v3.4)
**Papel deste documento:** registro único, contínuo e obrigatório das alterações feitas no projeto por agentes de IA ou por pessoas. É o **ponto de partida** de cada nova sessão: o próximo agente continua de onde o anterior parou.
**Posição na hierarquia:** complementa o `agent_instructions_django.md` (Doc ①) e seu Anexo ①-A (`cabeçalho de segurança.md`), o `project_spec.md` (Doc ②), o `regras_de_negocio.md` e o caderno de decisões `projeto/design/`. Não os substitui nem afrouxa nenhuma regra deles: **este documento não cria regras**, aplica as do Doc ① (§7.8 e §7.9).
**Criado em:** 2026-12-27

---

## 1. Regra RA-001 — Registro obrigatório e fechamento de ciclo

> **Toda alteração feita por qualquer agente DEVE ser registrada neste arquivo ao término do trabalho, e o ciclo Git DEVE ser fechado quando o responsável pedir. Assim, todo agente começa do ponto de partida do outro.**

### 1.1. Ao iniciar uma sessão

1. Ler **este arquivo primeiro**, inclusive em projeto novo. Sem a entrada #001 no §6, criá-la antes de qualquer outra alteração. Depois, nesta ordem:
   - `agent_instructions_django.md` e `cabeçalho de segurança.md` (em `padrao/`);
   - `project_spec.md` e `regras_de_negocio.md`;
   - `projeto/design/readme.md` (índice de ADRs);
   - os `README.md` das apps afetadas.
2. Partir do **§2 Ponto de Partida Atual** e da **entrada mais recente do §6**.
3. Não reabrir decisões sem motivo explícito do responsável. Elas estão no **§3** e em `projeto/design/`.
4. Conferir com o repositório (`git status`, `git log --oneline -5`, branch atual). Se houver divergência, **prevalece o repositório**: registrar a divergência numa entrada nova antes de seguir.
5. Responder sempre em **português do Brasil**, de forma direta.

### 1.2. Ao terminar qualquer alteração

1. Registrar uma **entrada nova no §6** (modelo no §5) e atualizar o **§2**. Código, documentação, configuração, dependências, migrações, estáticos, templates e testes: tudo conta como alteração.
2. A entrada vai **no mesmo commit/PR** da alteração. Hash, PR e merge que só existem depois vão na entrada seguinte.
3. **Decisão estruturante ou gatilho obrigatório** (Doc ① §7.9): o ADR em `projeto/design/` e o índice vão no mesmo commit/PR. O ADR registra o que se decidiu, **o que foi ajustado e como foi programado**, e a entrada aqui cita o ADR.
4. **Git** (Doc ① §6 e §7):
   - Trabalho sempre em branch `tipo/descricao-kebab-case`. **Nunca commitar nem dar push direto no `main`**: o `main` só recebe merge.
   - Commit, push, PR e merge **só quando o responsável pedir**.
   - Mensagem em Conventional Commits, em português, **sem `Co-Authored-By`, sem "Generated with …" e sem menção ao agente**, em commits e PRs. Autor: a identidade Git já configurada; não alterar `git config`.
   - Passo não executado: `N/A — motivo` ou `Pendente — motivo`.

### 1.3. Restrições permanentes

- Operações destrutivas (`push --force`, `reset --hard`, `rebase`, `commit --amend`, `branch -D`, apagar `.env`, `db.sqlite3` ou `.venv`) exigem confirmação explícita (Doc ① §7.2).
- **O registro só cresce:** correção vira entrada nova que cita a anterior.
- **Nunca registrar** segredos, senhas (inclusive **temporárias**), tokens, chaves, códigos de 2FA ou de recuperação, dados pessoais ou dados reais de cliente.
- Nunca commitar `.env`, `db.sqlite3`, `media/`, logs ou cópias de banco com usuários.
- **Uma sessão por vez nesta pasta.** Para trabalho paralelo, usar um `git worktree` separado.
- Download de arquivos (fontes, bibliotecas) e dependência nova só com autorização (Doc ① §7.7).
- **Produção ou desenvolvimento:** o agente inspeciona e sugere; só o usuário decide se o pacote entra no `requirements.txt` ou apenas no `requirements.dev.txt` (Doc ① §3.2 e §7.7).
- Restrições próprias do projeto:
  - **Repositório público:** não detalhar aqui falha ainda aberta.
  - Todo arquivo de código traz o cabeçalho de IA exigido pela disciplina (`scripts/check_ai_header.py`, ADR-014).
  - ADR mantém a seção **Alternativa Descartada**.

---

## 2. Ponto de Partida Atual

> Atualizar a cada entrada nova. É a primeira coisa que o próximo agente lê.

| Item | Valor |
| :--- | :--- |
| Última atualização | 2026-12-27 — Claude Code (Opus 5.6), entrada #028 |
| Fase | Adoção do padrão v3.4 **concluída** em 27/12/2026 (#023); itens de publicação adiados |
| Repositório Git | `web3-fatec-olimpia-2026-2/hub_central_marketplace` (público). `main` em `fc082d9`, com o v3.4, a #026 e a #027 mesclados nos três repositórios |
| Branch atual / PR aberto | `branch/adr-014` / nenhum |
| Ambiente | WSL 2, Django 6.1.4, `.venv` e `.env` locais; SQLite local |
| Testes (linha de base) | `pytest`: 469 aprovados, com e sem `.env`. Com `DEBUG=True` ou `REDIS_URL`, `check` sem erros; `makemigrations --check` sem mudanças |
| Segurança externa | Pendente de endereço público; cabeçalhos conferidos localmente com gunicorn (#019) |
| Decisões pendentes do responsável | Só na publicação: provedor de e-mail e KMS; itens **[PREENCHER]** do `project_spec.md` (§3.4) |
| Próximo passo recomendado | Receber o cancelamento feito no marketplace e devolver as unidades (RN-05) |
| Recomendação opcional, fora do v3.4 | CI reprovar também por linter, auditoria de pacotes e cobertura; decidir com a equipe |

### 2.1. Marcos (`project_spec.md` §1.8)

| Marco | Entrega | Status |
| :-: | :--- | :--- |
| Sprints 1 a 3 | Ver o `project_spec.md` §1.8 | Ver o `README.md` |
| Padrão v3.4 | Documentação | Concluída, em revisão |
| Padrão v3.4 | Código (§4) | Concluída em 27/12/2026 (#023); itens de publicação adiados |

### 2.2. Onde está o quê

| Caminho | Conteúdo |
| :--- | :--- |
| `apps/` | `core`, `accounts`, `site`, `tenancy`, `marketplaces`, `catalogo`, `anuncios`, `pedidos`, `financeiro` e `mockar_dados` |
| `projeto/design/` | Caderno de decisões: índice e ADRs |
| §7 deste arquivo | Os commits anteriores, um a um, com o ADR relacionado |
| `projeto/project_spec.md` · `projeto/regras_de_negocio.md` | Especificação (Doc ②) e regras de negócio |
| `padrao/` | Docs ①, ①-A e ③, LNLN e temas; não editar no projeto |
| `projeto/manuais/` · `projeto/planos/` · `projeto/referencias/` | Manual do lojista, planos e material da API do Mercado Livre |

---

## 3. Decisões compiladas

### 3.1. Baseline herdado do Doc ① v3.4 (não é ADR; não reabrir)

Valem sem registro próprio:

- UUIDv4 nas rotas. LNLN em toda entidade com ID, para as pessoas lerem e digitarem, nunca na rota; busca pelo corpo da requisição, com limite e alerta (Doc ① §10.4 e §19.4).
- Argon2id com salt e pepper: `.env` no desenvolvimento, KMS em homologação e produção. Demais segredos em cofre fora do desenvolvimento.
- `django-ratelimit` com falha fechada; login por conta + rede, contando só as falhas; IP por uma única função (`core/rede.py`).
- 2FA TOTP obrigatória para **todos os usuários**, com módulo próprio (segredo cifrado e códigos só em hash). Desligável só em desenvolvimento local (`MFA_OBRIGATORIA=False` com `DEBUG=True`).
- Recuperação de senha:
  - **Modo A**, por e-mail, via `django-anymail`;
  - **Modo B**, por usuário com privilégio, com **senha temporária gerada na troca** e válida por 24 h;
  - link de redefinir senha válido por 15 min.
- Troca obrigatória no primeiro acesso.
- Expiração do login 480/60 min, com retomada só pela senha após inatividade. Com API: token de acesso de 15 min e refresh token conforme o Doc ① §18.2.
- Kit de erros 400/401/403/404/429/500 com destinos configurados.
- Ordem **401 → 403 → 404** (autenticação ≠ autorização).
- Bateria de segregação IDOR/BOLA com sentinelas.
- Validação no Front e no Back com teste de paridade.
- Todo campo limitado, com **teto padrão de até 5 MiB**, e rate limit contra ZipBomb.
- Cookies `HttpOnly` com prefixo `__Host-`.
- Cabeçalhos com meta A+, CSP com nonce e CORS fechado.
- Tenancy `single` (neste projeto: `row`, ADR-003).
- Dependências separadas: `requirements.txt` (produção) e `requirements.dev.txt` (desenvolvimento).

Desvio só por exceção no Doc ② §10.2 ou por ADR.

### 3.2. Decisões arquiteturais (ADRs em `projeto/design/`)

Resumo do estado de cada ADR. O texto completo (contexto, decisão, implementação, consequência e commit) fica no próprio ADR, e o índice `projeto/design/readme.md` é a fonte única da lista.

| ADR | Decisão | Padrão / tema | Commits que a implementam | Status atual |
| :-: | :--- | :--- | :--- | :--- |
| [ADR-001](design/adr-001-decisao-de-projeto.md) | Definição da Arquitetura do Sistema e Escopo de Domínio [Hub Inteligente de Marketplaces] | Bounded Contexts / Modular Monolith | `04d3422`, `5823a34` | Em vigor |
| [ADR-002](design/adr-002-validacao-regras-de-negocio.md) | Localização e Estratégia de Validação de Invariantes de Domínio no Model (Preço e Estoque Físico) | Model Validation (`clean`) vs @property vs Forms | `4a4bbda`, `c2ae6bf` | Em vigor |
| [ADR-003](design/adr-003-isolamento-multi-tenant-e-rbac.md) | Arquitetura de Isolamento Multi-tenant e Controle de Acesso Baseado em Funções (RBAC Granular) | Multi-tenancy Lógico e Controle de Acesso | `f49ce26`, `c2ae6bf` | Em vigor |
| [ADR-004](design/adr-004-seguranca-e-criptografia-de-credenciais-oauth.md) | Proteção Criptográfica de Tokens OAuth 2.0 e Segredos em Repouso | Criptografia Simétrica Fernet vs Hashing | `ec569dc`, `476a938` | Em vigor |
| [ADR-005](design/adr-005-padrao-strategy-para-conectores-de-marketplaces.md) | Adoção do Padrão de Projeto Strategy e Factory para Conectores de Marketplaces | Strategy Pattern + Factory Method | `f3d40a3`, `2ec1349`, `8284bc8` | Em vigor |
| [ADR-006](design/adr-006-padrao-observer-signals-sincronizacao-estoque.md) | Padrão Comportamental Observer via Django Signals para Propagação Reativa de Estoque | Observer Pattern (Publish-Subscribe) | `8284bc8`, `06d7a33`, `fe29593` | Em vigor |
| [ADR-007 (trava de limite)](design/adr-007-padrao-trava-de-limite-guardrail-sincronizacao.md) | Padrão de Trava de Limite (*Guardrail*) na Sincronização de Preços e Prevenção de Zeramento em Lote | — | `8284bc8`, `e792dbb` | Em vigor |
| [ADR-007 (circuit breaker)](design/substituidos/adr-007-padrao-circuit-breaker-resiliencia-api.md) | Padrão de Resiliência Circuit Breaker na Sincronização de Preços e Prevenção de Zeramento em Lote | Circuit Breaker Pattern | `8284bc8`, `e792dbb` | Substituído pela revisão (Trava de Limite) |
| [ADR-008](design/adr-008-idempotencia-transacoes-atomicas-webhooks.md) | Idempotência Estrita, Transações Atômicas (Unit of Work) e Lock Pessimista na Ingestão de Webhooks de Vendas | Idempotency Key + Pessimistic Locking | `2ec1349`, `63d516f`, `60179f5`, `9faf0ac` | Em vigor |
| [ADR-009 (N:M)](design/adr-009-tabela-n-m-anuncio-composicao-nao-composite-gof-recursivo.md) | Modelagem de Kits e Anúncios Comerciais: Relacionamento N:M com Entidade Associativa (Lista de Componentes de um Nível), e não Composite GoF Recursivo | — | `56d4a7f`, `259a925`, `acb7f7f`, `c5981a0` | Em vigor |
| [ADR-009 (composite)](design/substituidos/adr-009-padrao-composite-anuncios-e-kits-produtos.md) | Padrão Estrutural Composite e Modelagem de Kits de Produtos vs. Anúncios Comerciais Desacoplados | Composite Pattern (Composições N:M) | `56d4a7f`, `259a925`, `acb7f7f`, `c5981a0` | Substituído pela revisão (N:M) |
| [ADR-010](design/adr-010-motor-inteligencia-financeira-precificacao.md) | Motor de Inteligência Financeira e Simulação de Margens Desacoplado do Catálogo Físico | Domain Service / Separação de Custos | `86a17d2` | Em vigor |
| [ADR-011 (estado derivado)](design/adr-011-padrao-estado-derivado-status-consolidado-anuncios.md) | Padrão de Estado Derivado (*Derived State*) com Agregação de Status para Ciclo de Vida e Sincronização Dinâmica de Anúncios | — | `34f5b3f`, `a7463b4`, `fe29593` | Em vigor |
| [ADR-011 (state)](design/substituidos/adr-011-padrao-state-maquina-estados-ciclo-anuncios.md) | Padrão Comportamental State (Máquina de Estados) para Ciclo de Vida e Sincronização Dinâmica de Anúncios | State Pattern (Finite State Machine) | `34f5b3f`, `a7463b4`, `fe29593` | Substituído pela revisão (Estado Derivado) |
| [ADR-012](design/adr-012-mocking-modo-hibrido-feature-flags.md) | Camada de Mocking, Modo Híbrido e Feature Flags para Simulação de Ambiente e Alternância OAuth | Feature Toggle Pattern / Mocking | `1baa5b9`, `bee4786`, `745f074` | Em vigor |
| [ADR-013 (segurança)](design/adr-013-seguranca-defensiva-apresentacao-governanca.md) | Segurança Defensiva na Camada de Apresentação, Prevenção de Information Leakage e Governança de Código | Hardening Anti-Leakage / AI Governance | `d58cc2e`, `7aa267f`, `5dedfaa`, `2a6a90a`, `a4b7c89` | Em vigor |
| [ADR-014 (ergonomia)](design/adr-014-ergonomia-operacional-e-acessibilidade.md) | Ergonomia Operacional e Acessibilidade | Design System Acessível (WCAG 2.1) | `5dedfaa`, `a4b7c89`, `2a6a90a` | Em vigor; mesma decisão do ADR-022 |
| [ADR-015 (service)](design/adr-015-extrair-service-da-view-anuncio-toggle-ignorar.md) | Extrair um Service da view AnuncioToggleIgnorarView | Domain Service Pattern / Separação de Camadas | `5511bdd`, `1c0ff41` | Em vigor (#024) |
| [ADR-016](design/adr-016-nao-adocao-padrao-mvvm-django-mvt.md) | Decisão de Não Adoção do Padrão MVVM (Uso Nativo de Django MVT) | MVVM (Não aplicado — MVT/HTMX) | `7d35b3a` | Em vigor |
| [ADR-017](design/adr-017-adocao-padrao-adapter-conectores-e-mongodb.md) | Formalização do Padrão Adapter nos Conectores Externos e MongoDB | Adapter Pattern (Semi-implantado) | `7d35b3a` | Em implantação |
| [ADR-018](design/adr-018-adocao-padrao-facade-orquestracao-servicos.md) | Formalização do Padrão Facade sobre a Camada de Serviços | Facade Pattern (Semi-implantado) | `7d35b3a` | Em implantação |
| [ADR-019](design/adr-019-nao-adocao-padrao-decorator-gof-python.md) | Decisão de Não Adoção do Padrão Decorator (GoF) e Delimitação em Python | Decorator GoF (Não aplicado — Python/Django) | `7d35b3a` | Em vigor |
| [ADR-020 (antigo 013b)](design/adr-020-blindagem-erros-camada-apresentacao.md) | Blindagem de Erros | Hardening Defensivo / Sanitização HTTP | `d58cc2e` | Em vigor |
| [ADR-021 (antigo 014b)](design/adr-021-governanca-codigo-e-conformidade-ia.md) | Conformidade Acadêmica e Governança de Código (Uso Nível 2 de IA) | Diretrizes FATEC / Autoria Híbrida | `7aa267f` | Em vigor |
| [ADR-022 (antigo 015b)](design/adr-022-ergonomia-operacional-temas-e-grid.md) | Arquitetura de Apresentação, Temas Visuais e Ergonomia Operacional | Client-Side Storage / Grid Responsivo | `5dedfaa`, `2a6a90a`, `a4b7c89` | Em vigor |

**Numeração (27/12/2026):** cada número tem um só arquivo. As versões anteriores de 007, 009 e 011 estão em `design/substituidos/`, e os antigos 013b, 014b e 015b são os ADRs 020, 021 e 022 (DT-01). O teste do caderno está em `apps/core/test_caderno_design.py` (entrada #022).

#### Conferência dos ADRs com os commits (27/12/2026)

Comparados: os commits citados em cada ADR, o que eles alteraram e o código no `7d35b3a`. Todos os commits citados existem. As divergências abaixo foram **corrigidas** na entrada #024 (DT-06), sem mudar nenhuma decisão. A tabela fica como histórico.

| ADR | Divergência encontrada | Correção sugerida |
| :--- | :--- | :--- |
| ADR-004 | Cita a variável `FERNET_KEY`; o código usa `FIELD_ENCRYPTION_KEY` | Trocar o nome no texto |
| ADR-005 | Atribui a criação de `BaseMarketplaceConnector` ao `2ec1349`; a classe nasceu no `f3d40a3` | Citar também o `f3d40a3` |
| ADR-006 | O commit principal `06d7a33` faz a propagação, mas sem *signals*; eles entraram no `8284bc8` | Tornar o `8284bc8` o principal |
| ADR-007 (trava de limite) | Hash da revisão ficou como `<hash>` | `ef0e726` |
| ADR-009 (N:M) | Hash da revisão ficou como `<hash>`; `AnuncioComposicao` nasceu no `259a925`, não no `56d4a7f` | `4ba4f38` para a revisão |
| ADR-010 | Atribui os campos de custo ao `c2ae6bf`; eles entraram no `86a17d2` | Citar só o `86a17d2` |
| ADR-011 (estado derivado) | Hash da revisão ficou como `<hash>` | `06fb0f7` |
| ADR-012 | Cita `apps/core/mockar_dados.py`, que nunca existiu | `apps/mockar_dados/` |
| ADR-013 e ADR-020 | Citam `templates/500.html`, que nunca foi criado, e `core/tests.py`, hoje em `apps/core/tests.py` | Criar a página na etapa de código e corrigir o caminho |
| ADR-014 (ergonomia) | Campo Commit em branco; o índice cita o `6313d49`, que só criou o `decisoes.md` | Candidatos: `5dedfaa`, `2a6a90a` e `a4b7c89` (os do ADR-022) |
| ADR-015 (service) | Decisão planejada; a view ainda concentra a regra | Implementar ou manter como planejado |
| ADR-016 a ADR-019 | Não citam hash | O texto entrou no `7d35b3a` |

Nos demais (001, 002, 003 e 008), não apareceu divergência. A conferência cobre arquivos, nomes e origem do código; não substitui a revisão da regra de cada decisão.

### 3.3. Decisões de produto (do responsável)

Decisões menores, sem gatilho de ADR.

| ID | Decisão | Data | Onde |
| :-: | :--- | :-: | :--- |
| DP-01 | Toda a documentação, inclusive `docs/` e os ADRs, fica em `idd_v3.4/projeto/` | 2026-12-27 | Doc ② §0.4 |
| DP-02 | Nomes de documentos em minúsculas **só dentro da pasta IDD**. `AGENTS.md`, `README.md` (raiz e apps), `CONTRIBUTING.md`, `SECURITY.md` e `LICENSE` não fazem parte dela e mantêm o nome convencional (revisa a primeira versão desta decisão) | 2026-12-27 | Doc ① §0.4 |
| DP-03 | LNLN só com o motor em Python; aviso de erro de digitação pelo servidor | 2026-12-27 | Doc ① §10.4 e §19.4 |
| DP-04 | O destino de cada dependência (produção ou desenvolvimento) é decisão do usuário. **Aplicada:** `requirements.txt` só com produção; `requirements.dev.txt` com tudo o que o desenvolvimento precisa (o de produção mais `django-extensions`, `Werkzeug`, `ruff`, `pytest`, `pytest-django`, `pytest-cov` e `pip-audit`) | 2026-12-27 | Doc ① §7.7 |
| DP-05 | Preço vazio significa "a definir" | 2026-12-27 | RN-06 |
| DP-06 | Preço abaixo do custo de aquisição exige confirmação deliberada, não só registro na auditoria | 2026-12-27 | RN-10 |
| DP-07 | A matriz RBAC vale de fato em todos os módulos | 2026-12-27 | Doc ② §6.3 |
| DP-08 | O `USUARIO` não vê a auditoria; os logs de sincronização, sim | 2026-12-27 | `regras_de_negocio.md` §3.3 |
| DP-09 | **Só o `DEV` altera a matriz RBAC; o `ADMIN` consulta.** Motivo: ela é única para todas as lojas. Para dar o controle ao `ADMIN`, é necessário antes desenvolver o RBAC por tenant. **Alternativa preferida:** criar um novo nível de usuário, configurado pelo `DEV` | 2026-12-27 | Doc ② §6.3 e §8.8; Doc ① §17.6 |

### 3.4. Decisões técnicas propostas pelo agente

Propostas em 27/12/2026. **A DT-02 e a DT-03 estão no código; a DT-01 e a DT-05, na documentação. A DT-04 está no código (ADR-023). A DT-06 está nos ADRs.** Cada uma só passa a regra vigente depois de aprovada pelo responsável, codificada e testada. Até lá, vale a coluna "Situação no código" do `regras_de_negocio.md` (§8).

| ID | Decisão | Motivo | Falta fazer |
| :-: | :--- | :--- | :--- |
| DT-01 | **Aplicada (entrada #005).** Um número por ADR: revisões de 007, 009 e 011 ficam com o número, e as versões anteriores vão para `design/substituidos/`; 013b, 014b e 015b viram 020, 021 e 022 | O código já citava 007 e 011 com o sentido da revisão. Nenhum texto foi apagado | Ativar o teste do caderno |
| DT-02 | **Aprovada e implementada (entrada #003), ampliada a todos os módulos.** `USUARIO` pode criar e editar produtos e categorias, só nos campos descritivos; as telas obedecem à matriz RBAC, dentro de um teto fixo | A tela da matriz salvava mudanças que o sistema ignorava | Nada no código |
| DT-03 | **Aprovada e implementada (entrada #002).** Produto sem preço fica com o campo **vazio** ("a definir"), nunca zero, e não pode ser ativado, publicado nem sincronizado | Zero era ambíguo: servia de valor e de "não definido" | Nada. Preço irrisório é tratado pela RN-10 |
| DT-04 | **Aplicada (entrada #008).** Manter o usuário padrão do Django (`auth.User`). Os campos de conta (2FA, senha temporária) ficam em um modelo ligado a ele | Já há migrações aplicadas e usuários gravados; trocar agora obrigaria toda a equipe a refazer o banco | Nada: registrada no ADR-023 |
| DT-05 | **Aplicada (entrada #005).** Numeração única de RF, RN e RNF no `regras_de_negocio.md`, que incorporou o `requisitos.md` | É a numeração citada no código | Atualizar os cartões do Taiga, se a equipe quiser |
| DT-06 | **Aplicada (entrada #024).** Divergências dos ADRs (§3.2): corrigir só os fatos (hash, nome de variável, caminho), sem mudar a decisão | O ADR precisa apontar para o commit certo; a decisão é da equipe | Aplicar as correções da tabela |

**Continua pendente, só o responsável decide:** os itens **[PREENCHER]** do `project_spec.md`.

---

## 4. Fundação técnica (marco M1)

Itens do Doc ① §23.1 e §23.4, feitos **antes da primeira funcionalidade de domínio**. Marque com a entrada do §6 que concluiu cada um. **Neste projeto**, que já existia, cada item será conferido no código na próxima etapa; ☐ significa "ainda não conferido".

| # | Item | Referência | Situação | Entrada |
| :-: | :--- | :--- | :-: | :-: |
| 1 | Usuário customizado (UUID e campos de conta) antes da primeira migração; Argon2id | Doc ① §10.4, §16.1 | ☑ com exceção (ADR-023) | #008 |
| 2 | Baseline de settings; cookies `HttpOnly` (inclusive CSRF) e `__Host-` | Doc ① §12.3, §13.1 | ☑ | #009 |
| 3 | Cabeçalhos de segurança, CSP com nonce (imposta), ordem do `MIDDLEWARE`, CORS fechado | Anexo ①-A | ☑ Falta medir a nota em servidor real | #009 |
| 4 | Kit de erros (400, 401, 403, 403 CSRF, 404, 429, 500) e `ERROS_DESTINO` | Doc ① §20.2, §20.5 | ☑ | #011 |
| 5 | `LoginObrigatorioMiddleware`; autorização declarada; ordem 401 → 403 → 404 | Doc ① §17.2, §17.7 | ☑ `LoginObrigatorioMiddleware` próprio, que responde 401 na API | #011 |
| 6 | `django-ratelimit` (falha fechada, helper de lockout, camadas do login e escopos da §19.4) e `core/rede.py` | Doc ① §19 | ☑ | #011 |
| 7 | Login → 2FA (todos os usuários) → troca obrigatória → home; expiração do login (`SessaoSeguraMiddleware`); helper `entrar()` para os testes | Doc ① §16.2, §16.5, §16.6, §16.8 | ☑ | #008 |
| 8 | Recuperação Modo A (`django-anymail`) e Modo B (senha temporária gerada na troca) | Doc ① §16.3, §16.7, §16.9 | ☑ Falta escolher o provedor de e-mail | #008 |
| 9 | Validação Front × Back, `static/js/validacao.js` e helper de paridade | Doc ① §15.2, §15.8 | ☑ Paridade em `apps/core/test_validacao.py` | #020 |
| 10 | Limites de entrada (`apps/core/limites.py`, *system check* `core.E002`) e `ler_zip_seguro` | Doc ① §15.4, §15.5 | ☑ Sem envio de arquivos, `ler_zip_seguro` não se aplica | #011 |
| 11 | Fixture de segregação A1/A2/A3/B1/S, sentinelas de rotas, de autorização e do LNLN | Doc ① §17.7 | ☑ | #010, #015 |
| 12 | Tema padrão, `/tema.css`, `base.html` como casca fina | Doc ① §11.5 | ☑ Quatro cores, 6 tons e tela Aparência (ADR 024) | #012 |
| 13 | `TENANCY_MODE` declarado; ADR se não for `single`; **nível da matriz RBAC** declarado (de sistema, só o Desenvolvedor altera) | Doc ① §10.6, §17.6, §7.9 | ☑ `row`, ADR-003; matriz de sistema | #021 |
| 14 | `projeto/design/` criado; teste do caderno passando | Doc ① §7.9 | ☑ `apps/core/test_caderno_design.py` | #022 |
| 15 | Antes do primeiro deploy público: CSP imposta, e-mail real (ou Modo A desabilitado), **A+** registrado no §2 | Anexo ①-A §8 | Adiado: não há publicação prevista | #023 |
| 16 | LNLN: motor em `libs/lnln/`, `LNLN_CHAVE` própria, `tipos.json` versionado, `core/codigos.py` e `core/busca_codigo.py` | Doc ① §10.4, §19.4, §21.1 | ☑ | #015 |

---

## 5. Modelo de entrada

```markdown
### [AAAA-MM-DD] #NNN — Título curto

| Campo | Valor |
| :--- | :--- |
| Agente | Nome do agente e modelo / pessoa |
| Solicitação | O que foi pedido, em uma ou duas linhas |
| RF / RN | Ex.: RF-026 · RN-026.10 |
| ADR | Criado, revisto ou citado (ex.: ADR-004, novo), ou "nenhum" |
| Arquivos | Criados / alterados / removidos |
| Migrações / Dependências | Nomes, ou "nenhuma". Para cada dependência: arquivo (`requirements.txt` ou `requirements.dev.txt`) e quem decidiu |
| Segurança | Itens afetados (segregação, paridade, limites, cookies, cabeçalhos, erros), ou "nenhum" |
| Testes | Comando e resultado |
| Branch / Commit | `tipo/descricao` / hash curto, ou `Pendente — motivo` |
| PR / Merge | Link e merge, ou `Pendente — motivo` |

**Resumo:** ...

**Pendências e próximo passo:** ...
```

---

## 6. Registro de alterações (mais recente no topo)

### [2026-12-28] #028 — ADR 014 completo

- **Problema:** "Alternativa Descartada" e "Consequência" tinham só o texto de modelo.
- **Correção:** receberam o texto do ADR 022, que a equipe já havia escrito para a mesma decisão e os mesmos commits. Uma nota no ADR 014 diz isso. Nenhuma decisão nem numeração mudou.
- **Testes:** `apps/core/test_caderno_design.py`, aprovado.
- **Commit:** só documentação, no mesmo commit desta entrada.

### [2026-12-28] #027 — Avisos de marketplace: segredo de exemplo e aviso sem assinatura

- **Segredo de exemplo:** os textos do `.env.example` são públicos e valem como ausentes em todos os segredos do Mercado Livre, da Shopee e do Magalu, inclusive o da aplicação.
- **Aviso sem assinatura no Mercado Livre:** só segue se for de pedido e de conta real e ativa, e o pedido continua sendo confirmado na API. O que é descartado não grava nada no banco.
- **Resposta única a quem não assina:** é sempre a mesma, sem dizer se o pedido, o vendedor ou a conta existem. Aviso assinado continua registrado e com a resposta detalhada.
- **Documentação:** `SECURITY.md`, `README.md` e `arquitetura.md` citavam versão antiga do Django e a biblioteca errada de leitura do `.env`.
- **Pendência:** a tabela de avisos recebidos não tem limpeza automática.
- **Testes:** dois novos e dois ajustados; suíte completa, 469 aprovados.
- **Commit:** `4524da3`.

### [2026-12-27] #026 — Correções da revisão após o merge

- **Endereços aceitos:** sem `ALLOWED_HOSTS` no `.env`, o sistema aceita só a própria máquina. O endereço de túnel saiu do código; quem usa ngrok o declara no `.env`.
- **Simulação de canais:** sem `SIMULAR_ROTAS_MOCK`, fica desligada. O `.env.example` continua ligando no desenvolvimento. Ela só alcança conta fictícia ou token de teste.
- **Quem é barrado pela sessão (401, 403 ou 302):** a resposta não fica em cache e leva os cabeçalhos de segurança. Os middlewares de cabeçalho vêm agora antes dos que respondem sozinhos.
- **Limpeza:** saiu de `apps/financeiro/views.py` a leitura antiga de lista de IPs.
- **Testes:** dois novos, que falham no código anterior. Os que dependiam do ngrok e da simulação agora declaram isso. Suíte completa, 467 aprovados, com e sem `.env`, **sem liberar endereço por fora**.
- **Commit:** `f08b051`.

### [2026-12-27] #025 — Testes que dependiam do .env local

- **Problema:** três testes abrem o sistema em outro processo e usavam as chaves do `.env` de quem os rodava. Na CI não há `.env`, e eles falhavam.
- **Correção:** os testes declaram as próprias chaves, sem valor real. O sistema não mudou.
- **Testes:** os arquivos afetados passaram em uma cópia sem `.env`, com as variáveis da CI.
- **Commit:** `126037b`.

### [2026-12-27] #024 — ADR 015 implementado e fatos dos ADRs corrigidos

- **ADR 015:** a regra de cancelar e reativar a sincronização saiu da tela e foi para `AnuncioCicloService`, em `apps/anuncios/services.py`. O comportamento é o mesmo, e o status e o histórico agora são gravados juntos ou não são gravados.
- **DT-06:** corrigidos nome de variável, caminhos e commits dos ADRs 004 a 007, 009 a 014 e 016 a 020, além do índice. Nenhuma decisão mudou. No ADR 014, os três commits foram aprovados pelo responsável.
- **Pendente da equipe:** as seções "Alternativa Descartada" e "Consequência" do ADR 014 ainda têm só o texto de modelo.
- **Testes:** suíte completa, 465 aprovados.
- **Commit:** `1c0ff41` (código); os ADRs, no commit de documentação seguinte.

### [2026-12-27] #023 — Adoção do padrão v3.4 concluída

- **Decisão do responsável:** encerrar a adoção agora. O provedor de e-mail não será escolhido neste momento, e o sistema não será publicado só para medir a nota A+.
- **Situação:** 15 dos 16 itens do checklist estão prontos. O item 15 fica adiado e volta a ser **obrigatório antes de qualquer publicação**.
- **Até lá:** com `EMAIL_PROVEDOR=console`, nenhum e-mail é enviado. Quem esquecer a senha recebe uma senha temporária do responsável pela loja (Modo B).
- **Commit:** só documentação, no mesmo commit da entrada #024.

### [2026-12-27] #022 — Teste automático do caderno de ADRs

- **Pedido:** ativar o teste do caderno (Doc ① §7.9).
- **O que confere** (`apps/core/test_caderno_design.py`): numeração única e sem falhas, nome do arquivo, número no título, seções obrigatórias, índice igual à pasta e existência de todo ADR citado no código.
- **Adaptação deste projeto:** "Alternativa Descartada" é obrigatória, por exigência da disciplina, e "Implementação" é opcional. Aceita os títulos já usados pela equipe; nenhum ADR foi reescrito.
- **Configuração:** `IDD_DIR`, no `settings.py`, aponta para `idd_v3.4`. Ao mudar a versão da pasta, mudar também ali.
- **Pendente:** o ADR 015 (extrair um *service* de `AnuncioToggleIgnorarView`) está como "Planejado", e o código ainda não foi alterado.
- **Testes:** suíte completa, 461 aprovados. Em uma cópia do caderno, seis erros provocados foram acusados.
- **Commit:** `bf0c1c8`.

### [2026-12-27] #021 — Modo multi-tenant declarado e loja nunca suposta

- **Pedido:** declarar no código o modo que o projeto sempre teve (Doc ① §10.6, ADR-003) e corrigir a `get_tenant`.
- **Declaração:** `TENANCY_MODE` passa a `row`, e `TENANCY_ADR` cita o ADR-003. Outro modo, ou a falta do ADR, impede a inicialização (`core.E010` e `core.E011`).
- **Defeito corrigido:** `get_tenant` devolvia a primeira loja do banco a quem não tinha loja. Agora devolve `None`. O tema da loja passou a usar a mesma função.
- **Retirado da `get_tenant`:** o modo `single` e a leitura da loja pela sessão, que nenhuma parte do sistema usava.
- **Avisos do topo:** o DEV sem loja recebe os de todas as lojas ativas, com o nome da loja em cada um. Antes via só os da primeira. Para quem tem loja, nada muda.
- **Para usar:** sem migração. Quem tiver `TENANCY_MODE=single` no `.env` deve retirar a linha.
- **Testes que não rodavam:** `apps/core/tests_tenancy.py` ficava fora da suíte e da CI, porque o nome não segue o `pytest.ini`. Agora é `test_tenancy.py`.
- **Pendente:** parte das notificações do sino é texto ilustrativo ("Estoque multicanal sincronizado", "Há 12 min"), e não um evento real.
- **Testes:** suíte completa, 456 aprovados.
- **Commit:** `c986450`.

### [2026-12-27] #020 — Validação dos campos no navegador, igual à do servidor

- **Pedido:** avisar o erro do campo antes do envio, com as mesmas regras do servidor (Doc ① §15.2 e §15.8).
- **Como ficou:** a regra é escrita uma vez, no campo ou no model, e vai sozinha para o HTML (`apps/core/validacao.py`). O aviso aparece em português ao lado do campo (`static/js/validacao.js`).
- **Regras entre campos:** senha repetida, nova senha diferente da atual, inatividade menor que o tempo de login, loja do usuário e chaves do aplicativo próprio.
- **Regras que só existiam na tela, agora também no servidor:** mínimo de zero em custos e taxas, comissão de 0 a 1 e preço mínimo do anúncio.
- **Corrigido junto:**
  - taxas por canal em `/configuracoes/`: valor que não era número derrubava a página, e valor fora da faixa era gravado; agora grava tudo ou nada;
  - 13 campos em 4 telas recusavam o valor sem mostrar o motivo;
  - usuário novo sem loja recebia aviso de falta de permissão, em vez de "Escolha a loja";
  - e-mail do usuário novo aceitava mais caracteres do que o banco guarda.
- **Texto recebido:** normalizado antes de validar (Unicode, caracteres invisíveis e espaços).
- **Formulário da loja:** o campo País saiu, porque não aparecia na tela. O valor gravado não muda.
- **Matriz de campos:** `project_spec.md` §8.9.
- **Para usar:** com `DEBUG=False`, rodar `collectstatic`. Sem migração.
- **Testes:** suíte completa, 444 aprovados; 16 telas usadas no Chrome sobre uma cópia do banco.
- **Pendente:** CNPJ, telefone e CEP só têm limite de tamanho; não há conferência de formato nem de dígito.
- **Commit:** `b6e8c6a`.

### [2026-12-27] #019 — Cabeçalhos prontos para a nota A+ e nada embutido nas telas

- **Pedido:** preparar a nota A+ em servidor real; sem código embutido na página e, em exceção, nonce obrigatório.
- **Telas:** os scripts de 12 telas foram para `static/js/telas/`; Swagger e Redoc também ficaram sem código embutido. Não restou exceção.
- **Navegação sem recarregar** (`app.js`): só executa arquivo com o nonce da resposta.
- **Cabeçalhos:** página pública com nonce em `private`; estáticos sem CORS aberto e com `Cross-Origin-Resource-Policy`; `Server` sem o nome do produto (`gunicorn.conf.py`); check `core.W012` para HSTS abaixo de um ano.
- **Corrigido junto:**
  - a janela de remover item do anúncio interpretava o nome do produto como HTML;
  - nas telas de teste de concorrência, o envio recarregava a tela, apagava o resultado e levava o token CSRF para o endereço.
- **Para usar:** com `DEBUG=False`, rodar `collectstatic`.
- **Testes:** suíte completa, 437 aprovados; 11 das 12 telas foram usadas no Chrome, sem bloqueio da CSP; `testes/concorrencia.html` ficou de fora, porque a rota dela só redireciona.
- **Pendente:** medir a nota em endereço público e subir o HSTS até 31536000.
- **Commits:** `179cb13` (código) e `59c3ece` (padrão v3.4).

### [2026-12-27] #018 — Envio de estoque confirmado e QR code da 2FA

- **Pedido:** tratar a falha no envio do zero ao marketplace, com nova tentativa e aviso ao seller em todos os canais (ADR 028; `regras_de_negocio.md` §7.3); 2FA sem biblioteca de terceiro.
- **Entregue, estoque:** envio só depois de gravar a venda; "Enviado" só com a confirmação do canal; nova tentativa por `reenviar_estoque`; aviso no topo; tela "Estoque a confirmar".
- **Corrigido, estoque:**
  - a recusa do canal era registrada como envio;
  - Shopee, Magalu e Amazon registravam sucesso sem enviar nada em conta real.
- **Entregue, 2FA:** QR code no cadastro, desenhado por módulo próprio (`apps/accounts/qr.py`), sem o `segno`. A chave em texto continua na tela.
- **Migração:** uma, em `anuncios` (tabela nova; não altera dados).
- **Para usar:** agendar `python manage.py reenviar_estoque` a cada minuto (`README.md`).
- **Testes:** suíte completa, 431 aprovados; migração ensaiada em cópia do banco; telas vistas no Chrome em 700, 900 e 1300 pixels. O QR da tela foi lido por um leitor independente.
- **Pendente:** integração real de estoque, preço e publicação com Shopee, Magalu e Amazon; nesses canais, preço e publicação ainda registram sucesso simulado. Receber o cancelamento feito no marketplace.
- **Commits:** `c27099d` (estoque), `9134de3` (2FA) e `9d34049` (instruções e módulo da 2FA).

### [2026-12-27] #017 — Estoque virtual por SKU (RN-05)

- **Pedido:** venda sem saldo depende de estoque virtual ativado por loja e SKU, sem limite de quantidade; tela com filtros; bloqueios enquanto houver negativo. Decisão no ADR 027; funcionamento em `regras_de_negocio.md` §7.2.
- **Entregue:** baixa única para todos os canais, pedido retido com três decisões, tela Estoque Virtual, avisos no topo, auditoria e duas permissões.
- **Corrigido junto:**
  - a venda só procura anúncio e SKU na própria loja e no canal do pedido;
  - editar o produto não sobrescreve mais uma venda feita com a tela aberta;
  - baixa por avaria maior que o saldo é recusada.
- **Migrações:** cinco, em `catalogo` (2), `marketplaces`, `pedidos` e `tenancy`. Ensaiadas em cópia do banco local, com um saldo negativo provocado.
- **Para usar:** o módulo vem ligado em todas as lojas, inclusive nas existentes. O `ADMIN` de cada loja decide quais SKUs ativar; todos nascem desativados.
- **Testes:** suíte completa, 408 aprovados; telas vistas no Chrome em 600, 1000 e 1300 pixels.
- **Pendente:** receber o cancelamento feito no marketplace; teste de vendas simultâneas na suíte.
- **Commit:** `e98640a`.

### [2026-12-27] #016 — UUID nos filtros e formulários

- **Pedido:** o número interno do banco não sai mais para o navegador (Doc ① §10.4).
- **Entregue:** filtros, campos de escolha, composição do anúncio, seleção de anúncios, simulador, telas de teste e a resposta do webhook usam o `public_id`. O número interno recebido é recusado.
- **Como fazer em tela nova:** `EscolhaPorUUID` nos campos de escolha e `filtrar_por_uuid` nos filtros (`apps/core/escolhas.py`). UUID inválido não mostra nada e não gera erro 500.
- **Efeito:** links salvos com filtro antigo (`?categoria=3`) passam a não mostrar resultados. Sem migração e sem mudança no `.env`.
- **Testes:** suíte completa, 380 aprovados. `apps/core/test_escolhas.py` percorre as telas e falha se um número interno aparecer; conferido com três regressões provocadas em cópia. Scripts das telas de anúncio e filtros vistos no Chrome.
- **Fora:** telas internas do Django Admin, que usam o número interno por desenho.
- **Commit:** `a716716`.

### [2026-12-27] #015 — Código LNLN em todas as entidades

- **Pedido:** toda entidade que tenha ID recebe LNLN. Decisão no ADR 026.
- **Entregue:** código nas 24 tabelas do projeto, exibido nas listas e fichas, e busca única no topo, com limite de tentativas e contagem das falhas.
- **Corrigido junto:** os endereços da loja por UUID nunca abriam, porque a rota por `slug` os capturava antes.
- **Ambiente:** `LNLN_CHAVE` passa a ser obrigatória; cada pessoa gera a sua (`README.md`).
- **Migrações:** 27, em `accounts`, `anuncios`, `catalogo`, `core`, `financeiro`, `marketplaces`, `pedidos`, `site` e `tenancy`. Ensaiadas em cópia do banco local.
- **Testes:** suíte completa, 375 aprovados; telas vistas no Chrome em 700, 1000 e 1300 pixels.
- **Pendente:** calibrar os alertas com uso real. Os números internos no HTML foram trocados na #016.
- **Commit:** `bf3d408`.

### [2026-12-27] #014 — Coluna Ações e cartões do painel

- **Pedido:** corrigir a coluna Ações cortada em Produtos e o texto "Operacional" encostado na borda do cartão.
- **Listas:** Produtos, Anúncios e Usuários usam a classe `tabela-acoes` (`base.css`): a tabela rola em tela estreita e a coluna Ações continua visível. Lista nova com botões deve usar a mesma classe.
- **Painel:** o texto dos indicadores acompanha a largura do cartão (`home.css`).
- **Migrações:** nenhuma.
- **Testes:** suíte completa, 349 aprovados; telas medidas no Chrome em 600, 1000 e 1300 pixels.
- **Commit:** `2f6f4a8`, sem push.

### [2026-12-27] #013 — Configuração geral só com o DEV

- **Pedido:** sem RBAC por tenant, o que for geral fica somente com o `DEV`.
- **Decisão:** ADR 025.
- **Conferência:** único item geral ao alcance do `ADMIN` era a visibilidade da página pública. Passa a ser exclusiva do `DEV`, com teto fixo, que vale mesmo sobre registros antigos da matriz e contra o próprio `DEV`, que não consegue concedê-la a outro perfil. Toda permissão nova precisa ter o alcance decidido, conferido por teste. O tema já seguia a regra: o `ADMIN` altera só o da própria loja.
- **Migrações:** nenhuma.
- **Testes:** 347 aprovados na suíte completa e mais dois criados depois, no app `accounts`.
- **Commit:** `5a9aac2`, sem push.

### [2026-12-27] #012 — Tema azul do FOKUS e tela Aparência

- **Pedido:** azul do FOKUS como padrão deste projeto, no T10 e no Escuro, com escolha do tema por prévia ao vivo.
- **Decisões:** ADR 024.
- **Feito no código:**
  - `ConfigTema` guarda modelo, tom e as duas cores do T10; as demais são calculadas (`apps/site/temas.py`);
  - menu, topo, painel e classes do Bootstrap seguem o tema em qualquer tom;
  - tela Aparência (`/aparencia/`): 10 temas, 6 tons, prévia navegável, contraste, Aplicar, Cancelar e Restaurar padrão. O menu do topo só leva a ela e guarda a preferência Claro/Escuro de cada pessoa;
  - toda mudança de tema vai para a auditoria (`TEMA_ALTERADO`).
- **Defeito corrigido:** o tema e os avisos do topo usavam a primeira loja para qualquer pessoa; agora usam a loja do perfil.
- **Migrações:** `site 0002` (troca T01 e T05 nos dados salvos e mantém a escolha de cada loja) e `marketplaces 0014`. Ensaiadas em uma cópia do banco.
- **Testes:** suíte completa, 346 aprovados; telas vistas no Chrome sobre uma cópia do banco.
- **Commit:** `f545e40`, sem push.

### [2026-12-27] #011 — Limites de entrada e de tentativas, páginas de erro e chave obrigatória

- **Pedido:** concluir os limites, as páginas de erro e a exigência da chave de criptografia.
- **Entradas:** todo campo de texto, número e JSON tem máximo (`apps/core/limites.py`; valores no Doc ② §10.1). JSON ou número inválido responde `400`.
- **Tentativas:** limites por rota em `LIMITES_ROTAS_PADRAO` (`hub/settings.py`). Com o cache fora do ar, estas rotas liberam e registram; o login continua recusando.
- **Erros:** 400, 401, 403, 403 CSRF, 404, 429 e 500 (`apps/core/erros.py`); a API responde JSON.
- **Chave:** sem `FIELD_ENCRYPTION_KEY` válida, o sistema não inicia; não há mais chave derivada da `SECRET_KEY`. `python manage.py recifrar_segredos` recupera o que foi cifrado com a derivada e serve para trocar a chave.
- **Migrações:** `accounts 0003`, `anuncios 0008`, `catalogo 0009`, `marketplaces 0013` e `pedidos 0006`; só validação, sem mudar dados.
- **Testes:** 341 aprovados, 28 deles novos (`apps/core/test_limites.py`). Nos testes, os limites por rota ficam desligados, salvo nos que os conferem.
- **Pendente:** limite de tamanho no proxy de produção.
- **Commit:** `ecb13fb`, sem push.

### [2026-12-27] #010 — Login por padrão e separação entre lojas

- **Pedido:** exigir login em toda rota, mantendo a página de apresentação pública, e testar a separação entre lojas.
- **Login:** `LoginRequiredMiddleware`; as rotas públicas declaram `@login_not_required` (lista e motivos no Doc ② §6.6).
- **Separação entre lojas:** registro de outra loja responde `404`, igual a inexistente. A permissão é conferida antes de buscar o registro.
- **Correções:** o tema do sistema só muda pelo `DEV`, e o ADMIN altera o da própria loja; o retorno da simulação só aceita endereço do próprio sistema; a aba de webhooks e a rota de sincronização em lote não dão mais erro 500.
- **Testes:** 313 aprovados, 15 deles novos (`apps/core/test_rotas.py`), que percorrem todas as rotas. Quatro defeitos provocados em cópias do projeto foram acusados. Testes antigos que esperavam `403` para outra loja passaram a esperar `404`.
- **Fora da varredura:** as telas internas do Django Admin.
- **Commit:** `948ef4b` (código).

### [2026-12-27] #009 — Segurança do navegador e da API

- **Pedido:** seguir para a segurança do navegador e da API, com uma CSP única para todas as lojas.
- **Navegador:**
  - HTTPS, HSTS e cookies `Secure`/`__Host-` ligados sozinhos quando há endereço externo em `ALLOWED_HOSTS`; só com endereços locais, o sistema abre em HTTP;
  - CSP imposta, com nonce por resposta, e demais cabeçalhos do Doc ①-A (`apps/core/middleware.py`); avisos de bloqueio em `/seguranca/relatorios/csp/`, só em log;
  - estilos e eventos embutidos retirados dos templates; HTMX e Bootstrap da landing com SRI; Alpine.js na versão para CSP;
  - navegação sem recarga (`app.js`) só executa script marcado com o nonce da resposta;
  - páginas com login não ficam em cache; sair limpa os dados do site no navegador.
- **API:** CORS fechado por padrão e nunca aberto pelo `DEBUG`; Swagger, Redoc e schema só com login e em versão exata; JWT desligado, porque nenhuma rota emite token. O pacote `djangorestframework-simplejwt` ficou sem uso; retirá-lo depende do responsável.
- **Configuração:** `ADMIN_URL`, `CORS_ALLOWED_ORIGINS` e `CSRF_TRUSTED_ORIGINS` no `.env`, todos opcionais. O endereço do ngrok saiu do CORS e do CSRF; no `ALLOWED_HOSTS` e nos testes, só saiu na #026.
- **Correção:** a entrada anterior tratava o login por token como existente. Ele nunca existiu, só estava configurado.
- **Testes:** 298 aprovados, 10 deles novos (`apps/core/test_cabecalhos.py`); telas principais abertas no Chrome, sobre cópia do banco, sem bloqueio indevido. Pendente: HTTPS em servidor real e nota dos cabeçalhos.
- **Commit:** `21e055a` (código).

### [2026-12-27] #008 — Contas: Argon2id com pepper, 2FA, senha temporária e recuperação

- **Pedido:** etapa de contas do padrão v3.4. Pepper em KMS sempre que possível; sem KMS, no `.env`, com a explicação.
- **Feito no código:**
  - senhas com Argon2id, salt e pepper; as antigas são convertidas no próximo login;
  - 2FA (TOTP) obrigatória para todos, inclusive no Admin, com 10 códigos de recuperação de uso único;
  - senha temporária gerada pelo sistema, exibida uma vez, com troca obrigatória; revogação da 2FA por quem tem `accounts.alterar_senha`;
  - expiração do login (8 h) e bloqueio por inatividade (60 min), configuráveis só pelo `DEV` (`accounts.politica_acesso`);
  - mudança de senha, papel ou situação encerra as sessões da pessoa;
  - recuperação por e-mail com resposta neutra; sem provedor, a tela orienta a procurar o responsável;
  - `BasicAuthentication` retirada da API, porque contornava a 2FA; eventos de conta na auditoria.
- **Feito no padrão, a pedido do responsável:** regra do pepper (KMS × `.env`) no Doc ① §16.1, §18.4, §22.1, §22.2 e §23.4, no Doc ③ e no modelo do Doc ②.
- **Decisão:** ADR-023 (manter o `auth.User`).
- **Dependências:** `argon2-cffi` e `django-anymail`, obrigatórias pelo Doc ① §22.2.
- **Migrações:** `accounts.0002` e `marketplaces.0012`, testadas em cópia do banco.
- **Configuração:** `PASSWORD_PEPPERS` e `HMAC_KEY` obrigatórias no `.env`; sem elas, o sistema não inicia. Cada pessoa e ambiente gera as suas (`README.md`).
- **Testes:** 288 aprovados, 29 deles novos (`apps/accounts/test_conta.py`); fluxo completo também percorrido com `DEBUG=False` e Redis real.
- **Commit:** `499f355` (código).

### [2026-12-27] #007 — Versões congeladas e confirmação para Python e Django

- **Pedido:** Django 6.1.4 ou superior no padrão; confirmação antes de mudar a versão do Python ou do Django; congelar as dependências na versão testada.
- **Dependências:** os 17 pacotes que estavam com `>=` passam a `==`, na versão já instalada e testada. Nenhum pacote mudou de versão.
- **Também:** o `AGENTS.md` da raiz lembra que mudar a versão do Python ou do Django exige confirmação.
- **Migrações:** nenhuma.
- **Testes:** suíte completa, 259 aprovados; `pip-audit` sem vulnerabilidade conhecida; versões também resolvem no Python 3.12 da CI.
- **Commit:** `276aca5`.

### [2026-12-27] #006 — Primeiras correções de segurança e nível da matriz RBAC

- **Pedido:** levar a segurança do padrão v3.4 ao código.
- **Feito no código:**
  - webhooks: conteúdo sem assinatura válida não cria pedido nem baixa estoque. No Mercado Livre, o pedido é confirmado na API com a credencial da conta; Shopee e Magalu exigem assinatura e vendedor conhecido;
  - retorno do OAuth: exige login, o `state` da própria sessão, de uso único, e conta da loja da pessoa;
  - dados do servidor em scripts passam por `json_script`;
  - login com limite de tentativas por conta e rede, inclusive no Admin (`core/ratelimit.py`), e página 429;
  - IP do cliente por uma só função (`core/rede.py`) em toda a auditoria.
  - `DEBUG=True` só inicia com endereços locais em `ALLOWED_HOSTS`; o `.env.example` passa a trazer `DEBUG=False`.
- **Decisão revista:** a DP-09 (só o `DEV` altera a matriz) deixa de ser exceção ao padrão.
- **Dependências:** `django-ratelimit` e `redis` no `requirements.txt` (obrigatórias pelo Doc ① §19). Criado o `requirements.dev.txt` (DP-04), usado também pela CI; `django_extensions` só entra em `INSTALLED_APPS` com `DEBUG=True`.
- **Configuração:** Redis também no ambiente local, igual à produção, com `REDIS_URL` no `.env` (instalação no `README.md`). Sem ela, `DEBUG=False` não inicia (`django_ratelimit.E003`). Novas variáveis no `.env.example`.
- **Atualização de segurança:** Django 6.1.2 → 6.1.4, sqlparse 0.6.0 → 0.6.1, certifi 2026.7.22 → 2026.10.18 e Werkzeug 3.1.8 → 3.1.9, por vulnerabilidades conhecidas apontadas pelo `pip-audit`.
- **Migrações:** nenhuma.
- **Testes:** `apps/core/test_seguranca.py` e suíte completa, 259 aprovados. Não testado com o Mercado Livre real nem no navegador.
- **Commit:** `a001618` (código) e o commit de documentação seguinte.

### [2026-12-27] #005 — Requisitos e ADRs unificados; AGENTS.md e backlog

| Campo | Conteúdo |
| :--- | :--- |
| Pedido | Unificar o que só tinha sido transferido; voltar o `AGENTS.md` para maiúsculas; levar o `backlog/` para a pasta IDD |
| Arquivos | **Incorporado e removido:** `requisitos.md` → `regras_de_negocio.md` §8 e §9. **Movidos:** `backlog/` → `projeto/backlog/`; três ADRs → `design/substituidos/`. **Renomeados:** `agents.md` → `AGENTS.md`; ADRs 013b, 014b e 015b → 020, 021 e 022. **Removida:** a pasta `Demonstração do Fluxo da Branch…` da raiz, com os 8 arquivos idênticos aos de `projeto/backlog/`. **Alterados:** índice de ADRs, `decisoes.md`, `arquitetura.md`, `historico_git_marco1.md`, `project_spec.md`, `README.md` e, no padrão, Doc ① §0.4 e Doc ③ |
| Decisões | DP-02 revista; DT-01 e DT-05 aplicadas |
| Achados | A RN-05 não bloqueia saldo negativo, e os dois serviços de baixa tratam o caso de formas diferentes. A RN-11 não está implementada, e a RN-12 está parcial (`regras_de_negocio.md` §8). A RN-05 foi resolvida na #017 |
| Código | Nenhuma alteração |

### [2026-12-27] #004 — Só o DEV altera a matriz RBAC

- **Pedido:** restringir a edição ao `DEV`, registrar o motivo e a condição para uma futura abertura ao `ADMIN`; manter a auditoria negada ao `USUARIO`.
- **Feito:** o servidor recusa (403) qualquer alteração que não venha do `DEV`; a tela do `ADMIN` fica em modo de consulta, com aviso. Decisões DP-08 e DP-09.
- **Se uma loja precisar de outras permissões:** criar um novo nível de usuário, configurado pelo `DEV`. O RBAC por tenant só é necessário se o `ADMIN` tiver de controlar a matriz (Doc ② §6.3).
- **Arquivos:** `apps/accounts/{rbac,views}.py`, `templates/accounts/matriz_rbac.html`, testes de `accounts` e documentação.
- **Banco local:** religados o cadastro de produtos (`USUARIO`), a atribuição de perfis e a redefinição de senha (`ADMIN`); sem diferença para o padrão.
- **Registro:** estado de cada permissão por perfil no Doc ② §6.3.
- **Migrações:** nenhuma.
- **Testes:** suíte completa com 241 aprovados, nas mesmas condições da #003. Não conferido no navegador.
- **Commit:** pendente, aguarda o responsável.

### [2026-12-27] #003 — Matriz RBAC aplicada em todos os módulos

- **Pedido:** listar as permissões gravadas e corrigir a matriz, que quase nenhuma tela consultava.
- **Feito:**
  - catálogo, anúncios, pedidos, marketplaces, financeiro, usuários e tema conferem a matriz no servidor; menus, cartões e botões seguem a mesma decisão;
  - teto fixo por funcionalidade (Doc ② §6.3), aplicado na leitura e na gravação;
  - padrões alinhados às regras: `USUARIO` cadastra e edita produtos e categorias e vê logs de integração; lojas, só DEV; auditoria também para `SUPERVISOR`, que já tinha esse acesso;
  - troca de tema e vínculo de anúncio ao produto passaram a exigir permissão;
  - falha ao ler a matriz nega o acesso.
- **Arquivos:** `apps/accounts/{rbac,views,context_processors}.py`, `apps/tenancy/{permissions,views}.py`, views de `catalogo`, `anuncios`, `pedidos`, `marketplaces`, `financeiro` e `site`, forms de `catalogo` e `anuncios`, `hub/settings.py` e templates.
- **Migrações:** nenhuma. Regras já gravadas em cada banco não foram alteradas e **passam a valer**: conferir a tela da matriz em cada ambiente.
- **Testes:** `apps/accounts/test_matriz.py` (16) e suíte completa com 238 aprovados, com o host do ngrok liberado e hash de senha rápido só na execução local. `ruff`, cabeçalho de IA e `makemigrations --check` sem pendências. Não conferido no navegador.
- **Pendente:** limites conhecidos do Doc ② §6.3.
- **Commit:** pendente, aguarda o responsável.

### [2026-12-27] #002 — Preço "a definir" e confirmação de preço abaixo do custo

| Campo | Valor |
| :--- | :--- |
| Agente | Claude Code (Opus 5.6) |
| Solicitação | Preço vazio no lugar do zero ambíguo, com bloqueios; advertência e confirmação deliberada para preço abaixo do custo de aquisição |
| RF / RN | RF-03, RF-04, RF-05 · RN-06 (ajustada), RN-10 (nova) |
| ADR | Nenhum novo; mantém o ADR-002 (validação no model) |
| Arquivos | `apps/catalogo/` (models, forms, views, `test_preco.py`), `apps/marketplaces/` (enums e conectores), `apps/anuncios/` (services, signals, views), `apps/financeiro/views.py`, `apps/site/context_processors.py`, `templates/catalogo/` |
| Migrações / Dependências | `catalogo` 0006 a 0008 e `marketplaces` 0011 (inclui eventos que estavam sem migração). Nenhuma dependência |
| Segurança | Validação no servidor e no banco; os conectores deixaram de usar R$ 100,00 quando faltava preço |
| Testes | `pytest`: 222 testes, todos passaram (com o host do ngrok no `ALLOWED_HOSTS`); 19 são novos |
| Branch / Commit | `branch/idd_v3.4-implementada` / Pendente — aguarda pedido do responsável |
| PR / Merge | Pendente — aguarda pedido do responsável |

**Resumo:** produto com preço zero ou negativo passa a ter preço vazio na migração, e o que estava ativo sem preço volta para rascunho.

**Pendências e próximo passo:** aplicar as migrações em cada ambiente; decidir se a RN-10 deve valer também ao publicar um anúncio.

### [2026-12-27] #001 — Adoção do padrão v3.4 na documentação

| Campo | Valor |
| :--- | :--- |
| Agente | Claude Code (Opus 5.6) |
| Solicitação | Mesclar os documentos da raiz com o padrão v3.4, mover toda a documentação para `idd_v3.4/` e deixar o código para a etapa seguinte |
| RF / RN | — |
| ADR | Nenhum novo; ADRs 001 a 019 movidos, sem mudança nas decisões |
| Arquivos | **Criados:** `idd_v3.4/`, `AGENTS.md`. **Movidos:** `docs/`, regras de negócio, plano financeiro e material do Mercado Livre. **Removidos:** `AGENT_INSTRUCTIONS_DJANGO.md`, `DEV_ENVIRONMENT_GUIDELINES.txt` e `PROJECT_SPEC.md` (modelos v3.1, sem conteúdo do projeto) e a cópia duplicada do material do Mercado Livre. **Alterados:** `README.md`, `CONTRIBUTING.md`, `pyproject.toml`, `pytest.ini`, docstring de `apps/accounts/models.py` |
| Migrações / Dependências | Nenhuma |
| Segurança | Nenhum item alterado |
| Testes | `pytest`: 203 testes, 200 passaram e 3 falharam (`ProxyReverseAndNgrokHttpsUrlTestCase`), porque o `ALLOWED_HOSTS` do `.env` local não inclui o host do ngrok; com ele, passam. `check` sem erros. `makemigrations --check` acusa mudanças anteriores em `catalogo` e `marketplaces` |
| Branch / Commit | `branch/idd_v3.4-implementada` / Pendente — aguarda revisão do responsável |
| PR / Merge | Pendente — aguarda pedido do responsável |

**Resumo:** a documentação passa a ter um lugar único. O `project_spec.md` foi preenchido a partir das regras, dos requisitos, dos ADRs e do código; o que depende da equipe continua como **[PREENCHER]**. Ruff, pytest e cobertura ignoram `idd_v*`, porque o motor do LNLN é copiado sem alteração.

**Pendências e próximo passo:** aprovar e aplicar as propostas do §3.4; depois, dependências separadas, limites de tentativas, IP por função única, LNLN e migrações.

---

## 7. Histórico de commits anterior a este registro

Todos os 199 commits do `main`, do início até o `7d35b3a` (22/11/2026): 139 de trabalho e 60 de merge. Depois do `7d35b3a`, cada alteração tem entrada própria no §6.

- **Origem:** extraído do Git. A descrição é a mensagem original do commit.
- **Áreas:** apps ou pastas alteradas.
- **ADR:** decisões que citam o commit como implementação. "texto" indica que o commit criou ou alterou o arquivo do ADR.
- **Autor e conteúdo:** `git show <commit>`.

### 7.1. Commits de trabalho

| Commit | Data | Descrição | Áreas | ADR |
| :-: | :-: | :--- | :--- | :--- |
| `bd95027` | 2026-08-15 | Initial commit | raiz | — |
| `ada3056` | 2026-08-15 | Update README.md | raiz | — |
| `0814f50` | 2026-08-16 | :books: docs ADR-001 | docs | texto: ADR-001 |
| `04d3422` | 2026-08-16 | :books: Rename File | docs | ADR-001 |
| `32488ad` | 2026-08-16 | :books: Adicionando codigo de commit ao doc | docs | texto: ADR-001 |
| `4a4bbda` | 2026-08-25 | :books: ADR-002 | docs | ADR-002; texto: ADR-001 |
| `687364b` | 2026-08-25 | :books: ADR-002 | docs | — |
| `f555854` | 2026-08-25 | :books: ADR-002 | docs | — |
| `5823a34` | 2026-08-31 | chore(core): configurar arquitetura inicial do django, ambiente e especificacoes | hub, raiz | ADR-001 |
| `f49ce26` | 2026-08-31 | feat(core): implementar cadastro e gestao multi-tenant de lojas com rbac | core, hub, raiz, templates | ADR-003 |
| `9eed224` | 2026-08-31 | feat(core): implementar gestao de usuarios com rbac e log de auditoria | core, templates | — |
| `c2ae6bf` | 2026-08-31 | feat: implementacao do modulo de cadastro de produtos e categorias (RF-03) com isolamento multi-tenant e RBAC granular | core, templates | ADR-002, ADR-003, ADR-010 |
| `eb07bba` | 2026-08-31 | feat(integracao): sincronizacao de precos com mercado livre, operacao em lote e gestao de credenciais (RF-05) | core, raiz, templates | — |
| `9de4a56` | 2026-08-31 | feat: implementa webhook de vendas do Mercado Livre e baixa de estoque (RF-06 / RF-07) | core, templates | — |
| `06d7a33` | 2026-08-31 | feat(estoque): implementa broadcast multi-canal com clamping e politica de canal de origem (RF-08) | core | ADR-006 |
| `d58cc2e` | 2026-08-31 | feat(templates): adiciona template customizado templates/404.html e testes | core, hub, templates | ADR-013 (blindagem), ADR-013 (segurança) |
| `7aa267f` | 2026-08-31 | fix(code-standard): introduz cabecalho obrigatorio de atribuicao de I.A. nos arquivos fontes | core, hub, raiz, scripts, templates | ADR-013 (segurança), ADR-014 (governança) |
| `5dedfaa` | 2026-08-31 | feat(ui): adiciona suporte a 4 temas (padrao, claro, escuro e sistema) com persistencia local | templates | ADR-013 (segurança), ADR-015 (ergonomia) |
| `86a17d2` | 2026-08-31 | feat(financial): implementa motor de inteligencia financeira e simulador de promocoes | core, raiz, templates | ADR-010 |
| `f3d40a3` | 2026-09-02 | refactor(architecture): modulariza apps, adiciona modulo marketplaces expansivel e controle por tenant | apps, catalogo, core, financeiro, hub +5 | — |
| `1baa5b9` | 2026-09-02 | feat(mockar_dados): adiciona modulo isolado de mock de dados e injecao de credenciais em modo debug | hub, mockar_dados, raiz, templates, tenancy | ADR-012 |
| `56d4a7f` | 2026-09-02 | feat(anuncios): implementa publicacao de anuncios em marketplaces (RF-04) | catalogo, marketplaces, templates | ADR-009 (N:M), ADR-009 (composite) |
| `ec569dc` | 2026-09-04 | feat(meli): implementar fluxo oauth2 real e criptografia fernet no banco | hub, marketplaces, raiz, templates | ADR-004 |
| `bee4786` | 2026-09-04 | feat(mock): implementar flag de alternancia para simulacao oauth e regras de reconexao | hub, marketplaces, mockar_dados, raiz, templates | ADR-012 |
| `745f074` | 2026-09-05 | fix(marketplaces): bloquear duplicidade de conexao, travar edicao de canal/loja e carregar credenciais dev via .env | hub, marketplaces, mockar_dados, raiz, templates +1 | ADR-012 |
| `0102775` | 2026-09-06 | docs: atualiza modelo de variaveis no .env.example | raiz | — |
| `2ec1349` | 2026-09-06 | feat(meli): implementa strategy/adapter oauth, auto-refresh com lock pessimista, csrf state e validacao ativa | hub, marketplaces, raiz | ADR-005, ADR-008 |
| `3ffe72c` | 2026-09-06 | fix(meli): aprimora rastreamento de conta e tratamento de conflito na reconexao oauth | marketplaces | — |
| `259a925` | 2026-09-06 | feat(anuncios): finaliza Fase 1 de importação de anúncios Mercado Livre com suporte a kits e correção no items/bulk | anuncios, hub, marketplaces, material, raiz +1 | ADR-009 (N:M), ADR-009 (composite) |
| `8284bc8` | 2026-09-06 | feat(anuncios): implementa Fase 2 de sincronizacao segura de estoque e preco com circuit breaker e signals | anuncios, marketplaces | ADR-005, ADR-006, ADR-007 (circuit breaker), ADR-007 (trava de limite) |
| `acb7f7f` | 2026-09-07 | fix(catalogo): corrige listagem de anuncios vinculados via composicao no detalhe do produto | anuncios, catalogo, templates | ADR-009 (N:M), ADR-009 (composite) |
| `97eb1af` | 2026-09-07 | feat(estoque): implementa listagem de anuncios por composicao e baixa/ajuste manual de estoque interativo | anuncios | — |
| `63d516f` | 2026-09-07 | feat(webhooks): implementa endpoint nativo Mercado Livre com idempotencia estrita e baixa atomica de estoque | marketplaces | ADR-008 |
| `e792dbb` | 2026-09-07 | fix(catalogo): refina sincronizacao com confirmacao modal, controle de pendencias e historico unificado | anuncios, catalogo, templates | ADR-007 (circuit breaker), ADR-007 (trava de limite) |
| `ada84d3` | 2026-09-07 | docs: adiciona demonstracao do fluxo da branch e evidencias de testes manuais | material | — |
| `34f5b3f` | 2026-09-07 | feat(anuncios): ciclo formal de sincronizacao com selecao dinamica, consistencia no produto e historico | anuncios, catalogo, raiz, templates | ADR-011 (estado derivado), ADR-011 (state) |
| `a7463b4` | 2026-09-07 | fix(catalogo,anuncios): centraliza sincronizacao global, duplo historico com sku e correcao nos modais de estoque | anuncios, catalogo, templates | ADR-011 (estado derivado), ADR-011 (state) |
| `fe29593` | 2026-09-07 | fix(catalogo,anuncios): reabre pendencia de sync sob alteracao fisica, badge acumulativo e decisao estrita em lote | anuncios, catalogo, templates | ADR-006, ADR-011 (estado derivado), ADR-011 (state) |
| `c5981a0` | 2026-09-10 | fix(anuncios): blindagem de delecao incorreta de composicao, auditoria com snapshots e alerta de produto sem vinculo | anuncios, catalogo, templates | ADR-009 (N:M), ADR-009 (composite) |
| `9599406` | 2026-09-11 | fix/webhook-vendas-quantidade-e-auto-sync | anuncios, marketplaces, pedidos | — |
| `60179f5` | 2026-09-12 | fix(marketplaces): blinda resolucao de tenant no webhook, corrige idempotencia por PedidoVenda e persiste vendas com vinculo pendente | marketplaces, pedidos, templates | ADR-008 |
| `37c8a66` | 2026-09-12 | fix(marketplaces): trata campos nulos com safe_decimal e safe_int na ingestao do webhook meli | marketplaces, pedidos | — |
| `9faf0ac` | 2026-09-12 | fix(pedidos): registra historico de alteracao de estoque na baixa de venda e remove tags tecnicas rn05 da ui | catalogo, marketplaces, pedidos, templates | ADR-008 |
| `2a6a90a` | 2026-09-13 | fix(ui): ajusta responsividade da navbar e elimina overflow horizontal | templates | ADR-013 (segurança), ADR-015 (ergonomia) |
| `a4b7c89` | 2026-09-13 | feat(ui): ordenar navbar sequencial pós-logs e reestruturar layout da home em grid 4x2 | templates | ADR-013 (segurança), ADR-015 (ergonomia) |
| `476a938` | 2026-09-13 | feat(security): implementar criptografia fernet, modo hibrido e webhook segmentado por uuid | core, marketplaces, templates | ADR-004 |
| `9801a56` | 2026-09-13 | fix(security): reconhecer https sob proxy reverso ngrok e forcar https em redirect uri e webhooks | hub, marketplaces, templates | — |
| `bbba189` | 2026-09-13 | refactor(security): tornar resolucao de scheme estritamente dinamica via request.is_secure | marketplaces, templates | — |
| `9ec45ff` | 2026-09-13 | refactor(security): remover bloqueio temporal anti-replay mantendo validacao estrita de hmac | marketplaces | — |
| `f09fd98` | 2026-09-14 | refactor(ui): remover exibicao de topicos do bloco de webhooks no formulario de conexao | marketplaces, templates | — |
| `16bf6fe` | 2026-09-14 | chore(config): consolidar ajustes de ambiente e templates de conexao | backlog, material, raiz | — |
| `b67fb87` | 2026-09-17 | docs(design): consolidar caderno com ADRs 001 a 013, tabelas e historico de branches | docs | texto: 13 ADRs |
| `9c51165` | 2026-09-19 | docs(env): atualizar placeholders no .env.example | raiz | — |
| `3b8124f` | 2026-09-20 | feat(concorrencia): implementar testes praticos com interface grafica para lock pessimista e double-checked locking | core, hub, templates | — |
| `f587e89` | 2026-09-20 | feat(concorrencia): expandir para 3 requisicoes simultaneas com medicao real de tempo de bloqueio e correcao de layout | core, templates | — |
| `4a69f06` | 2026-09-20 | feat(testes): modularizar laboratório com hub intermediário, views dedicadas, trava de 0 a 10.000 ms, auditoria em HistoricoPreco e RBAC DEV-only | core, hub, templates | — |
| `3adb74b` | 2026-09-20 | fix(catalogo): permitir criacao manual de anuncios e composicoes multiproduto | anuncios, marketplaces, pedidos, templates | — |
| `d94d357` | 2026-09-20 | fix(anuncios): restringir composicao estritamente a produtos da loja mesmo para DEV | anuncios, templates | — |
| `c05e97c` | 2026-09-20 | docs(adr): adicionar documento de defesa da arquitetura e justificativa dos adrs | docs | — |
| `30900ca` | 2026-09-22 | docs(marketplace): adiciona comentarios de codigo para conclusao do marco 1 | anuncios, catalogo, core, financeiro, hub +5 | — |
| `4305dad` | 2026-10-02 | docs(specs): atualizar agent_instructions_django v3.1 e project_spec v2.1 | raiz | — |
| `7e5b69f` | 2026-10-02 | refactor(tenancy): implementar contrato neutro get_tenant no core e suporte tenancy_mode | core | — |
| `200068f` | 2026-10-02 | feat(accounts): registrar permissoes reservadas do rbac e ajustar ordem do dom no login | accounts, templates | — |
| `f79818a` | 2026-10-02 | feat(site): implementar app site com motor de temas wcag, endpoint tema.css e visibilidade publica | hub, site, templates | — |
| `8f8895c` | 2026-10-02 | refactor(templates): transformar base.html em casca fina e desacoplar base.css com integridade sri | static, templates | — |
| `f657537` | 2026-10-02 | docs(apps): adicionar readme individual para todos os modulos sob apps | anuncios, catalogo, core, financeiro, marketplaces +3 | — |
| `6b9d790` | 2026-10-02 | fix(templates): restaurar marcador de texto (LoginDebug=True) para compatibilidade de testes | templates | — |
| `738ce5a` | 2026-10-02 | fix(navbar): restaurar navegacao completa operacional e desativar bloqueios de contraste | site, static, templates | — |
| `d52a9e6` | 2026-10-02 | fix(theme): restaurar estaticos do admin, opacidade da navbar e integrar os 10 modelos de tema | hub, site, static, templates | — |
| `472eeb7` | 2026-10-02 | fix(theme): sincronizar paletas e pickers no T10 e implementar inversao clara/escura dinamica | site, static, templates | — |
| `e295761` | 2026-10-02 | feat(rbac): adicionar dropdown gestao de identidade e matriz rbac com toggles | accounts, hub, marketplaces, site, templates +1 | — |
| `a70f918` | 2026-10-03 | refactor(rbac): simplificar nomenclatura dos papeis rbac na matriz e usuarios | accounts, templates, tenancy | — |
| `68e718f` | 2026-10-03 | refactor(security): migrar rotas de recursos para uuid mitigando idor e bola | anuncios, catalogo, core, marketplaces, pedidos +2 | — |
| `7daeb5f` | 2026-10-03 | fix(tenancy): blindar template de listagem contra usuarios sem perfil ou public_id | templates, tenancy | — |
| `f27834c` | 2026-10-04 | feat(navigation): expandir menus precificacao e logs com gestao de taxas e auditoria | accounts, financeiro, marketplaces, raiz, site +1 | — |
| `4ba4f38` | 2026-10-12 | docs(adr-009): reclassifica composicao de anuncios como relacionamento N:M (BOM de um nivel), nao Composite GoF recursivo | docs | texto: ADR-009 |
| `8855188` | 2026-10-12 | chore: remover arquivos residuais Zone.Identifier incompativeis com Windows | material | — |
| `b940869` | 2026-10-13 | fix(sprint-2): correcao de vulnerabilidades de seguranca, rotas RTM e interface financeira | catalogo, docs, financeiro, hub, marketplaces +4 | texto: 5 ADRs |
| `ef0e726` | 2026-10-13 | docs(adr-007): documenta ADR-007 e adequa comentarios de Circuit Breaker para Trava de Limite (Guardrail) | anuncios, docs | texto: ADR-007 |
| `06fb0f7` | 2026-10-13 | docs(adr-011): documenta ADR-011 e adequa comentarios de State para Estado Derivado (Derived State) | anuncios, catalogo, docs, marketplaces | texto: ADR-011 |
| `061ce82` | 2026-10-14 | test(hub): adiciona suite de testes do modulo raiz hub com validacao de settings e rotas | hub | — |
| `b1fb32c` | 2026-10-25 | chore(cleanup): remove arquivos de metadata zone identifier | material | — |
| `5fddb2c` | 2026-10-25 | chore(compliance): aplica cabecalhos de atribuicao de IA e adequa live audit | accounts, anuncios, core, pedidos, scripts +2 | — |
| `cc78e86` | 2026-10-25 | docs(audit): adiciona relatorio em PDF de conformidade com o template web3 | docs, raiz, scripts | — |
| `5511bdd` | 2026-10-25 | docs(adr-014): documentar decisao de extracao de service da view AnuncioToggleIgnorarView | docs | ADR-015 (service); texto: ADR-014 |
| `e2ec6d7` | 2026-10-25 | chore(config): alinhar .gitignore ao template oficial da FATEC e reforcar blindagem [US-36] | raiz | — |
| `bd692f1` | 2026-10-25 | docs(config): padronizar .env.example conforme template oficial da FATEC e sanitizar variaveis [US-35] | raiz | — |
| `0926350` | 2026-10-25 | docs(governance): adicionar arquivo LICENSE no formato MIT institucional FATEC [US-19] | raiz | — |
| `42b1435` | 2026-10-25 | docs(license): preencher nome do projeto e integrantes da equipe no LICENSE | raiz | — |
| `6073a39` | 2026-10-25 | docs(security): adicionar politica formal de seguranca e resposta a incidentes [US-18] | raiz | — |
| `f036c3e` | 2026-10-25 | docs(security): preencher contatos institucionais de seguranca da equipe e docente | raiz | — |
| `106c44d` | 2026-10-25 | docs(governance): criar contrato de colaboracao e regras de PR em CONTRIBUTING.md [US-17] | raiz | — |
| `faa065f` | 2026-10-25 | docs(scrum): preencher matriz de papeis rotativos da equipe por sprint | raiz | — |
| `56aa96c` | 2026-10-25 | ci(dependabot): configurar varredura automatica semanal de dependencias [US-22] | CI | — |
| `4473ce9` | 2026-10-25 | ci(dependabot): adicionar MrSautchuk como reviewer e atualizar papeis scrum | CI, raiz | — |
| `091894b` | 2026-10-25 | ci(security): configurar workflow de deteccao de segredos via Gitleaks [US-21] | CI | — |
| `5ef64b6` | 2026-10-25 | ci(workflow): configurar pipeline automatizada de integracao continua ci.yml [US-20] | CI | — |
| `7c5f913` | 2026-10-25 | docs(readme): reestruturar README.md conforme padrao oficial da FATEC Web III [US-23] | raiz | — |
| `f276dbd` | 2026-10-25 | docs(arquitetura): documentar arquitetura C4 e bounded contexts do Hub Central [US-24] | docs | — |
| `44d45cd` | 2026-10-25 | docs(requisitos): catalogar requisitos funcionais, regras de negocio e RNFs [US-25] | docs | — |
| `6313d49` | 2026-10-25 | docs(decisoes): consolidar indice de decisoes de arquitetura ADR-001 a ADR-014 [US-26] | docs | — |
| `afb0d40` | 2026-10-25 | docs(manual): criar manual de operacao e guia do usuario do Hub Central [US-27] | docs | — |
| `962a897` | 2026-10-25 | feat(api): configurar Django REST Framework, SimpleJWT e CORS [US-28] | hub, raiz | — |
| `25b3e52` | 2026-10-25 | feat(api): configurar documentacao interativa Swagger e OpenAPI via drf-spectacular [US-29] | hub, raiz | — |
| `c743f70` | 2026-10-25 | feat(nosql): integrar driver pymongo e helper gracioso para MongoDB Atlas [US-30] | core, hub, raiz | — |
| `6459abc` | 2026-10-25 | feat(deploy): configurar dependencias de producao gunicorn, whitenoise e dj-database-url [US-31] | hub, raiz | — |
| `3062451` | 2026-10-25 | chore(linter): configurar Ruff linter e formatador via pyproject.toml [US-32] | raiz | — |
| `fcc626b` | 2026-10-25 | test(pytest): configurar runner pytest e arquivo pytest.ini [US-33] | raiz | — |
| `1d39116` | 2026-10-25 | test(coverage): adicionar pytest-cov e configurar trava de cobertura minima de 40% [US-34] | raiz | — |
| `7181162` | 2026-10-25 | docs(gov): alinhar organizacao parceira no README e harmonizar matriz scrum no CONTRIBUTING | raiz | — |
| `37088d3` | 2026-10-25 | docs(scrum): ajustar matriz de papeis scrum conforme designacoes exatas da equipe [US-17] | raiz | — |
| `33d1052` | 2026-10-25 | docs(scrum): consolidar papeis rotativos da equipe e agradecimentos finais | raiz | — |
| `6ea5157` | 2026-10-25 | fix(ci): ignorar falsos positivos no gitleaks e ajustar staticfiles storage nos testes | CI, hub, raiz | — |
| `0893e33` | 2026-10-26 | ci: bump actions/setup-python from 5 to 7 | CI | — |
| `439edd5` | 2026-10-26 | ci: bump actions/checkout from 4 to 7 | CI | — |
| `5ba1f67` | 2026-10-26 | deps(deps): bump urllib3 from 2.7.0 to 2.8.0 | raiz | — |
| `bfb34bc` | 2026-10-26 | deps(deps): update django-cors-headers requirement | raiz | — |
| `3b39fe8` | 2026-10-26 | deps(deps): update pytest-cov requirement from >=5.0.0 to >=7.1.0 | raiz | — |
| `690e124` | 2026-10-26 | deps(deps): update whitenoise requirement from >=6.6.0 to >=6.12.0 | raiz | — |
| `5705377` | 2026-10-26 | deps(deps): update dj-database-url requirement from >=2.1.0 to >=3.1.2 | raiz | — |
| `187c978` | 2026-10-25 | fix(security): executar binario open-source do gitleaks compativel com organizacao | CI, raiz | — |
| `e5e3d7e` | 2026-10-25 | chore(docs): remover PDFs de especificacoes de conformidade do template e scripts associados | docs, raiz, scripts | — |
| `190a227` | 2026-10-26 | deps(deps): bump cryptography from 50.0.1 to 50.0.2 | raiz | — |
| `406990d` | 2026-10-28 | docs(design): restaurar ADR-013 na tabela do README | docs | — |
| `0d9fa46` | 2026-10-28 | deps(deps): bump django from 6.1 to 6.1.2 | raiz | — |
| `3cad4d3` | 2026-10-28 | docs(adr): desmembrar e adicionar ADR-013, ADR-014 e ADR-015 | docs | texto: ADR-013, ADR-014, ADR-015 |
| `2c3fc2a` | 2026-11-02 | deps(deps): update ruff requirement from >=0.5.0 to >=0.17.3 | raiz | — |
| `67d67e6` | 2026-11-02 | deps(deps): update pytest requirement from >=8.0.0 to >=9.2.0 | raiz | — |
| `a344aab` | 2026-11-02 | deps(deps): bump pycparser from 3.0 to 3.12 | raiz | — |
| `8b51154` | 2026-11-02 | deps(deps): bump pycparser from 3.0 to 3.12 | raiz | — |
| `b541744` | 2026-11-02 | deps(deps): update drf-spectacular requirement from >=0.27.0 to >=0.30.0 | raiz | — |
| `5c06df8` | 2026-11-02 | deps(deps): update gunicorn requirement from >=21.2.0 to >=26.2.0 | raiz | — |
| `72c9c1d` | 2026-11-02 | deps(deps): bump idna from 3.19 to 3.20 | raiz | — |
| `a715b92` | 2026-11-02 | deps(deps): bump markupsafe from 3.0.3 to 3.0.4 | raiz | — |
| `ac846f5` | 2026-11-02 | deps(deps): update django-filter requirement from >=24.0 to >=26.2 | raiz | — |
| `23cef30` | 2026-11-02 | deps(deps): bump idna from 3.19 to 3.20 | raiz | — |
| `56a7d82` | 2026-11-05 | feat(ui): atualizar templates HTML, dashboard administrativo FOKUS, login e navegacao SPA | catalogo, site, static, templates, tenancy | — |
| `6bd6c05` | 2026-11-22 | fix(merge): corrigir regressões de UI/RBAC e RaizView após merge da branch davidson | site, templates | — |
| `7d35b3a` | 2026-11-22 | docs(adr): adicionar ADRs 016 a 019 para MVVM, Adapter, Facade e Decorator | docs | texto: ADR-016, ADR-017, ADR-018, ADR-019 |

### 7.2. Commits de merge

| Commit | Data | Descrição |
| :-: | :-: | :--- |
| `930e8b4` | 2026-08-16 | Merge branch 'main' into docs/adr-001 |
| `a4eec7d` | 2026-08-16 | Merge pull request #1 from MrSautchuk/docs/adr-001 |
| `a5a817f` | 2026-09-24 | Merge pull request #1 from web3-fatec-olimpia-2026-2/docs/hub-central-marketplace-codigo-comentado-conclusao-marco1 |
| `038713b` | 2026-09-26 | Merge pull request #1 from osnrjr/docs/hub-central-marketplace-codigo-comentado-conclusao-marco1 |
| `75e592f` | 2026-09-26 | Merge pull request #5 from MrSautchuk/docs/hub-central-marketplace-codigo-comentado-conclusao-marco1 |
| `ef233e1` | 2026-10-02 | Merge pull request #2 from osnrjr/refactor/arquitetura-expandida |
| `f43c410` | 2026-10-02 | Merge pull request #6 from MrSautchuk/refactor/arquitetura-expandida |
| `3166631` | 2026-10-02 | Merge pull request #2 from web3-fatec-olimpia-2026-2/refactor/arquitetura-expandida |
| `ab7a967` | 2026-10-03 | Merge pull request #3 from osnrjr/refactor/arquitetura-expandida |
| `2463279` | 2026-10-03 | Merge pull request #7 from MrSautchuk/refactor/arquitetura-expandida |
| `7623981` | 2026-10-03 | Merge pull request #3 from web3-fatec-olimpia-2026-2/refactor/arquitetura-expandida |
| `f74f954` | 2026-10-03 | Merge pull request #4 from osnrjr/refactor/arquitetura-expandida |
| `793bdf8` | 2026-10-03 | Merge pull request #8 from MrSautchuk/refactor/arquitetura-expandida |
| `231ee49` | 2026-10-03 | Merge pull request #4 from web3-fatec-olimpia-2026-2/refactor/arquitetura-expandida |
| `cffe850` | 2026-10-03 | Merge pull request #5 from osnrjr/refactor/rotas-uuid-mitigacao-idor-bola |
| `1a357f5` | 2026-10-03 | Merge pull request #9 from MrSautchuk/refactor/rotas-uuid-mitigacao-idor-bola |
| `160b8d0` | 2026-10-03 | Merge pull request #5 from web3-fatec-olimpia-2026-2/refactor/rotas-uuid-mitigacao-idor-bola |
| `3731782` | 2026-10-03 | Merge pull request #6 from osnrjr/refactor/rotas-uuid-mitigacao-idor-bola |
| `95f8e6e` | 2026-10-03 | Merge pull request #10 from MrSautchuk/refactor/rotas-uuid-mitigacao-idor-bola |
| `31b0d43` | 2026-10-03 | Merge pull request #6 from web3-fatec-olimpia-2026-2/refactor/rotas-uuid-mitigacao-idor-bola |
| `c748310` | 2026-10-04 | Merge pull request #7 from osnrjr/refactor/configuracoes-log-e-parametros-de-precificacao |
| `afef65d` | 2026-10-04 | Merge pull request #11 from MrSautchuk/refactor/configuracoes-log-e-parametros-de-precificacao |
| `b6b7550` | 2026-10-04 | Merge pull request #7 from web3-fatec-olimpia-2026-2/refactor/configuracoes-log-e-parametros-de-precificacao |
| `38fed7a` | 2026-10-12 | Merge pull request #12 from MrSautchuk/fix-docs-adr-009-tabela-n-m-nao-composite-gof-recursivo |
| `317d088` | 2026-10-12 | Merge pull request #8 from web3-fatec-olimpia-2026-2/fix-docs-adr-009-tabela-n-m-nao-composite-gof-recursivo |
| `cac7507` | 2026-10-12 | Merge pull request #8 from osnrjr/fix-docs-adr-009-tabela-n-m-nao-composite-gof-recursivo |
| `b806137` | 2026-10-12 | Merge pull request #13 from MrSautchuk/fix-docs-adr-009-tabela-n-m-nao-composite-gof-recursivo |
| `a0d7a16` | 2026-10-12 | Merge pull request #9 from web3-fatec-olimpia-2026-2/fix-docs-adr-009-tabela-n-m-nao-composite-gof-recursivo |
| `e972133` | 2026-10-13 | Merge pull request #14 from MrSautchuk/fix-docs-adr-007-padrao-trava-de-limite-guardrail-sincronizacao |
| `de7d23a` | 2026-10-13 | Merge pull request #10 from web3-fatec-olimpia-2026-2/fix-docs-adr-007-padrao-trava-de-limite-guardrail-sincronizacao |
| `bf5e314` | 2026-10-13 | Merge pull request #15 from MrSautchuk/fix-docs-adr-011-padrao-estado-derivado-status-consolidado-anuncios |
| `72b9795` | 2026-10-13 | Merge pull request #11 from web3-fatec-olimpia-2026-2/fix-docs-adr-011-padrao-estado-derivado-status-consolidado-anuncios |
| `a26e823` | 2026-10-14 | chore(integracao): unifica hardening sprint2 com main, rotas UUID e suite de testes 100% verde |
| `7e2306c` | 2026-10-25 | chore(sync): sincroniza main local com upstream/main |
| `6a50e69` | 2026-10-25 | chore(merge): integra sprint 2 na main |
| `2fa3c05` | 2026-10-25 | Merge pull request #16 from MrSautchuk/feature/adequacao-template-web3 |
| `81d05d2` | 2026-10-25 | Merge pull request #12 from web3-fatec-olimpia-2026-2/feature/adequacao-template-web3 |
| `35e30b6` | 2026-10-25 | Merge pull request #24 from MrSautchuk/feature/adequacao-template-web3 |
| `82a144e` | 2026-10-27 | Merge pull request #23 from MrSautchuk/dependabot/pip/dj-database-url-gte-3.1.2 |
| `dcc5886` | 2026-10-27 | Merge pull request #22 from MrSautchuk/dependabot/pip/whitenoise-gte-6.12.0 |
| `3fbb645` | 2026-10-27 | Merge pull request #21 from MrSautchuk/dependabot/pip/pytest-cov-gte-7.1.0 |
| `159c29c` | 2026-10-27 | Merge pull request #20 from MrSautchuk/dependabot/pip/django-cors-headers-gte-4.9.0 |
| `a1bb1e0` | 2026-10-27 | Merge pull request #19 from MrSautchuk/dependabot/pip/urllib3-2.8.0 |
| `890fd27` | 2026-10-27 | Merge pull request #18 from MrSautchuk/dependabot/github_actions/actions/checkout-7 |
| `1e24785` | 2026-10-27 | Merge pull request #17 from MrSautchuk/dependabot/github_actions/actions/setup-python-7 |
| `7b358e2` | 2026-10-28 | Merge branch 'upstream/rafael' - integrar ADR-015 e limpeza de Zone.Identifier |
| `5c9851c` | 2026-10-28 | Merge remote-tracking branch 'upstream/main' |
| `b1c6a99` | 2026-10-28 | Merge pull request #18 from web3-fatec-olimpia-2026-2/dependabot/pip/cryptography-50.0.2 |
| `28c2f97` | 2026-10-28 | Merge pull request #16 from web3-fatec-olimpia-2026-2/dependabot/pip/django-6.1.2 |
| `8d2367e` | 2026-11-22 | Merge remote-tracking branch 'origin/davidson' |
| `fab8cb9` | 2026-11-22 | Merge remote-tracking branch 'upstream/dependabot/pip/drf-spectacular-gte-0.30.0' |
| `44d462e` | 2026-11-22 | Merge remote-tracking branch 'upstream/dependabot/pip/idna-3.20' |
| `e90a03f` | 2026-11-22 | Merge remote-tracking branch 'upstream/dependabot/pip/pycparser-3.12' |
| `0cdfeff` | 2026-11-22 | Merge remote-tracking branch 'upstream/dependabot/pip/pytest-gte-9.2.0' |
| `0c42f84` | 2026-11-22 | Merge remote-tracking branch 'upstream/dependabot/pip/ruff-gte-0.17.3' |
| `eb6ffbe` | 2026-11-22 | Merge remote-tracking branch 'origin/dependabot/pip/django-filter-gte-26.2' |
| `c453154` | 2026-11-22 | Merge remote-tracking branch 'origin/dependabot/pip/gunicorn-gte-26.2.0' |
| `80d8d43` | 2026-11-22 | Merge remote-tracking branch 'origin/dependabot/pip/markupsafe-3.0.4' |
| `4887ccf` | 2026-11-22 | Merge remote-tracking branch 'origin/dependabot/pip/idna-3.20' |
| `6a0f9b8` | 2026-11-22 | Merge remote-tracking branch 'origin/dependabot/pip/pycparser-3.12' |
