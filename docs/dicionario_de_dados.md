# Dicionário de dados

Cada arquivo de `dados/` corresponde a uma aba da planilha *Levantamento Bibliográfico* usada no TCC. Para cada coluna, a tabela mostra o **nome no CSV**, o **rótulo original** da planilha, uma **descrição** e, quando a coluna tem poucos valores distintos, os **valores** encontrados (com a frequência).

A planilha original, íntegra e sem alterações, está em `planilha_original/levantamento_bibliografico.xlsx`; os rótulos originais abaixo são os dessa planilha.

## Convenções gerais

- Codificação UTF-8 (com BOM, para o Excel abrir corretamente os acentos), separador vírgula, aspas duplas nas células com vírgula ou quebra de linha.
- Células vazias ficam vazias. Os valores `N/A`, `Não declarado`, `Não se aplica` e `Não avaliado` vêm da planilha e têm significado próprio (ver o Quadro de critérios no TCC); não foram convertidos em vazio.
- Células com vários valores mantêm o formato da planilha: `, ` entre critérios e bases (ex.: `I1, I2, I3`; `IEEE, CAPES`) e `; ` entre jurisdições (ex.: `GDPR: atende; LGPD: atende parcialmente`).
- Datas em ISO 8601 (`AAAA-MM-DD`). Períodos aparecem como `início/fim` (ex.: `2026-11-13/2026-11-27`).
- Famílias de requisitos: R1 a R10 (colunas `r1_…` a `r10_…`). Cobertura registrada só para as jurisdições declaradas pela fonte: `LGPD`, `GDPR`, `PIPL`, `Geral` (lei não específica) e `Outros`.

## Tratamentos aplicados à planilha

- Linhas e colunas vazias foram removidas.
- Hífens especiais (U+2010 e U+2011, que o Google Sheets insere em alguns textos como `Título‑Resumo`) foram trocados por hífen comum (`-`); espaços não separáveis e espaços nas pontas das células foram removidos.
- Datas no formato `dd/mm/aaaa` foram convertidas para ISO 8601 (622 células). Nenhuma data ficou sem conversão. Períodos como `13/11 a 27/11/2026` viraram `2026-11-13/2026-11-27`.
- `10_cobertura_r1_r10.csv`, coluna `pct_cobertura`: `36,4%` virou `36.4` (número de 0 a 100, ponto decimal).
- `05_triagem_literatura.csv`, coluna `grupo`: na planilha o grupo aparece só na primeira linha de cada bloco (células mescladas); no CSV foi repetido em todas as linhas do bloco.
- `03_strings_candidatas.csv`: o cabeçalho de duas linhas da planilha (dimensões 1 a 7 e observações por base) virou uma linha só (`dim_1` … `dim_7`, `obs_acm`, `obs_ieee`, `obs_capes`).
- As abas `Cobertura R1-R10 (Consolidado)` e `Matriz_de_Síntese` têm fórmulas na planilha; os CSVs trazem os **valores calculados**. A cobertura pode ser recalculada a partir das fichas de extração (`09_extracao_solucoes.csv` e `06_extracao_literatura.csv`).
- Nenhum valor de conteúdo (classificações, notas, motivos, textos) foi alterado.

### Observações sobre os dados

- `08_triagem_solucoes.csv`: a coluna `ex4` (duplicata) foi acrescentada à planilha em 01/12/2026, com `Não` em todas as linhas, para que as colunas correspondam aos critérios EX1 a EX5 do TCC. Os identificadores das soluções vão de S001 a S082; **S077 não existe** na planilha (81 soluções triadas).
- `07_plano_busca_solucoes.csv`: `n_candidatas` e `n_elegiveis` registram a situação de cada consulta no momento da busca; os totais finais de soluções triadas e incluídas (81 e 42) estão em `08_triagem_solucoes.csv`.
- `06_extracao_literatura.csv`: `limitacoes_declaradas` ficou vazia nas 93 fichas (campo não coletado para estudos da Frente 1).
- `11_matriz_sintese.csv`: o escopo do TCC são LGPD, GDPR e PIPL; coberturas registradas apenas para `Outros` não entram em `n_familias_cobertas`. A coluna `uso_no_texto` lista as seções do TCC que usam a fonte (texto livre), não os valores da aba Listas.
- `12_listas.csv`: em 01/12/2026 foram acrescentados à lista os valores efetivamente usados nas abas: idiomas `de` e `id` (registros excluídos por E3), fase `Não declarada` e as combinações de base da leitura `Título, Resumo, Palavras-chave` e `Resumo, Texto completo`.

