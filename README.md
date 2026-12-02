# Governança e compliance regulatório no SDLC: dados do mapeamento sistemático (LGPD, GDPR e PIPL)

Este repositório reúne os **dados de apoio** do Trabalho de Conclusão de Curso *"Governança e compliance regulatório no ciclo de desenvolvimento de software: um mapeamento sistemático frente à LGPD, à GDPR e à PIPL"*, de Ana Beatriz Ximenes Alves (Ciência da Computação, CESAR School, 2026; orientação de Laura Alves Pacífico da Silva).

## Por que este repositório existe

Um mapeamento sistemático só é confiável se o leitor consegue ver **como** se chegou aos resultados. O texto do TCC apresenta o protocolo, os números e as análises; aqui estão os registros que os sustentam, para que qualquer pessoa possa:

- **auditar** cada decisão de triagem (o que entrou, o que saiu e por qual critério);
- **conferir** as classificações e a cobertura dos requisitos de cada fonte analisada;
- **reutilizar** a base (por exemplo, para atualizar o mapeamento ou testar outra classificação);
- **verificar** que os números citados no texto batem com os dados.

O TCC não traz apêndices com essas tabelas: ele cita este repositório. Os arquivos são o conteúdo da planilha de trabalho da pesquisa, uma CSV por aba, sem reescrever nenhum valor de conteúdo.

## O que foi estudado

O trabalho mapeia como abordagens de governança e compliance, incorporadas ao ciclo de desenvolvimento de software (SDLC), respondem às exigências da **LGPD** (Brasil), da **GDPR** (União Europeia) e da **PIPL** (China). Há duas frentes de evidência:

| Frente | O que reúne | Resultado da triagem |
|---|---|---|
| **1. Literatura acadêmica** | Registros das bases IEEE, CAPES e ACM | 509 registros → 475 únicos; **93 incluídos** e 382 excluídos |
| **2. Soluções de mercado** | Ferramentas, frameworks e projetos abertos, com documentação pública | 81 triadas; **42 incluídas** e 39 excluídas |

Cada fonte incluída recebeu uma ficha de extração (fase do ciclo, camada de atuação, mecanismo, grau de automação, jurisdições declaradas) e a cobertura das dez famílias de requisitos **R1–R10** por jurisdição. A matriz de síntese junta as duas frentes (135 fontes) e sustenta a taxonomia proposta no TCC.

## Estrutura

```
.
├── README.md                 este arquivo
├── LICENSE                   MIT
├── CITATION.cff              metadados de citação (botão "Cite this repository")
├── planilha_original/
│   └── levantamento_bibliografico.xlsx   a planilha de trabalho, íntegra, como usada no TCC
├── dados/                    uma CSV por aba da planilha (00 a 12)
└── docs/
    └── dicionario_de_dados.md   colunas, rótulos originais, valores e tratamentos
```

### Planilha original

A fonte de todos os dados é a planilha de trabalho usada na pesquisa, publicada **sem alterações** em [`planilha_original/levantamento_bibliografico.xlsx`](planilha_original/levantamento_bibliografico.xlsx) (exportação do Google Sheets, com as 13 abas, as fórmulas e a formatação). É essa a versão a que o TCC se refere; as CSVs de [`dados/`](dados/) são a mesma informação em formato aberto e legível por programas.

- A planilha foi criada no Google Sheets. Para que as fórmulas das abas `Cobertura R1-R10 (Consolidado)` e `Matriz_de_Síntese` funcionem como na origem, abra o arquivo no Google Sheets. Em outros programas, como o Excel, os valores calculados aparecem, mas as fórmulas podem não recalcular.
- Em caso de divergência, vale o conteúdo da planilha original; as CSVs só mudam a forma (ver "O que mudou em relação à planilha").

### Arquivos de dados

