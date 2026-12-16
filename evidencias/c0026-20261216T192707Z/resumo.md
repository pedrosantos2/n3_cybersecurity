## Ciclo `c0026-20261216T192707Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0026-20261216T192707Z` |
| data_version | `dv026-c4e0a874` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/49884232888 |
| commit | `ac2d3b04d3` |

### Dados
- Lotes novos incorporados: lote_0026 (4924 registros novos únicos)
- Base consolidada: 153372 registros; partições: {'treino': 107305, 'teste': 23157, 'validacao': 22910}

### Votação de features (3 métodos)
- 31 features eleitas: `ratio_digits, kw_cms, ratio_letters, num_path_tokens, num_letters, url_length, tld_com, num_slash, path_depth, num_special, has_exec_extension, has_query, has_ip, num_params, ratio_special, path_length, num_digits, num_equal, digits_in_host, num_ampersand, query_length, kw_malware, entropy, num_dots, tld_ip, num_question, num_suspicious_words, host_length, num_hyphen, ext_php, longest_token`
- vs. c0025-20261216T041847Z: entraram ['num_question']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.918

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7323 | 0.0076 |
| modelo_b | xgboost | 0.7679 | 0.0033 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0356)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7691 | Vigente: 0.7713 | Δ: -0.0022 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0022 (desafiante 0.7691 x vigente 0.7713); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0004 | f1_macro = 0.7739 | accuracy = 0.7597
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