### Regras de cálculo

- `n_familias_cobertas` (`11_matriz_sintese.csv`) conta as famílias R1–R10 com cobertura `atende` ou `atende parcialmente` em pelo menos uma das jurisdições LGPD, GDPR, PIPL ou Geral. Cobertura registrada somente para `Outros` não entra na contagem.
- `pct_cobertura` = (`atende` + `atende_parcialmente`) ÷ `fontes_declaram_jurisdicao` × 100.

## `00_readme_planilha.csv`

Aba de origem: **README** · 3 linhas · 2 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `secao` | Seção | Título da seção do README original da planilha. | `INSTRUÇÕES RÁPIDAS` (1); `MATRIZ_DE_SÍNTESE: COLUNAS` (1); `OUTRAS ABAS` (1) |
| `conteudo` | Conteúdo | Texto de instruções da seção. | texto livre (3 preenchidas) |

## `01_uso_ia.csv`

Aba de origem: **Uso_IA** · 12 linhas · 5 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `data` | Data | Data (ISO 8601) ou intervalo 'início/fim' do uso. | `2026-08-06` (1); `2026-08-18` (1); `2026-08-22` (1); `2026-09-16` (1); `2026-11-18` (1); `2026-11-20` (1); `2026-11-26` (1); `2026-11-13/2026-11-27` (1); `2026-11-24/2026-11-26` (1); `2026-11-26/2026-11-27` (1); `2026-11-30/2026-12-01` (1); `2026-12-01` (1) |
| `problema_situacao` | Problema / Situação | Problema ou situação que motivou o uso da IA. | texto livre (12 preenchidas) |
| `uso` | Uso | O que foi pedido à ferramenta. | texto livre (12 preenchidas) |
| `modelo` | Modelo | Ferramenta ou modelo utilizado. | `Claude Code (Sonnet 5.5)` (9); `Claude Code (deepseek)` (2); `ChatGPT 5.4 Mini` (1) |
| `resultado` | Resultado | Resultado obtido. | texto livre (12 preenchidas) |

## `02_levantamento_inicial.csv`

Aba de origem: **Levantamento_Inicial** · 7 linhas · 6 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `id` | # | Número da dimensão analítica (1 a 7). | `1` (1); `2` (1); `3` (1); `4` (1); `5` (1); `6` (1); `7` (1) |
| `dimensao_analitica` | Dimensão analítica | Nome da dimensão. | texto livre (7 preenchidas) |
| `descritores_principais` | Descritores principais | Descritores centrais da dimensão. | texto livre (7 preenchidas) |
| `termos_relacionados` | Termos relacionados- sinônimos | Sinônimos e termos relacionados. | texto livre (7 preenchidas) |
| `string_busca_sugerida` | String de busca sugerida | String booleana sugerida para a dimensão. | texto livre (7 preenchidas) |
| `finalidade` | Finalidade | Finalidade da dimensão no levantamento. | texto livre (7 preenchidas) |

## `03_strings_candidatas.csv`

Aba de origem: **Strings_Candidatas** · 4 linhas · 13 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `status` | Status | Situação da string (Testada, Refinada ou Final). | `Testada` (2); `Refinada` (1); `Final` (1) |
| `data` | Data | Data do teste (ISO 8601). | `2026-08-22` (2); `2026-08-26` (1); `2026-10-07` (1) |
| `string` | String | String de busca completa. | texto livre (4 preenchidas) |
| `dim_1` | 1 | Dimensão 1 (processo de desenvolvimento) presente na string: 'X' ou vazio. | `X` (4) |
| `dim_2` | 2 | Dimensão 2 (tecnologias e frameworks) presente: 'X' ou vazio. | vazia |
| `dim_3` | 3 | Dimensão 3 (governança e compliance) presente: 'X' ou vazio. | texto livre (1 preenchidas) |
| `dim_4` | 4 | Dimensão 4 (privacidade por design e compliance automatizado) presente: 'X' ou vazio. | `X` (3) |
| `dim_5` | 5 | Dimensão 5 (jurisdição brasileira) presente: 'X' ou vazio. | texto livre (2 preenchidas) |
| `dim_6` | 6 | Dimensão 6 (jurisdição europeia) presente: 'X' ou vazio. | texto livre (2 preenchidas) |
| `dim_7` | 7 | Dimensão 7 (jurisdição chinesa) presente: 'X' ou vazio. | texto livre (2 preenchidas) |
| `obs_acm` | ACM | Resultado e observação do teste na ACM. | texto livre (4 preenchidas) |
| `obs_ieee` | IEEE | Resultado e observação do teste na IEEE. | texto livre (4 preenchidas) |
| `obs_capes` | CAPES | Resultado e observação do teste no Portal CAPES. | texto livre (4 preenchidas) |

