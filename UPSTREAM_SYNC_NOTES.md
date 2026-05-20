# Sincronização com upstream `rj-smtr/pipelines_v3`

> Gerado em 2026-05-20, antes do fast-forward de `master`.
> Base local: `52e915c` (PR #122 — captura veículo).
> Base upstream: `d8ea7ad` (PR #197 — "Registra flow").
> **222 commits atrás, 0 à frente → fast-forward limpo, sem conflitos.**
> 523 arquivos modificados, +27.908 / −1.136 linhas.

---

## 1. Como ficou a migração no upstream

O upstream avançou bastante: 22 novos pipelines, snapshots, modelos dbt de
subsídio importados, novos pipelines de manutenção e controle. O flow mais
crítico do fluxo de subsídio (`treatment__subsidio_sppo_apuracao`) **continua
pendente** no `MIGRATION_PLAN.md` upstream (linha 266), mas todas as suas
dependências já foram migradas.

### 1.1 Pipelines novos (22)

**Captura (7)**
- `capture__gtfs` — substitui `pipelines/migration/br_rj_riodejaneiro_gtfs/`
- `capture__inmet_temperatura`
- `capture__rioonibus_rdo_rho` — substitui `migration/br_rj_riodejaneiro_rdo/`
- `capture__sonda_registros`
- `capture__sonda_viagem_informada`
- `capture__sppo_realocacao`
- `capture__sppo_registros`
- `capture__veiculo_fiscalizacao_lacre`

**Treatment (11)**
- `treatment__cadastro_veiculo`
- `treatment__datario`
- `treatment__gps_15_minutos_sppo`
- `treatment__gps_sonda`
- `treatment__gps_sppo`
- `treatment__monitoramento_temperatura`
- `treatment__monitoramento_veiculo`
- `treatment__operadora_cnpj` — nova arquitetura de cadastro de operadores
- `treatment__sppo_viagens`
- `treatment__veiculo_dia`
- `treatment__viagem_validacao`

**Controle / Manutenção (3)**
- `control__model_freshness`
- `maintenance__db_retention`
- `maintenance__janitor`

Nenhum pipeline foi removido.

### 1.2 Modelos dbt importados (relevantes para subsídio)

Diretórios novos em `queries/models/`:

- `dashboard_subsidio_sppo/` (+ `staging/`, `deprecated/`)
- `dashboard_subsidio_sppo_staging/`
- `dashboard_subsidio_sppo_v2/` (+ `staging/`, `deprecated/`)
- `projeto_subsidio_sppo/` (+ `staging/`, `deprecated/`)
- `subsidio/` (+ `staging/`)
- `financeiro_interno/` (+ `staging/`) — contém:
  - `subsidio_faixa_servico_dia_tipo_viagem.sql` (+ `v1`, `v2`)
  - `subsidio_penalidade_servico_faixa.sql` (+ `v1`, `v2`)
  - `subsidio_sumario_servico_dia_pagamento.sql`
- `dashboard_monitoramento_interno/`
- `monitoramento_interno/` (+ `staging/`)
- `veiculo/` (+ `staging/`)
- `datario/`
- `gtfs/staging/`

Total: **70 arquivos relacionados a subsídio** entram no fork — toda a árvore
de apuração de subsídio (dbt) está agora presente.

### 1.3 Snapshots

Diretório `queries/snapshots/` recebe novos arquivos:
- `monitoramento/snapshot_temperatura*.sql`
- `monitoramento/snapshot_veiculo_fiscalizacao_lacre.sql`
- `monitoramento/snapshot_viagem_completa.sql`
- `monitoramento/snapshot_viagem_planejada.sql`
- `veiculo/snapshot_sppo_veiculo_dia.sql`
- `veiculo/snapshot_veiculo_licenciamento_dia.sql`
- `cadastro/snapshot_autuacao_disciplinar_historico.sql`

---

## 2. Mudanças relevantes para a apuração de subsídio

Estas são as PRs do upstream que tocam diretamente em lógica de subsídio
(ordenado do mais recente para o mais antigo):

| PR | Modelo / efeito |
|----|-----------------|
| **#189** | Atualiza cálculo do `feed_end_date` em `feed_info_gtfs` + hot-fix em `subsidio_data_versao_efetiva` |
| **#188** | `[HOTFIX]` Refatora `subsidio_data_versao_efetiva` |
| **#195** | Migra e refatora `view_viagem_climatizacao`; exceção em `veiculo_dia` para tratamento de licenciamento |
| **#175** | `[HOTFIX]` Atualiza data de processamento em `veiculo_dia` |
| **#161** | Adiciona exceção no período de processamento de `veiculo_dia` |
| **#145** | Ponto facultativo 24/05/2026 (afeta calendário/apuração) |

Comparado com o que tracei na consulta anterior contra
`prefeitura-rio/pipelines_rj_smtr` (PRs #1410, #1446, #1459), o upstream v3 já
absorveu pelo menos parte dessas correções via #188/#189. Falta confirmar — após
o sync — se PRs como #1410 (reordenação do CASE em `viagens_remuneradas_v2`) e
#1446 (excepcionalidade abril Q2) também já foram portadas.

---

## 3. Infraestrutura / commons

Mudanças em `pipelines/common/` (+532 / −142 linhas, 17 arquivos):

- `capture/gps/` — `constants.py` (+72), `tasks.py` reescrita, `utils.py` novo
- `capture/veiculo/` — `tasks.py` ajustes, `utils.py` novo
- `capture/jae/constants.py` — alteração de IPs dos bancos (#177)
- `treatment/default_treatment/utils.py` — refatoração
- `utils/extractors/` — `ftp.py` refeito, novo `gdrive.py`, `api.py` ajustes
- `utils/implicit_ftp.py` → **renomeado** para `utils/ftp.py`
- Novo decorator de flow com timeout default (#160)

---

## 4. Hotfixes não relacionados a subsídio (relevantes)

- **#191** Coluna `modo` em `transacao_riocard`
- **#187** Join com tabela `cliente` na query de transação
- **#186** Flows de freshness
- **#177** IPs dos bancos `principal_db` e `transacao_db` da Jaé
- **#176** `get_previnity_date_range`
- **#172** Teste lacre
- **#171** Monitoramento temperatura
- **#168** Timeout do `integration__upload_transacao_cct` + teste `test_sincronizacao_tabelas`
- **#164** Adiciona `treatment__operadora_cnpj` no Dockerfile dos flows de cadastro
- **#158** Join nas tabelas de operadoras

---

## 5. Arquivos de orquestração / deploy

- `MIGRATION_PLAN.md` enxugou bastante (−166 / +44 linhas) — reflete pipelines já concluídos
- `queries/CHANGELOG.md` upstream está em **1.1.3 (2026-05-06)** — adiciona `gps_15_minutos_onibus_sppo` em `sources.yml`
- Workflows de CD reformulados (deploy de automations sem duplicação, #150-#155)
- `queries/selectors.yml` (+51 / −0 linhas) — novos selectors para os pipelines migrados

---

## 6. Verificações pós-sync (executadas)

### 6.1 PRs do repo antigo (`prefeitura-rio/pipelines_rj_smtr`) portadas?

Comparado `queries/models/dashboard_subsidio_sppo/staging/viagens_remuneradas_v2.sql`
no v3 sincronizado vs. o do repo antigo:

| PR antigo | Conteúdo | Status no v3 |
|---|---|---|
| **#1410** | Reordenação do CASE — exceção de 2/abril/2026 (18:00-23:59) avaliada antes do range de abril | ✅ **Portada** — bloco presente nas linhas 178-180 |
| **#1446** | Estende range de excepcionalidade de abril de **15 → 30/abr** e adiciona "Processo n° 000300.017825/2026-26" no comentário | ❌ **NÃO portada** — v3 ainda usa `between date('2026-04-01') and date('2026-04-15')` com comentário só do "Processo n° 000300.014987/2026-11" |

**Ação sugerida**: portar #1446 — 2 linhas em
`queries/models/dashboard_subsidio_sppo/staging/viagens_remuneradas_v2.sql`:
- `date('2026-04-15')` → `date('2026-04-30')`
- Comentário: adicionar "e Processo n° 000300.017825/2026-26"

### 6.2 `uv sync --all-packages`

✅ Rodou limpo: **281 pacotes resolvidos, 199 auditados**, sem conflitos.

⚠️ **Finding lateral**: o sync revela que o `uv.lock` do upstream está
desatualizado — não lista `capture-inmet-temperatura` como workspace member
embora o diretório `pipelines/capture__inmet_temperatura/` exista. O sync local
adiciona corretamente (+6 linhas). Reverti localmente para não divergir do
upstream; vale regenerar e commitar o `uv.lock` em PR futura. Não-bloqueante.

### 6.3 `dbt parse`

❌ **Não foi possível rodar neste ambiente**: o sandbox bloqueia
`hub.getdbt.com` (403). Sem ele, `dbt deps` falha e `dbt parse` aborta
porque os 4 packages declarados em `queries/packages.yml` (`dbt_utils`,
`audit_helper`, `dbt_profiler`, `dbt_expectations`) não podem ser
baixados. Precisa ser executado em ambiente com acesso à internet liberado
para o hub do dbt.

⚠️ **Finding real detectado antes do bloqueio** —
**chave YAML duplicada em `queries/dbt_project.yml`**: `planejamento:`
aparece nas linhas **467 e 477** dentro do bloco `models:`. O YAML
descarta silenciosamente a primeira ocorrência:

- Linha 467: `planejamento` sem subsection `staging`
- Linha 477: `planejamento` com `staging`

dbt emite `DuplicateYAMLKeysDeprecation` ao parsear. **Ação**: unificar
os dois blocos. Não muda comportamento (a 2ª já é a vigente), mas elimina
o warning.

### 6.4 Outros pontos

- O `treatment__subsidio_sppo_apuracao` ainda **não foi migrado** (linha 266
  do `MIGRATION_PLAN.md` upstream); todas as dependências
  (`treatment__sppo_viagens`, `treatment__veiculo_dia`, GPS, GTFS, INMET) já
  foram migradas — é o próximo passo natural.
- `queries/CHANGELOG.md` upstream está em **1.1.3 (2026-05-06)**.
