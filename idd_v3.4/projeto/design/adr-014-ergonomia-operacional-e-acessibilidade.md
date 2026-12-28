# ADR 014 — Ergonomia Operacional e Acessibilidade

> **Declaração de Integridade Acadêmica:** Este conteúdo foi produzido com auxílio de IA.

> **Relacionado:** o [ADR 022](adr-022-ergonomia-operacional-temas-e-grid.md) registra a mesma decisão. Em 28/12/2026, as seções 3 e 4 deste ADR, que estavam em branco, receberam o texto dele.

## 1. Contexto

**Ergonomia Operacional e Acessibilidade**: Operadores de armazém e gestores de e-commerce trabalham em ambientes variados (telas industriais de baixa luminosidade, dispositivos móveis em estoque e desktops de escritório), demandando interface com suporte a temas visuais ergonômicos e responsividade estrita sem quebra de layout.

## 2. Decisão

**Arquitetura de Apresentação com Suporte a Temas e Grid Responsivo**:
   - Criação de layout em grid ordenado e intuitivo na página inicial (`grid 4x2`) e barra de navegação sequencial sem *overflow* horizontal.
   - Mecanismo de persistência local (`localStorage`) suportando 4 modos visuais: Padrão, Claro (*Light*), Escuro (*Dark*) e Automático (*Sistema*), garantindo conforto visual a operadores de expedição.

## 3. Alternativa Descartada

**Deixar o layout fixo com um tema só e sem adaptação para celular**

  - Por que foi descartada: Ficaria muito ruim de enxergar em lugares com pouca luz e quebraria a tela nos dispositivos móveis do estoque.

## 4. Consequência

### Ganhos Reais:
- **Ergonomia Operacional Multiamplar**: Suporte a diferentes turnos e ambientes físicos de trabalho com alternância imediata de contraste e luminosidade.
- **Eficiência e Performance**: Zero overhead no banco de dados e zero requisições HTTP adicionais para persistência de tema.
- **Navegação Intuitiva e Sem Quebras**: Eliminação de barras de rolagem horizontal espúrias e agrupamento coerente de módulos na página principal.

### Custos e Limitações Assumidas:
- **Dependência de Armazenamento Local no Navegador**: Caso o operador limpe o cache e o armazenamento local do navegador, o tema reverte para o modo Padrão/Sistema até nova seleção.

## 5. Commit

- **Hash de Temas Visuais (Dark/Light/Sistema)**: `5dedfaa` — `feat(ui): adiciona suporte a 4 temas (padrao, claro, escuro e sistema) com persistencia local`.
- **Hash de Remodelagem da Home em Grid e Navbar**: `a4b7c89` — `feat(ui): ordenar navbar sequencial pós-logs e reestruturar layout da home em grid 4x2`.
- **Hash de Responsividade e Correção de Overflow**: `2a6a90a` — `fix(ui): ajusta responsividade da navbar e elimina overflow horizontal`.