## `04_plano_busca_literatura.csv`

Aba de origem: **Plano_de_Busca (Literatura Acadêmica)** · 3 linhas · 11 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `tema_area` | Tema/Área | Tema da busca. | texto livre (3 preenchidas) |
| `objetivo_geral` | Objetivo Geral | Objetivo geral da busca. | texto livre (3 preenchidas) |
| `pergunta_pesquisa` | Pergunta de Pesquisa (PICO/SPIDER/Outros) | Pergunta de pesquisa. | texto livre (3 preenchidas) |
| `base_dados` | Bases de Dados | Base consultada (IEEE, CAPES, ACM). | `IEEE` (1); `CAPES` (1); `ACM` (1) |
| `campos_busca` | Campos de Busca (título/resumo/palavras‑chave) | Campos em que a string foi aplicada. | `Título, resumo e palavras-chave` (3) |
| `string_busca_1` | String de Busca #1 | String base. | texto livre (3 preenchidas) |
| `string_busca_2` | String de Busca #2 | Adaptação da string à sintaxe da base. | texto livre (3 preenchidas) |
| `filtros` | Filtros (ano, idioma, tipo de doc.) | Filtros aplicados. | texto livre (3 preenchidas) |
| `data_busca` | Data da Busca | Data da busca (ISO 8601). | `2026-11-15` (2); `2026-11-18` (1) |
| `n_resultados` | Nº de Resultados | Número de resultados retornados. | `271` (1); `155` (1); `83` (1) |
| `observacoes` | Observações | Observações sobre a execução da busca. | texto livre (3 preenchidas) |

## `05_triagem_literatura.csv`

Aba de origem: **Triagem (Literatura Acadêmica)** · 475 linhas · 19 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `grupo` | Grupo | Grupo de triagem (A a E) no primeiro registro de cada grupo; células seguintes ficam vazias até o próximo grupo. Ver nota no README. | `D` (281); `A` (66); `E` (61); `B` (36); `C` (31) |
| `id` | ID | Identificador do registro (T001 a T475). | texto livre (475 preenchidas) |
| `base` | Base | Base(s) em que o registro foi encontrado. | `IEEE` (244); `CAPES` (128); `ACM` (69); `IEEE, CAPES` (20); `ACM, IEEE` (7); `ACM, CAPES` (7) |
| `titulo` | Título | Título. | texto livre (475 preenchidas) |
| `autores` | Autores | Autoria. | texto livre (475 preenchidas) |
| `ano` | Ano | Ano de publicação. | `2025` (112); `2026` (94); `2022` (81); `2024` (69); `2023` (64); `2021` (55) |
| `periodico_conferencia` | Periódico/Conferência | Veículo de publicação. | texto livre (475 preenchidas) |
| `doi_url` | DOI/URL | DOI ou URL. | texto livre (475 preenchidas) |
| `idioma` | Idioma | Idioma (pt, en, es, outro). | `en` (472); `pt` (1); `de` (1); `id` (1) |
| `tipo_documento` | Tipo de Documento | Tipo de documento. | `Artigo de conferência` (249); `Artigo de periódico` (155); `Livro` (49); `Outro` (14); `Capítulo de livro` (7); `Pré-print` (1) |
| `acesso` | Acesso (Aberto ou Fechado) | Tipo de acesso. | `Fechado` (305); `Aberto` (166); `Não verificado` (4) |
| `criterio_inclusao` | Critério de Inclusão | Critérios de inclusão atendidos (I1–I3) ou N/A. | `I3` (381); `I1, I2, I3` (93); `I2, I3` (1) |
| `criterio_exclusao` | Critério de Exclusão | Critério de exclusão aplicado (E1–E6) ou N/A. | `E1` (301); `N/A` (93); `E4` (60); `E6` (14); `E2, E4` (4); `E5` (1); `E3` (1); `E1, E3` (1) |
| `motivo_exclusao` | Motivo da Exclusão | Motivo da exclusão. | texto livre (475 preenchidas) |
| `situacao_triagem` | Situação (Título‑Resumo ou Texto Completo) | Etapa em que a decisão foi tomada. | `Título-Resumo` (471); `Texto Completo` (4) |
| `decisao` | Decisão (Incluir/Excluir/Dúvida) | Decisão da triagem. | `Excluir` (382); `Incluir` (93) |
| `revisor` | Revisor(a) | Quem decidiu ou revisou. | `IA (1ª triagem)` (344); `Autora (Análise e Revisão)` (131) |
| `data_decisao` | Data da Decisão | Data da decisão (ISO 8601). | `2026-11-20` (344); `2026-11-22` (66); `2026-11-26` (65) |
| `notas` | Notas | Notas da triagem. | texto livre (475 preenchidas) |

