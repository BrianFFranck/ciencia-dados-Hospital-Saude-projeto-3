# Caso #3: Antecipação de Hipoglicemia com Monitorização Contínua da Glicose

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

Pipeline reprodutível que transforma as medições de CGM de `data/dados_cgm.csv` numa série temporal regular de 5 minutos. A partir dela, constrói features que usam apenas o passado e o presente e define o alvo `hipoglicemia_30min` (glicose observada < 70 mg/dL 30 minutos mais tarde). Depois compara dois modelos de regressão logística no mesmo conjunto de teste, separado no tempo:

- **Basal:** `glicose_atual`
- **Temporal:** `glicose_atual`, `glicose_lag_5min`, `glicose_lag_10min`, `glicose_lag_15min`, `delta_5min`, `media_movel_15min`, `desvio_padrao_movel_15min`

> Projeto pedagógico. O modelo não é um dispositivo médico, nem um sistema de alarme, nem uma ferramenta de decisão terapêutica.

## Requisitos

- Python 3.12 ou superior (testado com Python 3.12.16 e 3.14.10)
- Bibliotecas, com as versões mínimas em `requirements.txt`:
  - `pandas` (testado com 2.2 e 3.1)
  - `numpy`
  - `scikit-learn` (testado com 1.5 e 1.9)

## Como executar

Na pasta do projeto:

```bash
python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# Linux/macOS:           source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

O programa usa apenas `data/dados_cgm.csv` e volta a gerar todos os ficheiros de `outputs/`. Não usa caminhos absolutos nem precisa de Internet. Se terminar sem erros, o exit code é `0` (no PowerShell, confirmar com `$LASTEXITCODE`).

O programa para com uma mensagem `ERRO: ...` e exit code `1` quando:

- falta o ficheiro de entrada, falta alguma coluna obrigatória ou o ficheiro está vazio;
- há timestamps que não se convertem (`NaT`) ou valores de glicose em falta;
- um doente não tem observações elegíveis suficientes para a divisão treino/teste;
- o treino ou o teste têm só uma classe;
- falha alguma das validações finais;
- falta algum output obrigatório no fim.

## Estrutura

```
Grupo_4_VC3/
├── main.py                  # pipeline completo, uma função por etapa
├── README.md
├── requirements.txt
├── apresentacao.pdf
├── data/
│   └── dados_cgm.csv        # ficheiro original, sem alterações
└── outputs/
    ├── resumo_temporal.txt          # auditoria, duplicados, regularidade, grelha, interpolação,
    │                                # exclusões e validação final
    ├── resumo_horario.csv           # média/mín/máx/n válidos por doente e hora
    ├── dataset_modelacao.csv        # linhas elegíveis, features e hipoglicemia_30min
    ├── previsoes_teste.csv          # y verdadeiro, classe e probabilidade de ambos os modelos
    ├── matriz_confusao_basal.csv
    ├── matriz_confusao_temporal.csv
    ├── resumo_modelos.txt           # features, treino/teste, métricas, comparação e
    │                                # exploração adicional do limiar
    └── analise_adicional.txt        # (extra) Tarefa 20: rolling(3) vs rolling('15min')
