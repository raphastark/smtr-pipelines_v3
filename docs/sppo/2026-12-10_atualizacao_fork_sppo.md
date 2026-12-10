# Atualização do fork: o que mudou para o SPPO (04/09/2026 → 09/12/2026)

**Escopo.** Sincronização de `raphastark/smtr-pipelines_v3` com `RJ-SMTR/pipelines_v3`: de `135a7c1` (04/09/2026) para `4d0aecb` (09/12/2026). São 384 commits, 272 deles sem ser merge, em 640 arquivos. Este documento filtra o que afeta o **SPPO**, com foco em **subsídio** e **bilhetagem**. BRT e Sistema RIO ficam de fora, exceto quando uma mudança feita para eles altera o SPPO por tabela.

**Fontes.** Os CHANGELOGs de cada dataset ou pipeline e os diffs dos commits. Quando o CHANGELOG e o código divergem, vale o código, e a divergência aparece na seção 5.

---

## 1. Visão geral

O trimestre teve três frentes. A primeira é a consolidação da **Viagem 2.0**, a apuração a partir de `viagem_valida`, em vigor desde a V25 (01/08/2026). Junto com ela veio o **prazo de envio de 5 dias corridos** (V26, 16/08/2026), cuja aplicação foi flexibilizada por processo SEI em todas as quinzenas de 16/08 a 31/10. A segunda é a **blindagem da apuração** com pré-testes que bloqueiam o cálculo: consistência entre feed GTFS e OS, consistência do calendário e envio atrasado de viagens. A terceira é a **bilhetagem**: reclassificação das transações (Botoeira, EMV débito e crédito, PIX), limite do valor de rateio do crédito EMV à tarifa e mudança no ciclo das ordens de pagamento para evitar perda de dados.

Datas de vigência relevantes (`queries/dbt_project.yml`):

| Variável | Data | Significado |
|---|---|---|
| `DATA_SUBSIDIO_V25_INICIO` | 2026-08-01 | Resolução SMTR 3934/2026; `viagem_valida` passa a ser a base da apuração |
| `DATA_SUBSIDIO_V26_INICIO` | 2026-08-16 | Prazo de envio de viagens de até 5 dias corridos |
| `DATA_GTFS_V6_INICIO` | 2026-10-19 | Calendários de ponto facultativo com prefixo `F_` no GTFS |
| `data_final_pagamento_dinheiro` | 2026-06-28 | Fim do pagamento em dinheiro: "Botoeira" deixa de ser receita |

---

## 2. Subsídio

### 2.1 Escopo do cálculo restrito a `sistema = "SPPO"`

Três commits restringiram os modelos da apuração ao sistema SPPO:

- `viagem_classificada` (#686): desde a V25, lê de `viagem_valida` apenas `sistema = "SPPO"`.
- `viagens_remuneradas_v2` e `percentual_operacao_faixa_horaria_v2`: o #688 excluiu `sistema = "RIO"` a partir da V26, e o #723 trocou a regra para manter **somente** `sistema = "SPPO"`.

**Atenção:** a coluna `sistema` vem da macro `sistema_gtfs_case` e tem três valores: `SPPO` (route_type 700), `SPPO Executivo` (route_type 200) e `RIO`. A regra `= "SPPO"` exclui também o **SPPO Executivo**, e não só o Sistema RIO, que era a intenção declarada no #688. Se os executivos não entram no subsídio, a mudança é inócua. Se entram, viagens deles deixam de ser classificadas e remuneradas desde 01/08 (`viagem_classificada`) e 16/08 (`viagens_remuneradas_v2`). Vale confirmar com a equipe de apuração.

### 2.2 Exceções ao limite de viagens (`aux_viagem_remunerada_excecao`)

As exceções liberam viagens acima do teto da faixa (`indicador_viagem_dentro_limite = true`). Foram incluídas no período:

| Período | Faixa | Serviços | Processo |
|---|---|---|---|
| 16/08–31/08 | dia todo | 41 serviços (lista A + 472, 474, SV474, 476, 483, SV483, 492) | 000300.031939/2026-89 |
| 01/09–15/09 | dia todo | Lista A (34) | 000300.032741/2026-12 |
| 16/09–30/09 | dia todo | Lista A (34) | 000300.033379/2026-05 |
| 01/10–03/10 e 05/10–15/10 | dia todo | Lista A (34) | 000300.034004/2026-54 |
| 04/10 (eleição, 1º turno) | 06:00–20:59:59 | **todos** | 000399.031856/2026-48 |
| 25/10 (eleição, 2º turno) | 06:00–20:59:59 | **todos** | mesma regra do anterior |
| 14/11–15/11 | dia todo | Lista B (13) | 000399.040312/2026-77 |
| 16/11–20/11 | dia todo | Lista B (13) | 000399.040312/2026-77 |
| 21/11–30/11 | dia todo | Lista B + 104, 107 (15) | 000399.040312/2026-77 |

- **Lista A (34):** 104, 107, 109, 157, 160, 161, 162, 167, 169, 232, 319, 361, SV319, SN319, 409, 410, 416, 435, 456, 461, 473, 552, 583, 584, 805, SP805, LECD133, LECD134, LECD136, LECD138, LECD150, LECD151, LECD153, LECD154.
- **Lista B (13):** 426, 453, 472, 473, 474, SV474, 476, 483, SV483, 492, 867, 878, 954.

**Lacuna:** nenhuma exceção cobre **16/10 a 13/11** para os serviços da Lista A, que tiveram exceção contínua de 16/08 a 15/10. Pode ser intencional, ou um processo ainda não lançado.

### 2.3 Eleições: viagens sem transação

O `viagem_transacao_aux_v2` (#791) mantém o tipo original da viagem e força `indicador_sem_transacao = false` em 04/10 e 25/10. Com isso, a viagem não é reclassificada como "Sem transação" nem como "Validador fechado". A janela é pela **partida**, de 06:00 a 19:59:59. Ela não bate com a janela da exceção de limite (até 20:59:59): ver seção 5.

### 2.4 Prazo de envio (V26) e suas exceções (`aux_viagem_validacao_excecao`)

O modelo ephemeral `aux_viagem_validacao_excecao` (#642) foi criado para parametrizar a data limite de envio por período e fornecedor. As exceções vigentes para o SPPO (`fonte_viagem = "rioonibus"`) são:

| Quinzena | Data limite de envio | Processo |
|---|---|---|
| 16/08–31/08 | 08/09 | 000301.015075/2026-48 (Ofício SMTR 8656/2026) |
| 01/09–15/09 | 21/09 | 000301.015961/2026-71 (Ofício SMTR 9523/2026) |
| 16/09–30/09 | 07/10 | 000301.016828/2026-32 |
| 01/10–15/10 | 27/10 | 000301.016828/2026-32 e 000301.018035/2026-58 |
| 16/10–31/10 | 06/11 | 000301.018613/2026-56 |

Todas as quinzenas desde a V26 tiveram o prazo estendido. **A partir de 01/11 não há exceção**, e vale o prazo cheio de 5 dias.

Mudanças correlatas:

- A captura da Rio Ônibus migrou para a **API v1.1** (#751), com novo endpoint e o secret `rioonibus_api_v2`. A extração agora é diária, cobre o dia anterior e tem timeout de 600s. O modelo `staging_viagem_informada_rioonibus` passou a aceitar frações de segundo.
- A janela incremental de `viagem_validacao`, `viagem_valida`, `gps_viagem` e `gps_segmento_viagem` subiu de 5 para **6 dias** (#720). Assim, uma viagem enviada no último dia do prazo e capturada no dia seguinte ainda é validada. O prazo continua sendo verificado por `indicador_prazo_envio`.
- O atraso de 24h da validação foi removido (#664), e a espera pelo planejamento diário saiu da `viagem_informada` (#742).

### 2.5 Validação de viagens: desempate de sobreposições (#880)

Esta mudança altera **qual viagem é considerada válida** quando duas viagens do mesmo veículo se sobrepõem:

- **Desempate:** captura mais recente, depois partida mais antiga, depois processamento mais recente, depois menor ID. Datas preenchidas vencem datas ausentes, e a tolerância continua de 5 minutos.
- **Prioridade da viagem já armazenada:** na rodada incremental, uma viagem válida já gravada e não reprocessada vence a concorrente sobreposta.
- **Reprocessamento:** todas as viagens das partições dentro da janela de 6 dias passam a ser reprocessadas.
- **Viagens órfãs:** viagens sem par `(data, id_viagem)` em `viagem_informada` são descartadas da `viagem_validacao`.
- **Novos testes:** sobreposição acima de 300s (severidade `warn`) e correspondência entre `viagem_validacao` e `viagem_informada`.

Também mudou o `indicador_servico_planejado_os` (#664): ele passou a valer só para o SPPO, buscando sistema e consórcio por data e serviço, sem depender da faixa horária da OS.

### 2.6 GPS que alimenta as viagens

- **Desligamento da fonte `sppo`:** a captura antiga de GPS do SPPO (`capture__sppo_registros` e `capture__sppo_realocacao`) foi desativada em 24/11 (#917), porque a fonte está inativa. O GPS do SPPO vem hoje de Conecta e Zirix, enquanto a Cittati foi desativada em 26/10 (#793). O `view_gps_onibus` ganhou a coluna `sistema`.
- **Refatoração:** os modelos de GPS passaram a ser um por fonte física, sem alias dinâmico (#757). Os selectors agora são `gps_conecta`, `gps_zirix`, `gps_sppo` e assim por diante, e os antigos `gps`, `gps_15_minutos` e `gps_v2` saíram.
- **Correção de recomposição (#770):** as partições de GPS filtrado e tratado perdiam registros na virada do dia ou quando faltava captura numa data. Isso foi corrigido, e vale lembrar ao reprocessar períodos antigos.
- **GPS do validador Jaé:** passou a ser usado como fonte de GPS das viagens (`gps_viagem`) até 16/10 (Processo 000300.032337/2026-49). Na prática, beneficia as operadoras GTU/TUSE, que são Sistema RIO. Para o SPPO, o efeito é indireto: o filtro do `gps_validador` agora usa `tipo_documento_operadora` em vez de `modo` (#843).
- **Atraso do GPS da Conecta:** tolerância de 12h entre envio e servidor para a Conecta na janela de 06/10 20h a 07/10 07h (Ofício Consórcios 184/2026). Fora dela, a tolerância segue em 1h.

### 2.7 Planejamento (GTFS/OS), base do teto e da km planejada

- **Ponto facultativo `F_` (#773):** a partir do feed de 19/10/2026 (`DATA_GTFS_V6_INICIO`), serviços com prefixo `F_` são classificados como ponto facultativo. Eles só ficam ativos em datas marcadas no calendário manual.
- **Plano Verão (#970):** `S/U/D/F_VERAO` vale só para a OS "Verão", e `S/U/D/F_REG_VERAO` só para as demais. Isso evita somar as viagens dos dois calendários no mesmo dia, o que inflaria a quantidade de viagens planejadas e, por consequência, o teto. O `calendario` passou a ignorar o `calendar_dates` para esses calendários.
- **Janela do planejamento (#952):** a janela de `servico_planejado_faixa_horaria` foi estendida em +2 dias, alinhada ao planejamento diário.
- **Fim do `ordem_servico_trips_shapes_gtfs` (#889):** o modelo deixou de ser materializado para feeds da V25 em diante.
- **Contratos de dados do GTFS (#743, #781):** os arquivos brutos são validados antes do upload, com relationships e formato de `trip_headsign`. Uma OS reprovada é marcada no Redis e não é recapturada automaticamente (#887). A captura agora rastreia a linha da planilha "Controle OS" que originou o feed (#946).
- **Freshness:** freshness diário de `servico_planejado_faixa_horaria`, com alerta no Discord se o planejamento diário atrasar (#818).

### 2.8 Pré-testes que agora bloqueiam a apuração V25

O pré-teste do `treatment__subsidio_sppo_apuracao` passou a incluir:

| Teste | O que bloqueia | PR |
|---|---|---|
| `test_consistencia_planejamento_feed` | Partidas ou km do GTFS diferentes da OS, por feed, tipo de dia, tipo de OS, serviço, sentido e faixa (só SPPO; tolerâncias para eleições, ponto facultativo, Verão e feed 15/11) | #818, #875, #937, #940, #931 |
| `test_consistencia_calendario_manual` | `calendario` divergente da última captura da planilha do calendário manual | #958 |
| `test_consistencia_calendario__viagem_validacao` | Datas do calendário sem viagens, ou com `tipo_dia`/`feed_start_date` divergente | #958 |
| `test_envio_atrasado__viagem_informada` | Datas de viagem com 6 dias completos ou mais entre o primeiro e o último processamento | #962 |

Os testes de freshness saíram do pré-teste e foram para o `control__model_freshness` (`tag:freshness`). O pré-teste antigo do GPS `sppo` também foi removido.

### 2.9 Veículos (`veiculo_dia`)

Exceções de data de processamento do licenciamento:

- **16/08–31/08:** processamento até 10/09, por falha na captura.
- **01/09–15/09:** processamento até 28/09, por ausência de dados do STU.

Duas mudanças de captura e tratamento acompanham essas exceções:

- **Licenciamento e infração:** a captura passou para as 6h, com recaptura de 2 dias.
- **Lacre e vistoria (`veiculo_licenciamento_dia`):** o desempate agora usa o arquivo mais recente.

### 2.10 Painéis e visões

- **Painéis documentados:** viraram exposures `PAINEL_SUBSIDIO_ONIBUS`, `PAINEL_APURACAO_VIAGENS_ONIBUS`, `PAINEL_OPERACAO_ONIBUS`, `PAINEL_GPS_ONIBUS` e `PAINEL_BILHETAGEM_DIGITAL` (#518).
- **`monitoramento_servico_dia_v2`:** os totais duplicavam a partir da V25. Corrigido no #669, e a `vista` agora vem do planejamento diário (#657).
- **Novas visões de GPS:** `view_gps_onibus_8_dias` e `view_shape_onibus`.

---

## 3. Bilhetagem

### 3.1 Classificação das transações (`bilhetagem.transacao`, #692, #697, #705)

| Situação | `produto` | `tipo_transacao` | `tipo_usuario` | `meio_pagamento` | Valor |
|---|---|---|---|---|---|
| Botoeira **antes** de 28/06/2026 | Dinheiro (Botoeira) | (original) | Pagante | Dinheiro | mantido |
| Botoeira **a partir** de 28/06/2026 | Botoeira | **Gratuidade** | Botoeira | Botoeira | **nulo** |
| EMV sem "Crédito" | Cartão Bancário Débito | | | Cartão | |
| EMV com "Crédito" | Cartão Bancário Crédito | | | Cartão | |
| Débito PIX a bordo | PIX | | | **QRCode** | |
| QRCode Evento | Carteira | | | | |

Com o fim do dinheiro a bordo, a Botoeira (liberação manual da catraca) virou um registro sem receita, tratado como gratuidade. Antes, "Visa Internacional" era o rótulo de todo EMV. A correção de `tipo_usuario` também foi replicada no flow `treatment__jae_timestamps_divergentes`.

### 3.2 Valor de rateio do crédito EMV (`transacao_valor_ordem`)

Essas mudanças entraram como HOTFIX, **sem registro no CHANGELOG**:

1. **#697:** subtraía R$ 0,30 do `valor_transacao_rateio` de "Crédito EMV Bancário".
2. **#698:** substituiu essa regra. Quando o valor do crédito EMV excede a **tarifa vigente da linha** (`aux_linha_tarifa`, por sentido e validade), o rateio usa a tarifa.
3. **#703:** corrigiu a comparação de `sentido`, que é string (`'0'`), e não inteiro.

Na prática, o acréscimo cobrado no crédito não entra no rateio repassado às operadoras: a base é limitada à tarifa.

### 3.3 Ordens de pagamento: ciclo de captura e tratamento

**Incremental sem sobrescrever partições (#876).** `bilhetagem_consorcio_dia` e `bilhetagem_consorcio_operador_dia` substituíam a partição inteira de `data_ordem`. Ordens incluídas depois numa data já processada podiam sumir. Agora o modelo une os dados novos com os já gravados e deduplica pelo ID da ordem, com prioridade para os dados novos.

**Grade de horários (#944, #954):**

| Flow | Antes | Agora |
|---|---|---|
| `capture__jae_ordem_pagamento` | 10h | 10h + recapturas 11h, 12h, 15h, 18h; fim do filtro às 23:59:59 do dia |
| `capture__jae_transacao_ordem` | 12h, 14h | 11h, 12h, 15h, 18h; **falha se a ordem do dia ainda não foi gerada** |
| `capture__jae_integracao` | 5h; recaptura 7h, 10h | 10h; recaptura 11h, 12h, 15h, 18h; também checa a ordem do dia |
| `treatment__financeiro_bilhetagem` | 10:05 | 10:05 + 11:15, 12:15, 15:15, 18:15 (`fallback_run`) |
| `quality_check__ordem_pagamento` | 10:15 | 10:15 + 11:25, 12:25, 15:25, 18:25 |
| `treatment__transacao_ordem` | 13:15, 16:15 | 13:30, 16:30, 18:30, 19:30 |
| `treatment__integracao` | 12:15, 14:15, 16:15 | 12:30, 14:30, 16:30, 18:30, 19:30 |

A captura da relação transação–ordem e das integrações agora consulta `MAX(data_ordem)` no `ressarcimento_db` e só prossegue se a ordem do dia já existir. Isso evita capturar antes da Jaé gerar a ordem, que era causa de dados incompletos.

### 3.4 Integração tarifária: Bilhete Único Metropolitano (#313)

- **Matrizes de integração:** `matriz_integracao` ganhou transferências **BUM** e a coluna `tipo_bilhete_unico`, também incluída em `matriz_reparticao_tarifaria` (com tratamento da 4ª perna) e `aux_matriz_integracao_modo`. Foi criado o modelo `matriz_integracao_servico_modo`.
- **Validação de integrações:** `integracao_invalida` passou a validar integrações BUM e a lidar com serviços de mais de um modo. Clientes não cadastrados ficam fora do cálculo da integração.

### 3.5 Outras

- **Réplica privada:** a `transacao` é replicada em `rj-smtr-private` (#689) e exposta num **Data Clean Room** (`transacao_dcr`), com agregação mínima de 5 registros por `hash_cliente_cartao`.
- **Captura com Polars (#897):** a captura passou a ler o raw com Polars. O staging normaliza artefatos do histórico em pandas: `cpf` de estudante, `codigo_uap` do laudo PCD e `nr_logico_midia_operador`.
- **Ressarcimento de gratuidade de van (#738):** a partir de 02/10/2026, em `bilhetagem_consorcio_operador_dia` (TED 011-26). Não é SPPO, mas mexe no mesmo modelo financeiro.
- **Backup do BillingPay:** inclui `estacionamento_db` e novos excludes de tabelas temporárias. Sem efeito analítico.

---

## 4. Infraestrutura com efeito operacional

- **Redis:** migração para Redis Cluster com escrita dupla (#851, #964) e retry nas tasks de tratamento (#784). Os flows usam o Redis para guardar a última execução.
- **Notificações:** os testes notificam no Google Chat (planejamento) e no Discord, com as descrições definidas no dbt (#748, #763).
- **Dev:** em dev, os flows de tratamento baixam `queries/` do commit mais recente da branch (#840).
- **`log_bigquery`:** deduplicado, com colunas de auditoria (#835).

---

## 5. Pontos de atenção e divergências encontradas

1. **SPPO Executivo fora da apuração.** O filtro `sistema = "SPPO"` em `viagem_classificada` (V25+), `viagens_remuneradas_v2` e `percentual_operacao_faixa_horaria_v2` (V26+) exclui o `SPPO Executivo` (route_type 200). Confirmar se é intencional (seção 2.1).
2. **Janelas eleitorais desalinhadas.** A exceção de limite cobre as faixas de 06:00 a 20:59:59, enquanto a exceção de "sem transação" cobre partidas de 06:00 a 19:59:59. Viagens com partida entre 20h e 21h dos dias 04/10 e 25/10 ficam dentro do limite, mas continuam sujeitas à reclassificação como "Sem transação" ou "Validador fechado". Os CHANGELOGs também divergem ("06h às 21h" contra "06h às 20h").
3. **Lacuna nas exceções de limite.** Os serviços da Lista A não têm exceção entre 16/10 e 13/11, embora tenham tido de 16/08 a 15/10.
4. **`test_envio_atrasado` ignora as exceções de prazo.** O teste falha (severidade `error`) quando uma data tem 6 dias ou mais entre o primeiro e o último processamento, sem olhar o `aux_viagem_validacao_excecao`. Como as quinzenas de 16/08 a 31/10 tiveram prazos estendidos, até 27/10 para a 1ª de outubro, **reprocessar a apuração desses períodos tende a ser bloqueado pelo pré-teste**.
5. **CHANGELOG diferente do código nos prazos.** Para 16–30/09 (rioonibus), o CHANGELOG diz limite 06/10 e o código diz **07/10**. Para 16–31/08 (rioonibus), o CHANGELOG original diz 06/09 e o código diz **08/09**, ajustado pelo hotfix #683. Vale o código.
6. **Bilhetagem sem rastro no CHANGELOG.** As regras do valor de rateio do crédito EMV (#697 → #698 → #703) não estão no CHANGELOG de `bilhetagem`. O próprio CHANGELOG ainda registra "Remove R$ 0,30", regra que já foi substituída.
7. **Fonte `sppo` de GPS desligada.** Testes e consultas que filtrem `fonte_gps = "sppo"` para datas recentes vão retornar vazio. O freshness de `view_gps_onibus` já ignora `sppo` e `cittati`.

---

## Anexo: comandos de sincronização usados

```bash
git remote add upstream https://github.com/RJ-SMTR/pipelines_v3.git
git fetch upstream master
git push origin upstream/master:refs/heads/master   # fast-forward: o fork não tinha commits próprios
```