## `06_extracao_literatura.csv`

Aba de origem: **Extração (Literatura Acadêmica)** · 93 linhas · 23 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `id` | Código (ID da Triagem) | ID do estudo na triagem. | texto livre (93 preenchidas) |
| `referencia` | Referência | Referência bibliográfica. | texto livre (93 preenchidas) |
| `ano` | Ano | Ano. | `2025` (22); `2024` (18); `2022` (15); `2023` (14); `2021` (13); `2026` (11) |
| `base_dados` | Base de dados | Base(s) de origem. | `IEEE` (31); `CAPES` (30); `ACM` (23); `IEEE, CAPES` (7); `ACM, IEEE` (2) |
| `tipo_estudo` | Tipo de estudo | Tipo de estudo. | `Proposta de solução` (50); `Revisão Sistemática` (11); `Survey` (9); `Teórico/Conceitual` (8); `Experimental` (6); `Observacional` (5); `Estudo de Caso` (4) |
| `fase_ciclo` | Fase do ciclo de desenvolvimento | Fase do SDLC. | `Transversal` (35); `Requisitos` (26); `Implementação` (12); `Projeto/Arquitetura` (6); `Integração e entrega (CI/CD)` (5); `Teste/Verificação` (5); `Operação e monitoramento` (4) |
| `mecanismo` | Mecanismo (PbD, policy as code, IaC, outros) | Mecanismo de compliance. | texto livre (93 preenchidas) |
| `camada_atuacao` | Camada de atuação | Camada de atuação (Decisória, Normativa, Técnica). | `Técnica` (59); `Normativa` (21); `Decisória` (13) |
| `grau_automacao` | Grau de automação | Grau de automação. | `Não se aplica` (37); `Semi-automatizado` (21); `Automatizado` (20); `Manual` (15) |
| `jurisdicao_declarada` | Jurisdição declarada | Jurisdição(ões) declarada(s). | `GDPR` (38); `Geral` (31); `GDPR; Outros` (12); `LGPD` (8); `LGPD; GDPR` (3); `Outros` (1) |
| `limitacoes_declaradas` | Limitações declaradas | Limitações declaradas pela fonte. Vazia nas 93 fichas da Frente 1 (campo não coletado para estudos); preenchida na Frente 2 (aba 09). | vazia |
| `r1_base_legal_consentimento` | R1 – Base legal e consentimento | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r2_finalidade_minimizacao` | R2 – Finalidade e minimização | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (78); `GDPR: atende parcialmente` (8); `GDPR: atende` (3); `LGPD: atende` (2); `Geral: atende parcialmente` (1); `LGPD: atende parcialmente` (1) |
| `r3_transparencia_direitos` | R3 – Transparência e direitos | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r4_seguranca_tratamento` | R4 – Segurança do tratamento | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r5_privacidade_concepcao_padrao` | R5 – Privacidade desde a concepção por padrão | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r6_avaliacao_impacto_risco` | R6 – Avaliação de impacto e risco | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (74); `Geral: atende parcialmente` (9); `GDPR: atende` (3); `GDPR: atende parcialmente` (3); `LGPD: atende` (3); `LGPD: atende parcialmente` (1) |
| `r7_prestacao_contas_auditoria` | R7 – Prestação de contas e auditoria | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r8_governanca_organizacional` | R8 – Governança organizacional | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r9_transferencia_localizacao` | R9 – Transferência e localização | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (93 preenchidas) |
| `r10_notificacao_incidentes` | R10 – Notificação de incidentes | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (90); `GDPR: atende parcialmente` (1); `GDPR: atende` (1); `LGPD: atende` (1) |
| `status` | Status | Situação da ficha. | `Concluído` (93) |
| `observacoes` | Observações | Observações da extração. | texto livre (93 preenchidas) |

## `07_plano_busca_solucoes.csv`

