## Ciclo `c0023-20261214T005223Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0023-20261214T005223Z` |
| data_version | `dv023-5e2b0f82` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/49187749977 |
| commit | `21e79d56ee` |

### Dados
- Lotes novos incorporados: lote_0023 (4926 registros novos únicos)
- Base consolidada: 138575 registros; partições: {'treino': 96970, 'teste': 20931, 'validacao': 20674}

### Votação de features (3 métodos)
- 30 features eleitas: `num_letters, num_params, kw_cms, url_length, num_path_tokens, num_special, num_slash, num_ampersand, tld_com, path_depth, query_length, num_dots, num_hyphen, path_length, ratio_digits, ratio_letters, ratio_special, digits_in_host, num_digits, num_equal, has_ip, has_exec_extension, entropy, has_query, kw_malware, num_question, ext_php, num_suspicious_words, tld_ip, longest_token`
- vs. c0022-20261213T010853Z: entraram ['num_question']; saíram ['host_length']
- Estabilidade entre folds (Jaccard médio): 0.917

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7343 | 0.0055 |
| modelo_b | xgboost | 0.7692 | 0.0028 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0348)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7613 | Vigente: 0.7694 | Δ: -0.0081 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0081 (desafiante 0.7613 x vigente 0.7694); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7682 | accuracy = 0.7649
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.003 (`tld`)
