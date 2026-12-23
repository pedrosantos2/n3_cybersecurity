## Ciclo `c0033-20261223T163530Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0033-20261223T163530Z` |
| data_version | `dv033-3ceabda5` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/51383214693 |
| commit | `18dcecead4` |

### Dados
- Lotes novos incorporados: lote_0033 (4924 registros novos únicos)
- Base consolidada: 187870 registros; partições: {'treino': 131460, 'teste': 28371, 'validacao': 28039}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_letters, num_path_tokens, num_params, path_length, num_slash, url_length, tld_com, query_length, num_ampersand, path_depth, has_exec_extension, has_ip, ratio_digits, ratio_letters, num_digits, digits_in_host, ratio_special, num_equal, num_special, entropy, has_query, kw_malware, num_dots, num_hyphen, tld_ip, num_suspicious_words, host_length, ext_php, longest_token`
- vs. c0032-20261222T164328Z: entraram ['host_length']; saíram ['ext_html']
- Estabilidade entre folds (Jaccard médio): 0.916

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7335 | 0.0053 |
| modelo_b | xgboost | 0.7636 | 0.0034 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0301)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7727 | Vigente: 0.7778 | Δ: -0.0051 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0051 (desafiante 0.7727 x vigente 0.7778); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7776 | accuracy = 0.7635
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