Aba de origem: **Plano_de_Busca (Soluções de Mercado)** · 47 linhas · 11 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `id_busca` | ID da busca | Identificador da busca (P1…). | texto livre (47 preenchidas) |
| `tipo_consulta` | Consulta (Principal, Complementar ou Referência cruzada) | Tipo de consulta. | `Complementar` (41); `Principal` (6) |
| `canal` | Canal | Canal de busca. | `Repositório aberto` (42); `Documentação de fornecedor` (4); `Documentação de nuvem ou CI/CD` (1) |
| `termos_pesquisados` | Termos pesquisados (consulta executada) | Consulta executada. | texto livre (47 preenchidas) |
| `filtros` | Filtros aplicados | Filtros aplicados. | texto livre (47 preenchidas) |
| `data_busca` | Data da busca | Data (ISO 8601). | `2026-11-24` (42); `2026-11-25` (5) |
| `n_resultados_examinados` | Nº de resultados examinados | Resultados examinados. | texto livre (47 preenchidas) |
| `n_candidatas` | Nº de soluções candidatas | Soluções candidatas. | `0` (29); `1` (6); `6` (3); `3` (3); `8` (2); `5` (1); `4` (1); `7` (1); `2` (1) |
| `n_elegiveis` | Nº de soluções elegíveis | Soluções elegíveis. | `0` (36); `1` (4); `4` (3); `5` (2); `2` (1); `6` (1) |
| `motivo_encerramento` | Motivo de encerramento da busca | Critério de parada. | texto livre (47 preenchidas) |
| `observacoes` | Observações | Observações. | texto livre (30 preenchidas) |

## `08_triagem_solucoes.csv`

Aba de origem: **Triagem (Soluções de Mercado)** · 81 linhas · 25 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `id` | ID | Identificador da solução (S001…). | texto livre (81 preenchidas) |
| `nome` | Nome da solução | Nome. | texto livre (81 preenchidas) |
| `tipo` | Tipo (Comercial ou Aberta) | Comercial ou Aberta. | `Aberta` (70); `Comercial` (11) |
| `fornecedor_mantenedor` | Fornecedor ou mantenedor | Fornecedor ou mantenedor. | texto livre (81 preenchidas) |
| `consulta_origem` | Consulta de origem | Tipo de consulta que a encontrou. | `Complementar` (55); `Principal` (20); `Referência cruzada` (6) |
| `canal` | Canal | Canal. | `Repositório aberto` (61); `Documentação de fornecedor` (11); `Estudo da Frente 1` (6); `Documentação de nuvem ou CI/CD` (3) |
| `url_principal` | URL principal | URL principal. | texto livre (81 preenchidas) |
| `data_acesso` | Data de acesso | Data de acesso (ISO 8601). | `2026-11-25` (65); `2026-11-26` (16) |
| `versao` | Versão | Versão ou data do último push. | texto livre (81 preenchidas) |
| `in1` | IN1 | Critério de inclusão IN1 (Atende/Não atende). | `Atende` (72); `Não atende` (8); `Não avaliado` (1) |
| `in2` | IN2 | Critério IN2. | `Atende` (77); `Não avaliado` (4) |
| `in3` | IN3 | Critério IN3. | `Atende` (56); `Não atende` (17); `Não avaliado` (8) |
| `in4` | IN4 | Critério IN4. | `Atende` (76); `Não avaliado` (5) |
| `in5` | IN5 | Critério IN5. | `Atende` (65); `Não avaliado` (9); `Não atende` (7) |
| `ex1` | EX1 | Critério de exclusão EX1 (Sim/Não). | `Não` (70); `Não avaliado` (8); `Sim` (3) |
| `ex2` | EX2 | Critério EX2. | `Não` (81) |
| `ex3` | EX3 | Critério EX3. | `Não` (80); `Sim` (1) |
| `ex4` | EX4 | Critério de exclusão EX4: duplicata entre bases ou repetição do registro na mesma base (Sim/Não). Preenchido com 'Não' em todas as linhas (nenhuma duplicata registrada; a coluna 'Duplicata de' está vazia). | `Não` (81) |
| `ex5` | EX5 | Critério EX5. | `Não` (71); `Sim` (10) |
| `decisao` | Decisão (Incluir, Excluir ou Dúvida) | Decisão da triagem. | `Incluir` (42); `Excluir` (39) |
| `motivo_decisao` | Motivo da decisão | Motivo. | texto livre (81 preenchidas) |
| `duplicata_de` | Duplicata de (ID) | ID da solução da qual esta é duplicata. | vazia |
| `estudos_frente1_citam` | Estudos da Frente 1 que citam (IDs) | IDs de estudos da Frente 1 que citam a solução. | texto livre (7 preenchidas) |
| `revisor` | Revisor(a) | Quem decidiu ou revisou. | `Autora (Análise e Revisão)` (62); `IA (1ª triagem)` (19) |
| `notas` | Notas | Notas. | texto livre (81 preenchidas) |