```

Ordem das funções em `main.py`:

1. `carregar_dados`
2. `validar_timestamps`
3. `ordenar_observacoes`
4. `auditar_dados`
5. `resolver_timestamps_duplicados`
6. `analisar_regularidade`
7. `regularizar_series`
8. `tratar_gaps`
9. `resumir_por_hora`
10. `criar_features_temporais`
11. `criar_target`
12. `construir_dataset_modelacao`
13. `construir_X_y`
14. `separar_treino_teste_temporal`
15. `validar_pipeline`
16. `ajustar_modelos`
17. `avaliar_modelos`
18. `exportar_resultados`
19. `escrever_resumo_modelos`
20. `analise_temporal_adicional`
21. `verificar_outputs`

As regras operacionais (limiar, horizonte, tamanho máximo de lacuna interpolável, janelas, `span` da EWM e fração de treino) estão definidas como constantes no início do ficheiro.

## Principais decisões temporais

1. **Tempo.** `timestamp` é convertido com `pd.to_datetime()` antes de qualquer operação. Se houver `NaT`, o programa para em vez de descartar linhas sem aviso (0 neste ficheiro). O ficheiro não vem ordenado, por isso tudo é ordenado por `doente_id` e `timestamp` com ordenação estável.
2. **Duplicados.** Há 16 pares `doente_id` + `timestamp` repetidos: 8 duplicados completos e 8 com valores diferentes (diferença máxima de 3 mg/dL).
   - Duplicados completos: ficam reduzidos a uma linha.
   - Pares com valores diferentes: fica o **menor valor**. É um critério conservador para um estudo de hipoglicemia, porque nunca esconde uma leitura baixa.
   - Não se faz a média, porque criaria um valor que o sensor nunca registou.
   - O programa confirma que nenhuma destas escolhas muda o lado do limiar de 70 mg/dL (0 casos).
3. **Regularidade.** A mediana do intervalo é 5 min e 99,0% dos intervalos têm exatamente 5 min. Estes intervalos foram contados antes de resolver duplicados, para os 16 intervalos de 0 min ficarem visíveis. Há ainda 3 lacunas de 10 min, 2 de 15 min e 1 de 475 min (D002). A série é considerada *aproximadamente regular*.
4. **Grelha.** Cada doente é projetado numa grelha de 5 min com `asfreq("5min")`, o que introduz 101 timestamps com `NaN`. Regularizar não é imputar: `glicose_observada` fica igual ao valor medido.
5. **Interpolação.** Feita só em `glicose_analitica`, a coluna usada nas features. É linear no tempo e aplica-se apenas a lacunas interiores com **no máximo 3 posições seguidas em falta** (`MAX_POSICOES_INTERPOLAVEIS = 3`).
   - Neste ficheiro, as lacunas interpoladas têm 1 ou 2 posições (10 a 15 min entre medições): 7 valores interpolados.
   - A lacuna de 94 posições do D002 fica toda `NaN`.
   - A missingness passa de 4,38% para 4,08%.
6. **Features.** Calculadas sempre dentro de cada doente, só com passado e presente.
   - **Lags:** `shift(1/2/3)` na grelha regular (5, 10 e 15 min).
   - **`delta_5min`:** glicose atual − glicose de há 5 min.
   - **Média e desvio-padrão móveis:** `rolling("15min", min_periods=3)`, janela `(t-15min, t]`, nunca centrada.
   - **`ewm_span6`** (`span=6`, `adjust=False`): exportada, mas fora dos dois modelos.
   - Os `NaN` do início de cada doente não são preenchidos.
7. **Alvo.** `hipoglicemia_30min` vem de `glicose_observada` deslocada 6 posições para o futuro (`shift(-6)`) dentro do doente, **nunca** da glicose interpolada. Sem medição real em t + 30 min, o alvo fica `NaN`.
8. **População elegível.** Linhas com glicose observada em t ≥ 70 mg/dL, alvo observado e todas as features obrigatórias, num total de **1826 linhas** (204 positivos, prevalência 11,17%). As exclusões são contadas por motivo, sem `dropna()` global:
   - 101 sem medição real em t;
   - 299 já com glicose < 70 mg/dL em t;
   - 54 sem medição real em t + 30 min;
   - 24 sem passado suficiente.

   Como a glicose em t tem de ser observada, qualquer valor interpolado nas janelas vem de medições ≤ t.
9. **Treino/teste.** Divisão temporal por doente: primeiros 70% para treino (1275 linhas, prevalência 11,14%) e últimos 30% para teste (551 linhas, 11,25%). Os timestamps de fronteira de cada doente ficam em `resumo_modelos.txt`. O teste são momentos posteriores dos mesmos doentes, não doentes novos.
10. **Modelação.** `Pipeline(StandardScaler, LogisticRegression(max_iter=1000))`, ajustado só no treino, com limiar de 0,5.
    - As mesmas linhas e o mesmo `y` nos dois modelos.
    - `doente_id`, `timestamp` e o alvo não entram em X.
11. **Validação.** Antes de exportar, o programa verifica:
    - timestamps ordenados e únicos, com passo de 5 min;
    - lags iniciais em falta;
    - alvo coerente com uma consulta independente a t + 30 min;
    - features recalculadas, para cada linha elegível, só com valores ≤ t;
    - X/y com as mesmas linhas;
    - teste posterior ao treino em cada doente.

## Resultados (conjunto de teste)

| Modelo | Accuracy | Sensibilidade | Especificidade | FN | AUC-ROC* |
|--------|---------:|--------------:|---------------:|---:|---------:|
| Basal | 0,887 | 0,000 | 1,000 | 62 | 0,852 |
| Temporal | 0,891 | 0,065 | 0,996 | 58 | 0,889 |

\* Complementar: usa `predict_proba()` e não depende do limiar de 0,5.

Com o limiar de 0,5, o modelo basal nunca prevê a classe positiva (a probabilidade máxima no teste é 0,40): tem accuracy de 88,7% e falha todos os 62 eventos. O modelo temporal deteta 4 dos 62 eventos e ordena melhor as probabilidades (AUC mais alta).

`resumo_modelos.txt` inclui ainda uma **exploração adicional**, separada do resultado principal. O limiar é fixado na prevalência do treino (0,111), sem olhar para o teste. Com ele, a sensibilidade passa a 0,613 no basal e 0,726 no temporal, com FN 24 vs 17.

O teste tem apenas 8 doentes e observações muito correlacionadas, por isso estes valores não demonstram utilidade clínica.
