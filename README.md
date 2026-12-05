# Caso #3 — Antecipação de Hipoglicemia com Monitorização Contínua da Glicose

**Ciência de Dados para a Saúde** · Licenciatura em Biomedicina Computacional e Inteligência Artificial

## Grupo

**Grupo 4** (`Grupo_4_VC3`)

| Nome | Número de aluno |
|------|-----------------|
| Rafael Pereira | a22507906 |
| Brian Franck | a22502756 |
| Filipe Lopes | a22508487 |
| Bernardo Margarido | a22508039 |

## Objetivo

Pipeline reprodutível que transforma as medições de CGM em `data/dados_cgm.csv` numa série temporal regular de 5 minutos. A partir dela, constrói features que usam apenas o passado e o presente e define o alvo `hipoglicemia_30min` (glicose observada < 70 mg/dL 30 minutos mais tarde). Depois compara dois modelos de regressão logística no mesmo conjunto de teste, separado no tempo:

- **Basal:** `glicose_atual`
- **Temporal:** `glicose_atual`, `glicose_lag_5min`, `glicose_lag_10min`, `glicose_lag_15min`, `delta_5min`, `media_movel_15min`, `desvio_padrao_movel_15min`

> Projeto pedagógico. O modelo não é um dispositivo médico, nem um sistema de alarme, nem uma ferramenta de decisão terapêutica.

## Requisitos

- Python 3.11 ou superior
- Bibliotecas, com as versões indicadas em `requirements.txt`:
  - `pandas`
  - `numpy`
  - `scikit-learn`

## Como executar

Na pasta do projeto:

```bash
python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# Linux/macOS:           source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

O programa usa apenas `data/dados_cgm.csv` e volta a gerar todos os ficheiros em `outputs/`. Não usa caminhos absolutos nem precisa de Internet. Se terminar sem erros, o exit code é `0` (no PowerShell, confirmar com `$LASTEXITCODE`). Se faltar o ficheiro ou alguma coluna, se houver timestamps inválidos, se o treino ou o teste ficarem vazios ou se faltar uma classe numa partição, o programa para com uma mensagem clara.

## Estrutura

```
Grupo_4_VC3/
├── main.py                  # pipeline completo (funções por etapa)
├── README.md
├── requirements.txt
├── apresentacao.pdf
├── data/
│   └── dados_cgm.csv        # ficheiro original, sem alterações
└── outputs/
    ├── resumo_temporal.txt          # auditoria temporal, duplicados, gaps, grelha, interpolação, exclusões
    ├── resumo_horario.csv           # média/mín/máx/n válidos por doente e hora
    ├── dataset_modelacao.csv        # linhas elegíveis + features + hipoglicemia_30min
    ├── previsoes_teste.csv          # y verdadeiro, classe e probabilidade de ambos os modelos
    ├── matriz_confusao_basal.csv
    ├── matriz_confusao_temporal.csv
    └── resumo_modelos.txt           # métricas, tamanhos e prevalências treino/teste, comparação
```

## Principais decisões temporais

1. **Tempo.** `timestamp` é convertido com `pd.to_datetime()` antes de qualquer operação e os `NaT` são contados (0 neste ficheiro). A ordem das linhas no ficheiro não é cronológica, por isso tudo é ordenado por `doente_id` e `timestamp`.
2. **Duplicados.** Há 16 pares `doente_id` + `timestamp` repetidos: 8 duplicados completos e 8 com valores diferentes (diferença de 3 mg/dL em todos). Os duplicados completos ficam reduzidos a uma linha. Nos pares com valores diferentes fica a **primeira ocorrência no ficheiro**, e o valor descartado fica registado em `resumo_temporal.txt`. Não se faz a média. A diferença é inferior ao erro analítico típico de um sensor de CGM, por isso esta escolha não altera a trajetória, e cada instante fica com um único valor.
3. **Regularidade.** A mediana do intervalo é de 5 minutos e quase todos os intervalos têm exatamente 5 minutos. Há poucos gaps de 10 e 15 minutos e um gap longo de cerca de 8 horas (D002). A série é por isso considerada *aproximadamente* regular e é projetada numa grelha de 5 minutos, por doente, com `resample("5min").asfreq()`. Os instantes sem medição ficam com `NaN`.
4. **Observado vs. analítico.** `glicose_observada` fica igual ao valor medido. `glicose_analitica` só é usada nas features.
5. **Interpolação.** Interpolação linear no tempo, apenas dentro de gaps com **≤ 2 posições em falta (≤ 15 min)** e nunca nas extremidades da série (`limit_area="inside"`). Os gaps maiores ficam `NaN`. O resumo temporal indica quantos valores foram interpolados e a percentagem de missingness antes e depois.
6. **Features.** Lags com `groupby("doente_id").shift(k)`, para nunca atravessar a fronteira entre doentes. `delta_5min` é a glicose atual menos a de 5 minutos antes. As janelas móveis são de 15 minutos e terminam em t (nunca centradas).
7. **Alvo.** `hipoglicemia_30min` vem de `glicose_observada` deslocada 6 posições para o futuro dentro do mesmo doente, e **nunca** da glicose interpolada. Sem observação real em t + 30 min, o alvo fica em falta e a linha é excluída.
8. **População elegível.** Só entram as linhas com glicose observada em t ≥ 70 mg/dL, alvo observado e todas as features obrigatórias. As exclusões são contadas por motivo, sem um `dropna()` global. Como a glicose em t é sempre observada, qualquer gap interpolado antes de t termina no máximo em t, e as features não usam informação posterior a t.
9. **Treino/teste.** Divisão temporal por doente: os primeiros ~70% das linhas elegíveis vão para treino e os últimos ~30% para teste. O timestamp de fronteira de cada doente fica registado. Não há divisão aleatória. O teste corresponde a momentos posteriores dos mesmos doentes, não a doentes novos.
10. **Modelação.** `Pipeline(StandardScaler, LogisticRegression)` ajustado só no treino, com os mesmos treino, teste e `y` para os dois modelos. `doente_id` e `timestamp` não entram em X. A classificação usa o limiar por omissão de 0,5.