## `09_extracao_solucoes.csv`

Aba de origem: **Extração (Soluções de Mercado)** · 42 linhas · 21 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `id` | ID (mesmo da Triagem) | ID da solução. | texto livre (42 preenchidas) |
| `nome` | Nome da solução | Nome. | texto livre (42 preenchidas) |
| `tipo` | Tipo (Comercial ou Aberta) | Comercial ou Aberta. | `Aberta` (39); `Comercial` (3) |
| `fase_ciclo` | Fase do ciclo de desenvolvimento | Fase do SDLC. | `Transversal` (15); `Integração e entrega (CI/CD)` (10); `Não declarada` (6); `Operação e monitoramento` (4); `Implementação` (4); `Teste/Verificação` (3) |
| `mecanismo` | Mecanismo (PbD, policy as code, IaC, outros) | Mecanismo. | texto livre (42 preenchidas) |
| `camada_atuacao` | Camada de atuação | Camada. | `Técnica` (38); `Normativa` (4) |
| `grau_automacao` | Grau de automação | Grau de automação. | `Semi-automatizado` (21); `Automatizado` (20); `Manual` (1) |
| `jurisdicao_declarada` | Jurisdição declarada | Jurisdição(ões) declarada(s). | `GDPR; Outros` (13); `GDPR` (12); `Geral` (8); `LGPD` (3); `Outros` (2); `Geral; Outros` (1); `LGPD; GDPR; PIPL; Outros` (1); `GDPR; Geral; Outros` (1); `GDPR; PIPL` (1) |
| `limitacoes_declaradas` | Limitações declaradas | Limitações. | texto livre (42 preenchidas) |
| `r1_base_legal_consentimento` | R1 – Base legal e consentimento | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (42 preenchidas) |
| `r2_finalidade_minimizacao` | R2 – Finalidade e minimização | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (42 preenchidas) |
| `r3_transparencia_direitos` | R3 – Transparência e direitos | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (42 preenchidas) |
| `r4_seguranca_tratamento` | R4 – Segurança do tratamento | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (42 preenchidas) |
| `r5_privacidade_concepcao_padrao` | R5 – Privacidade desde a concepção por padrão | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (34); `Geral: atende parcialmente` (3); `GDPR: atende parcialmente` (2); `GDPR: atende` (2); `Outros: atende` (1) |
| `r6_avaliacao_impacto_risco` | R6 – Avaliação de impacto e risco | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (42 preenchidas) |
| `r7_prestacao_contas_auditoria` | R7 – Prestação de contas e auditoria | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (28); `GDPR: atende parcialmente` (7); `Geral: atende parcialmente` (4); `Outros: atende parcialmente` (2); `GDPR: atende` (1) |
| `r8_governanca_organizacional` | R8 – Governança organizacional | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (39); `GDPR: não atende` (1); `GDPR: atende parcialmente` (1); `Geral: atende parcialmente` (1) |
| `r9_transferencia_localizacao` | R9 – Transferência e localização | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | `Não declarado` (37); `GDPR: atende parcialmente` (4); `LGPD: atende parcialmente` (1) |
| `r10_notificacao_incidentes` | R10 – Notificação de incidentes | Cobertura da família de requisitos: '<jurisdição>: atende', '<jurisdição>: atende parcialmente', '<jurisdição>: não atende' (várias separadas por '; ') ou 'Não declarado'. | texto livre (42 preenchidas) |
| `status` | Status | Situação da ficha. | `Concluído` (42) |
| `observacoes` | Observações | Observações. | texto livre (42 preenchidas) |

## `10_cobertura_r1_r10.csv`

