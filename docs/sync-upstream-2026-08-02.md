# Sincronização com upstream — 02/08/2026

Registro da sincronização do fork `raphastark/smtr-pipelines_v3` com o repositório
oficial da SMTR `RJ-SMTR/pipelines_v3`, com destaque para as alterações que afetam
**subsídio e remuneração das operadoras**.

## Situação encontrada

| Item | Valor |
| --- | --- |
| Upstream | `RJ-SMTR/pipelines_v3` (remote `upstream` adicionado nesta sincronização) |
| Fork antes | `0036485` — "fix: correct flow_folder_name for jae_riorotativo_auxiliar capture (#412)" (22/07/2026) |
| Upstream | `e56a0c3` — "Consolida views de viagens para consumo público e interno (#438)" (31/07/2026) |
| Divergência | 0 commits à frente, **19 commits atrás** |
| Ação | fast-forward (`git merge --ff-only upstream/master`) — sem conflitos |

O fork estava desatualizado justamente na janela em que a SMTR implementou a
**Resolução SMTR nº 3934/2026**, vigente desde 01/08/2026.

## Alterações críticas para subsídio e remuneração

### 1. Troca da fonte de viagens do subsídio a partir de 01/08/2026 (PR #312)

Esta é a mudança de maior impacto financeiro. A partir de
`DATA_SUBSIDIO_V25_INICIO = "2026-08-01"` (`queries/dbt_project.yml`), o cálculo do
subsídio deixa de usar a apuração legada e passa a usar a apuração da Resolução 3934:

| Modelo | Até 31/07/2026 | A partir de 01/08/2026 |
| --- | --- | --- |
| `subsidio/viagem_classificada.sql` | `projeto_subsidio_sppo.viagem_completa` | `monitoramento.viagem_valida` |
| `subsidio/staging/viagem_transacao_aux_v2.sql` | `projeto_subsidio_sppo.viagem_completa` | `monitoramento.viagem_valida` |
| `financeiro_interno/staging/subsidio_faixa_servico_dia_tipo_viagem_v2.sql` | `viagem_completa` | `viagem_valida` |

Os modelos fazem `union all` com corte por data, de forma que o histórico anterior
permanece calculado pela regra antiga (Resolução 3552, cujos parâmetros foram
limitados a viagens realizadas entre 01/06/2022 e 31/07/2026 pelo art. 14 da 3934).

### 2. Encerramento do pipeline legado de viagens SPPO (PR #312)

`pipelines/treatment__sppo_viagens/constants.py` passou a definir
`final_datetime = 2026-08-02` para `VIAGENS_SPPO_SELECTOR` e `VIAGENS_SPPO_D0_SELECTOR`
(a última execução em 01/08 produz as viagens iniciadas em 31/07). O selector de
snapshot (`VIAGENS_SPPO_SNAPSHOT_SELECTOR`) segue ativo.

### 3. Ajustes da Resolução 3934 no algoritmo de validação (PR #439)

Alterações em `queries/models/monitoramento/viagem_validacao.sql` e
`queries/models/monitoramento/staging/gps_segmento_viagem.sql`:

- **Segmentos de tolerância: `ROUND` → `CEIL`.** Art. 5º, §1º exige arredondamento
  para o inteiro imediatamente superior. Antes, um itinerário com 21 segmentos
  considerados gerava `round(2.1) = 2` toleranciais; agora gera `ceil(2.1) = 3`.
  Isso **afrouxa** o critério espacial e tende a aumentar o número de viagens válidas.
- **Prazo de envio: 2 dias úteis → 5 dias corridos (D+5).** Art. 8º.
  `indicador_prazo_envio` passou de uma contagem de `tipo_dia = 'Dia Útil'` no
  calendário para `date(datetime_processamento) <= date_add(data, interval 5 day)`.
- **Sobreposição de viagens (art. 7º, XI).** Viagens com inconsistência temporal
  (alteração retroativa, processamento anterior à chegada, fora do prazo) deixam de
  ser elegíveis para *invalidar* outra viagem por sobreposição. A regra de
  prevalência ficou explícita: vence a de captura mais recente; em caso de empate,
  a de menor `datetime_partida_considerada`. A tolerância de 5 minutos foi mantida
  (`datetime_diff(...) > 300` segundos).
- **Serviço divergente → convergente.** `max(servico_viagem != servico_gps)` virou
  `ifnull(logical_and(servico_viagem = servico_gps), true)`, e
  `indicador_servico_convergente` passou a **compor** `indicador_viagem_valida` —
  antes era apenas informativo. Isso **restringe** o critério.
- **Polaridade unificada dos indicadores** (`true` = critério atendido):

  | Antes | Agora |
  | --- | --- |
  | `indicador_viagem_sobreposta` | `indicador_viagem_nao_sobreposta` |
  | `indicador_shape_invalido` | `indicador_shape_valido` |
  | `indicador_acima_velocidade_max` | `indicador_abaixo_velocidade_max` |
  | `indicador_processamento_posterior_captura` | `indicador_sem_alteracao_retroativa` |
  | `indicador_processamento_anterior_chegada` | `indicador_processamento_apos_chegada` |
  | `indicador_servico_divergente` | `indicador_servico_convergente` |

  **Atenção:** consultas, dashboards e recursos administrativos que referenciam os
  nomes antigos quebram ou invertem sentido.
- **Reprocessamento por partições modificadas.** Nova macro
  `get_modified_partitions_filter` (com `max_age_days=5`, alinhado ao D+5) faz
  `gps_viagem`, `gps_segmento_viagem`, `viagem_validacao` e `viagem_valida`
  reprocessarem as partições de `viagem_informada` alteradas na janela, em vez de
  uma janela fixa de datas. A macro antiga foi preservada como
  `get_modified_partitions_snapshot` para os snapshots.
- **Janela do flow: 48h → 24h.** `VIAGEM_VALIDACAO_DELAY_HOURS` em
  `pipelines/treatment__viagem_validacao/constants.py`, e `initial_datetime` do
  `VIAGEM_VALIDACAO_SELECTOR` movido para `2026-08-01`.

### 4. Consolidação de views de viagem (PR #438) e viagem inferida (PR #444)

- Novas views: `datario/view_viagem_onibus_datario.sql` (consumo público) e
  `monitoramento_interno/view_viagem_monitoramento.sql` (consumo interno, unindo
  viagens legadas e novas).
- `monitoramento.viagem_valida` ganhou `consorcio` e colunas adicionais.
- Novo pipeline `treatment__viagem_inferida`.

### 5. Demais alterações (sem impacto no subsídio SPPO)

Rio Rotativo Digital (PRs #458, #460–#466): novos modelos de pagamento
(`ordem_pagamento_entidade_dia_riorotativo`, `ordem_pagamento_guardador_veiculo_dia_riorotativo`),
veículos, ativação e verificação de guardadores; testes de GTFS para trajeto
alternativo (#411); correção de trajetos alternativos em serviços circulares (#468);
exceções de julho Q1 (#407).

## Como manter o fork em dia

```bash
git remote add upstream https://github.com/RJ-SMTR/pipelines_v3
git fetch upstream master
git merge --ff-only upstream/master   # ou rebase, se houver commits locais
```
