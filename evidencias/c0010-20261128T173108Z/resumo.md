## Ciclo `c0010-20261128T173108Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0010-20261128T173108Z` |
| data_version | `dv010-04b1b171` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/46170772671 |
| commit | `abfee88ba5` |

### Dados
- Lotes novos incorporados: lote_0010 (4933 registros novos únicos)
- Base consolidada: 74417 registros; partições: {'treino': 52113, 'teste': 11231, 'validacao': 11073}

### Votação de features (3 métodos)
- 28 features eleitas: `kw_cms, num_path_tokens, num_params, ratio_digits, ratio_letters, url_length, num_letters, num_slash, path_depth, tld_com, num_special, has_exec_extension, num_ampersand, has_ip, digits_in_host, num_equal, ratio_special, num_digits, path_length, kw_malware, num_hyphen, entropy, query_length, num_dots, ext_php, has_query, longest_token, tld_ip`
- vs. c0009-20261127T185643Z: entraram -; saíram ['num_suspicious_words']
- Estabilidade entre folds (Jaccard médio): 0.935

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7352 | 0.0098 |
| modelo_b | xgboost | 0.7600 | 0.0110 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0248)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7562 | Vigente: 0.7717 | Δ: -0.0155 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0155 (desafiante 0.7562 x vigente 0.7717); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7723 | accuracy = 0.7673
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
