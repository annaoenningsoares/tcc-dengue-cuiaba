# Previsão de casos semanais de dengue em Cuiabá–MT: modelo SIR sazonal, floresta aleatória e referências ingênuas

Material de reprodução do Trabalho de Conclusão de Curso de Rodrigo Rizzo dos Santos Galvão
(Licenciatura em Matemática, UFMT, 2026), orientado pela Profa. Dra. Anna Lígia Oenning Soares.

## Conteúdo

| Pasta | O que tem |
|---|---|
| `codigo/` | Scripts em Python (numerados na ordem em que foram executados), a base processada e as tabelas de resultados (`.csv`) |
| `codigo/base_completa.csv` | **Base processada usada no trabalho**: 661 semanas (SE 1/2014 a SE 34/2026), casos, temperatura e umidade semanais do InfoDengue (versão de 2/9/2026) e precipitação semanal da estação A901 do INMET |
| `codigo/dados_novos/` | Versão de 23/10/2026 do InfoDengue, usada só na análise de sensibilidade (script 45) e na demonstração operacional (scripts 43 e 44) |
| `protocolos/` | Protocolos das análises posteriores à abertura do conjunto de teste, cada um registrado **antes** da execução |
| `resumos/` | Saída em texto de cada etapa (números citados no TCC) |
| `figuras/` | Figuras 1 a 3 do TCC |

## Fontes dos dados

- Casos de dengue: InfoDengue (Cuiabá, código IBGE 5103403), versão de 2/9/2026; coluna-alvo `casos_est`.
- Temperatura média e umidade relativa média: InfoDengue, já agregadas por semana epidemiológica.
- Precipitação: INMET, estação automática A901 (Cuiabá), arquivos históricos anuais com medições horárias, de 1/1/2013 a 31/8/2026. Chuva diária = soma das horas (dias com menos de 20 horas medidas descartados); chuva semanal = soma dos dias da semana epidemiológica (semanas com menos de 4 dias medidos descartadas).

As quatro últimas semanas (SE 31 a 34/2026) são descartadas nas análises, por atraso de notificação.

## Scripts e seções do TCC

| Script | Etapa | Seção do TCC |
|---|---|---|
| `colab_fase1_celula_unica.py`, `01_base_dados.py` | montagem da base semanal (InfoDengue) | 2.1 |
| `02_corrigir_clima.py` | marca as semanas sem medição de temperatura e umidade (InfoDengue) | 2.2 |
| `colab_fase3b_inmet.py`, `03b_chuva.py` | precipitação do INMET: horária → diária → semanal | 2.1, 2.2 |
| `03_exploratoria.py` | análise exploratória, picos, correlações cruzadas, Figura 1 original | 3.1 |
| `04_sir_sazonal.py`, `08` a `10`, `13` a `16` | ajuste do SIR sazonal e análises de apoio | 2.3, 3.2 |
| `05_floresta.py` | referências ingênuas e floresta aleatória na validação | 2.4, 2.5 |
| `07_avaliacao_final.py` | **avaliação final no conjunto de teste (16/9/2026)** | 3.3 |
| `17` a `25`, `27`, `28` | análises de estabilidade nas sete dobras e variantes | 2.5, 2.6, 3.4 |
| `29_avaliacao_pos_teste.py` | avaliação complementar: climatologia, original com clima, V1 | 3.3 |
| `30`, `31`, `32` | escala do alvo, XGBoost, calibração aninhada | 2.6, 3.4 |
| `33_combinacao.py`, `34_risco_limiar.py`, `35_pos_teste_comb_risco.py` | combinação V1 + persistência e risco de limiar (dobras e teste) | 3.4 |
| `36_sir_dobras.py` | SIR nas sete dobras | 3.4 |
| `37_importancia_grupos.py` | importância por grupo de atributos | 3.3.2 |
| `38_v1_clima.py`, `40_pos_teste_v1_clima.py` | V1 com clima (desenho 2×2) nas dobras e no teste | 3.3, 3.4 |
| `41`, `42` | retirada do seno e cosseno; atributos de crescimento | 2.6, 3.4 |
| `43`, `44` | demonstração de uso operacional (não é avaliação) | — |
| `45_sensibilidade_revisao.py` | sensibilidade à revisão dos dados (versão 23/10/2026) | 4 |
| `49_figuras_tcc.py` | Figuras 1 e 3 do TCC | 3.1, 3.3.2 |
| `51_variancia_climatologia.py` | variância da série explicada pela climatologia semanal | 3.1, 5 |
| `12`, `39` | exportação da base para planilha e números de documentos de apoio | — |

A numeração tem lacunas (06, 11, 26): esses scripts eram análises preliminares que não fazem parte do
TCC e não foram incluídos. A avaliação final de 16/9/2026 (`07_avaliacao_final.py` e
`resumos/resumo-fase7.txt`) avaliou também dois modelos híbridos que depois foram retirados do escopo
do TCC; o script e o resumo foram mantidos sem alteração, por serem o registro da única abertura
confirmatória do conjunto de teste.

## Como executar

- Python 3 com pandas, NumPy, SciPy, scikit-learn, matplotlib e, para o script 31, xgboost.
  Versões no ambiente de execução em 1/12/2026: Python 3.13, pandas 3.0.5, NumPy 2.5.3, SciPy 1.18.1,
  scikit-learn 1.9.1. Parte das análises foi executada antes com versões anteriores; diferenças de até
  0,02 caso/semana no RMSE entre versões do scikit-learn foram registradas em `resumos/resumo-escalas.txt`.
- **Caminhos:** os scripts foram executados com todos os arquivos numa única pasta,
  `/mnt/user-data/outputs/`, e esse caminho está escrito no código. Para executar em outro computador,
  substitua esse caminho pelo da pasta `codigo/` (ou crie um atalho com esse nome).
- Sementes aleatórias fixas: 42, 43, 44, 45 e 46 em todas as florestas.
- Cada script grava um `resumo-*.txt` com os números da etapa e confere, quando aplicável, se reproduz os
  números de etapas anteriores.

## Uso de inteligência artificial

O código e os protocolos foram desenvolvidos com o assistente de IA Claude (Anthropic), sob supervisão
da orientadora, conforme a declaração do TCC.