Aba de origem: **Cobertura R1-R10 (Consolidado)** · 120 linhas · 10 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `familia` | Família de requisitos | Família R1–R10. | `R1 – Base legal e consentimento` (12); `R2 – Finalidade e minimização` (12); `R3 – Transparência e direitos` (12); `R4 – Segurança do tratamento` (12); `R5 – Privacidade desde a concepção por padrão` (12); `R6 – Avaliação de impacto e risco` (12); `R7 – Prestação de contas e auditoria` (12); `R8 – Governança organizacional` (12); `R9 – Transferência e localização` (12); `R10 – Notificação de incidentes` (12) |
| `jurisdicao` | Jurisdição | LGPD, GDPR, PIPL ou Geral. | `LGPD` (30); `GDPR` (30); `PIPL` (30); `Geral` (30) |
| `frente` | Frente | Frente 1, Frente 2 ou Total. | `Frente 1` (40); `Frente 2` (40); `Total` (40) |
| `atende` | Atende | Nº de fontes que atendem. | `0` (75); `3` (15); `1` (14); `2` (9); `6` (2); `4` (1); `5` (1); `8` (1); `11` (1); `13` (1) |
| `atende_parcialmente` | Atende parcialmente | Nº de fontes que atendem parcialmente. | texto livre (120 preenchidas) |
| `nao_atende` | Não atende | Nº de fontes que não atendem. | `0` (114); `1` (6) |
| `sem_mencao` | Sem menção na família | Nº de fontes que declaram a jurisdição mas não mencionam a família. | texto livre (120 preenchidas) |
| `fontes_declaram_jurisdicao` | Fontes que declaram a jurisdição | Base do percentual. | `2` (20); `11` (10); `4` (10); `15` (10); `53` (10); `28` (10); `81` (10); `0` (10); `31` (10); `10` (10); `41` (10) |
| `pct_cobertura` | % com alguma cobertura | Percentual (0–100, ponto decimal) de fontes com cobertura 'atende' ou 'atende parcialmente'. | texto livre (110 preenchidas) |
| `observacoes` | Observações | Observações. | vazia |

## `11_matriz_sintese.csv`

Aba de origem: **Matriz_de_Síntese** · 135 linhas · 22 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `id` | ID | ID do estudo (T…) ou da solução (S…). | texto livre (135 preenchidas) |
| `frente` | Frente | Frente 1 ou Frente 2. | `Frente 1` (93); `Frente 2` (42) |
| `referencia_solucao` | Referência / Solução | Referência ou nome da solução. | texto livre (135 preenchidas) |
| `fase_ciclo` | Fase do ciclo de desenvolvimento | Fase do SDLC. | `Transversal` (50); `Requisitos` (26); `Implementação` (16); `Integração e entrega (CI/CD)` (15); `Operação e monitoramento` (8); `Teste/Verificação` (8); `Não declarada` (6); `Projeto/Arquitetura` (6) |
| `camada_atuacao` | Camada de atuação | Camada. | `Técnica` (97); `Normativa` (25); `Decisória` (13) |
| `mecanismo` | Mecanismo | Mecanismo. | texto livre (135 preenchidas) |
| `grau_automacao` | Grau de automação | Grau de automação. | `Semi-automatizado` (42); `Automatizado` (40); `Não se aplica` (37); `Manual` (16) |
| `jurisdicao_declarada` | Jurisdição declarada | Jurisdição(ões) declarada(s). | `GDPR` (50); `Geral` (39); `GDPR; Outros` (25); `LGPD` (11); `Outros` (3); `LGPD; GDPR` (3); `Geral; Outros` (1); `LGPD; GDPR; PIPL; Outros` (1); `GDPR; Geral; Outros` (1); `GDPR; PIPL` (1) |
| `escopo_jurisdicional` | Escopo jurisdicional | Única, Múltipla ou Geral. | `Única` (64); `Geral` (39); `Múltipla` (32) |
| `n_familias_cobertas` | Nº de famílias R1–R10 com cobertura | Nº de famílias R1–R10 com alguma cobertura. | `1` (51); `2` (40); `3` (16); `0` (13); `5` (5); `4` (3); `6` (3); `10` (2); `7` (1); `9` (1) |
| `mq_alimenta` | MQ que alimenta | Questões de mapeamento (MQ) alimentadas. | `MQ1 e MQ3` (82); `MQ2 e MQ3` (40); `MQ1` (11); `MQ2` (2) |
| `base_leitura` | Base da Leitura | Base da leitura (palavras-chave, resumo, texto completo…). | `Título, Resumo, Palavras-chave` (73); `Documentação pública` (42); `Resumo, Texto completo` (13); `Resumo` (7) |
| `obs_base_leitura` | Observação (Base da leitura) | Observação sobre a base da leitura. | `N/A` (130); `Texto completo não acessado` (5) |
| `palavras_chave` | Palavras-chave de classificação | Palavras-chave usadas na classificação. | texto livre (135 preenchidas) |
| `categoria_taxonomia` | Categoria da taxonomia | Categoria da taxonomia (A1–A6). | texto livre (135 preenchidas) |
| `lote_taxonomia` | Lote (ciclo da taxonomia) | Lote do ciclo de construção da taxonomia. | `Extração integral` (130); `Calibração` (5) |
| `contribuicao_principal` | Contribuição principal (1 frase) | Contribuição principal. | texto livre (135 preenchidas) |
| `lacuna_limitacao` | Lacuna ou limitação (síntese) | Lacuna ou limitação. | texto livre (135 preenchidas) |
| `uso_no_texto` | Uso no texto | Seções do TCC em que a fonte é usada. | texto livre (135 preenchidas) |
| `candidata_exemplo_discussao` | Candidata a exemplo na Discussão? | Sim ou Não. | `Não` (123); `Sim` (12) |
| `texto_completo_necessario` | Texto completo necessário? | Sim ou Não. | `Não` (112); `Sim` (23) |
| `motivo_leitura_completa` | Motivo da leitura completa | Motivo. | texto livre (135 preenchidas) |

