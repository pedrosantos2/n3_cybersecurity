## Ciclo `c0028-20261218T154521Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0028-20261218T154521Z` |
| data_version | `dv028-419b0102` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/50329818467 |
| commit | `87ce6aa685` |

### Dados
- Lotes novos incorporados: lote_0028 (4928 registros novos únicos)
- Base consolidada: 163236 registros; partições: {'treino': 114232, 'teste': 24656, 'validacao': 24348}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_equal, num_path_tokens, ratio_digits, num_letters, ratio_letters, num_special, url_length, tld_com, num_slash, path_depth, num_dots, num_params, path_length, num_digits, ratio_special, has_exec_extension, has_ip, kw_malware, query_length, digits_in_host, entropy, num_ampersand, num_hyphen, ext_php, has_query, num_suspicious_words, tld_ip, host_length, longest_token`
- vs. c0027-20261217T154754Z: entraram ['host_length']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.876

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7333 | 0.0074 |
| modelo_b | xgboost | 0.7660 | 0.0026 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0327)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7682 | Vigente: 0.7716 | Δ: -0.0034 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0034 (desafiante 0.7682 x vigente 0.7716); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0004 | f1_macro = 0.7721 | accuracy = 0.7584
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.009 (`tld`)
