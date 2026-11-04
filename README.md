# Organizador de Finanças

Aplicação local-first de gerenciamento de finanças pessoais voltada à importação, normalização, consolidação e análise de extratos bancários em CSV.

Funciona diretamente no navegador, sem necessidade de conta, servidor externo ou armazenamento em nuvem.

## Funcionalidades

- **Importação de extratos CSV** via upload/drag-and-drop, com detecção automática de formato e tratamento de encoding.
- **Consolidação multi-banco** reunindo transações de diferentes instituições em uma base única.
- **Deduplicação determinística** por *fingerprint* para evitar lançamentos repetidos ao reimportar extratos.
- **Normalização de dados** (datas, valores monetários, descrições e contrapartes).
- **Persistência local no navegador** usando IndexedDB via Dexie.
- **Interface de análise** com cards de resumo, tabela de transações (filtros, ordenação e paginação), agrupamento de contrapartes recorrentes e insights.
- **Exportação de dados** diretamente pelo navegador.

## Bancos suportados

| Instituição   | Formato      |
| ------------- | ------------ |
| Banco Inter   | CSV          |
| Nubank        | CSV          |
| Outros bancos | CSV genérico |

## Privacidade

Todos os extratos são processados e armazenados localmente no dispositivo do usuário. A aplicação não envia dados para servidores externos, não utiliza nuvem e não possui rastreamento.

## Tecnologias

- **Svelte 5** — interface reativa com Runes
- **TypeScript** — tipagem estática e arquitetura de domínio
- **Vite** — build e ambiente de desenvolvimento
- **Tailwind CSS v4** — estilização
- **IndexedDB + Dexie** — persistência local
- **PapaParse** — parsing de CSV
- **Vitest + fake-indexeddb** — testes automatizados (unitários, integração e carga)

## Executando localmente

Instale as dependências:

```bash
pnpm install
```

Inicie o servidor de desenvolvimento:

```bash
pnpm dev
```

Execute a suíte de testes:

```bash
pnpm test
```

Gere o build de produção:

```bash
pnpm build
```

## Arquitetura

- `src/importers/` — detecção de banco e parsers de CSV (Inter, Nubank e genérico)
- `src/normalization/` — padronização de datas, valores, descrições e contrapartes
- `src/domain/` — tipos, constantes e geração de fingerprint
- `src/pipeline/` — orquestração atômica de importação e deduplicação
- `src/db/` — schema e persistência local com Dexie
- `src/analytics/` — resumos financeiros, contrapartes recorrentes e insights
- `src/components/` e `src/stores/` — interface e estado reativo em Svelte 5

## Status do projeto

MVP funcional concluído com arquitetura local-first e cobertura de testes automatizados na camada de domínio, parsers, normalização e pipeline de importação.