## `12_listas.csv`

Aba de origem: **Listas** · 11 linhas · 17 colunas

| Coluna no CSV | Rótulo original na planilha | Descrição | Valores |
|---|---|---|---|
| `tipo_documento` | TipoDocumento | Valores permitidos na lista suspensa. | `Artigo de periódico` (1); `Artigo de conferência` (1); `Livro` (1); `Capítulo de livro` (1); `Tese/Dissertação` (1); `Relatório técnico` (1); `Pré-print` (1); `Outro` (1) |
| `situacao_triagem` | SituacaoTriagem | Valores permitidos na lista suspensa. | texto livre (2 preenchidas) |
| `decisao_triagem` | DecisaoTriagem | Valores permitidos na lista suspensa. | `Incluir` (1); `Excluir` (1); `Dúvida` (1) |
| `acesso` | Acesso | Valores permitidos na lista suspensa. | `Aberto` (1); `Fechado` (1); `Não verificado` (1) |
| `tipo_estudo` | TipoEstudo | Valores permitidos na lista suspensa. | `Experimental` (1); `Quase-experimental` (1); `Observacional` (1); `Survey` (1); `Estudo de Caso` (1); `Revisão Sistemática` (1); `Revisão Integrativa` (1); `Meta-análise` (1); `Teórico/Conceitual` (1); `Proposta de solução` (1); `Outro` (1) |
| `metodo` | Metodo | Valores permitidos na lista suspensa. | `Quantitativo` (1); `Qualitativo` (1); `Misto` (1) |
| `idioma` | Idioma | Valores permitidos na lista suspensa. | `pt` (1); `en` (1); `es` (1); `de` (1); `id` (1) |
| `status` | Status | Valores permitidos na lista suspensa. | `Pendente` (1); `Em Progresso` (1); `Concluído` (1) |
| `fase_ciclo` | FaseCiclo | Valores permitidos na lista suspensa. | `Requisitos` (1); `Projeto/Arquitetura` (1); `Implementação` (1); `Teste/Verificação` (1); `Integração e entrega (CI/CD)` (1); `Operação e monitoramento` (1); `Transversal` (1); `Não declarada` (1) |
| `camada` | Camada | Valores permitidos na lista suspensa. | `Decisória` (1); `Normativa` (1); `Técnica` (1) |
| `grau_automacao` | GrauAutomacao | Valores permitidos na lista suspensa. | `Manual` (1); `Semi-automatizado` (1); `Automatizado` (1); `Não se aplica` (1) |
| `jurisdicao` | Jurisdicao | Valores permitidos na lista suspensa. | `LGPD` (1); `GDPR` (1); `PIPL` (1); `Outros` (1); `Geral` (1) |
| `cobertura_r` | CoberturaR | Valores permitidos na lista suspensa. | `atende` (1); `atende parcialmente` (1); `não atende` (1); `não declarado` (1) |
| `mecanismo` | Mecanismo | Valores permitidos na lista suspensa. | texto livre (10 preenchidas) |
| `base_leitura` | BaseLeitura | Valores permitidos na lista suspensa. | `Palavras-chave` (1); `Texto completo` (1); `Documentação pública` (1); `Título` (1); `Resumo` (1); `Título, Resumo, Palavras-chave` (1); `Resumo, Texto completo` (1) |
| `uso_no_texto` | UsoNoTexto | Valores permitidos na lista suspensa. | `Caracterização` (1); `Comparação regulatória` (1); `Discussão` (1); `Fundamentação teórica` (1); `Sem uso direto` (1) |
| `sim_nao` | SimNao | Valores permitidos na lista suspensa. | texto livre (2 preenchidas) |
