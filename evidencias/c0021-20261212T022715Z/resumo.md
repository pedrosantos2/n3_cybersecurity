## Ciclo `c0021-20261212T022715Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0021-20261212T022715Z` |
| data_version | `dv021-1f6036aa` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/48919120069 |
| commit | `04c2c744c7` |

### Dados
- Lotes novos incorporados: lote_0021 (4938 registros novos únicos)
- Base consolidada: 128731 registros; partições: {'treino': 90166, 'teste': 19387, 'validacao': 19178}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, ratio_digits, path_length, url_length, ratio_letters, num_path_tokens, query_length, num_slash, num_params, tld_com, path_depth, num_special, has_query, host_length, num_letters, ratio_special, num_equal, has_ip, num_digits, num_ampersand, digits_in_host, kw_malware, num_dots, entropy, num_question, tld_ip, ext_php, num_hyphen, num_suspicious_words, longest_token`
- vs. c0020-20261211T023529Z: entraram ['num_hyphen', 'num_question']; saíram ['has_exec_extension']
- Estabilidade entre folds (Jaccard médio): 0.907

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7362 | 0.0042 |
| modelo_b | xgboost | 0.7688 | 0.0041 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0326)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7660 | Vigente: 0.7691 | Δ: -0.0031 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0031 (desafiante 0.7660 x vigente 0.7691); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7681 | accuracy = 0.7659
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`num_path_tokens`)