| Arquivo | Aba da planilha | O que contém | Linhas | Colunas |
|---|---|---|---|---|
| [`00_readme_planilha.csv`](dados/00_readme_planilha.csv) | README | Instruções da planilha original | 3 | 2 |
| [`01_uso_ia.csv`](dados/01_uso_ia.csv) | Uso_IA | Registro datado do uso de IA como apoio à pesquisa | 12 | 5 |
| [`02_levantamento_inicial.csv`](dados/02_levantamento_inicial.csv) | Levantamento_Inicial | Dimensões analíticas, descritores e strings do levantamento preliminar | 7 | 6 |
| [`03_strings_candidatas.csv`](dados/03_strings_candidatas.csv) | Strings_Candidatas | Variações de string testadas, com status e data | 4 | 13 |
| [`04_plano_busca_literatura.csv`](dados/04_plano_busca_literatura.csv) | Plano_de_Busca (Literatura) | Protocolo de busca da Frente 1 | 3 | 11 |
| [`05_triagem_literatura.csv`](dados/05_triagem_literatura.csv) | Triagem (Literatura) | Os 475 registros, com critérios, motivo e decisão | 475 | 19 |
| [`06_extracao_literatura.csv`](dados/06_extracao_literatura.csv) | Extração (Literatura) | Fichas dos 93 estudos incluídos | 93 | 23 |
| [`07_plano_busca_solucoes.csv`](dados/07_plano_busca_solucoes.csv) | Plano_de_Busca (Soluções) | Consultas da Frente 2 | 47 | 11 |
| [`08_triagem_solucoes.csv`](dados/08_triagem_solucoes.csv) | Triagem (Soluções) | As 81 soluções, com critérios, motivo e decisão | 81 | 25 |
| [`09_extracao_solucoes.csv`](dados/09_extracao_solucoes.csv) | Extração (Soluções) | Fichas das 42 soluções incluídas | 42 | 21 |
| [`10_cobertura_r1_r10.csv`](dados/10_cobertura_r1_r10.csv) | Cobertura R1-R10 | Contagem por família, jurisdição e frente | 120 | 10 |
| [`11_matriz_sintese.csv`](dados/11_matriz_sintese.csv) | Matriz_de_Síntese | Uma linha por fonte incluída (135), com as duas frentes juntas | 135 | 22 |
| [`12_listas.csv`](dados/12_listas.csv) | Listas | Listas de valores usadas na padronização | 11 | 17 |

Os identificadores ligam as abas: `id` (T001–T475 para a literatura; S001–S082 para as soluções, sem S077) aparece na triagem, na extração e na matriz de síntese.

## Como usar

As CSVs usam UTF-8 (com BOM, para o Excel mostrar os acentos), vírgula como separador e nomes de coluna curtos, sem acento. O rótulo original de cada coluna está no [dicionário de dados](docs/dicionario_de_dados.md).

```python
import pandas as pd

triagem = pd.read_csv("dados/05_triagem_literatura.csv")
triagem["decisao"].value_counts()          # Excluir 382, Incluir 93

matriz = pd.read_csv("dados/11_matriz_sintese.csv")
matriz.groupby("frente")["n_familias_cobertas"].describe()
```

Os números citados no TCC (509 → 475 registros; 93 incluídos e 382 excluídos; 81 soluções, 42 incluídas; 135 fontes na matriz de síntese) podem ser recontados diretamente nestas CSVs.

## O que mudou em relação à planilha

Em relação à planilha original (`planilha_original/`), só a forma: cabeçalhos renomeados, linhas e colunas vazias removidas, hífens especiais trocados por hífen comum, datas em ISO 8601 e abas com fórmula exportadas como valores. As classificações, os motivos e as notas não foram alterados. A lista completa dos tratamentos está no dicionário de dados.

## O que não está aqui

- Os PDFs dos artigos e as exportações brutas das bases (IEEE, CAPES, ACM): os registros aparecem apenas como metadados de identificação (título, autores, ano, veículo, DOI ou URL).
- O texto do TCC e as análises: estão na monografia.

## Limites a ter em mente

- A triagem das Frentes 1 e 2 combina revisão individual e exclusões por critério aplicadas em lote, algumas com apoio de IA. O volume de cada caso e o registro do uso de IA estão documentados na monografia e em [`01_uso_ia.csv`](dados/01_uso_ia.csv).
- Em `07_plano_busca_solucoes.csv`, `n_candidatas` e `n_elegiveis` registram a situação de cada consulta no momento da busca; os totais finais estão na triagem.
- A ausência de menção de uma família de requisitos a uma jurisdição não equivale a descumprimento.

## Como citar

Em ABNT, por exemplo:

> ALVES, Ana Beatriz Ximenes. **Dados do mapeamento sistemático sobre governança e compliance regulatório no ciclo de desenvolvimento de software frente à LGPD, à GDPR e à PIPL**. Versão 1.0. [*S. l.*]: GitHub, 2026. Conjunto de dados. Disponível em: https://github.com/anabxalves/lgpd-gdpr-pipl-sdlc-msl.

Depois do arquivamento no Zenodo, citar de preferência o DOI. O arquivo [`CITATION.cff`](CITATION.cff) alimenta o botão "Cite this repository" do GitHub.

## Licença

[Licença MIT](LICENSE), para os dados e a documentação. Os títulos, autores e DOIs dos registros bibliográficos pertencem aos respectivos autores e editoras e aparecem aqui apenas como metadados de identificação das fontes analisadas.

---

## English summary

Supporting data for a Brazilian undergraduate thesis (CESAR School, 2026) that systematically maps how governance and regulatory-compliance approaches embedded in the software development lifecycle address Brazil's LGPD, the EU's GDPR and China's PIPL. The repository publishes the working spreadsheet as one CSV per tab so that every screening decision, extraction record and requirement-coverage count (families R1–R10) can be audited and reused: academic literature (475 unique records screened, 93 included) and market solutions (81 screened, 42 included), plus a 135-row synthesis matrix and a log of AI-assisted work. Column names are short snake_case; original labels, value lists and cleaning steps are in `docs/dicionario_de_dados.md`. License: MIT.
