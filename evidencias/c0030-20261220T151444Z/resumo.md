## Ciclo `c0030-20261220T151444Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0030-20261220T151444Z` |
| data_version | `dv030-f0bccf4f` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/50642314815 |
| commit | `2f3e1b4ae0` |

### Dados
- Lotes novos incorporados: lote_0030 (4925 registros novos únicos)
- Base consolidada: 173087 registros; partições: {'treino': 121170, 'teste': 26110, 'validacao': 25807}

### Votação de features (3 métodos)
- 31 features eleitas: `kw_cms, num_letters, ratio_letters, ratio_digits, num_path_tokens, url_length, num_slash, path_depth, tld_com, num_special, has_query, num_params, num_equal, ratio_special, has_ip, path_length, has_exec_extension, num_digits, entropy, kw_malware, num_hyphen, digits_in_host, num_ampersand, num_question, num_dots, query_length, tld_ip, num_suspicious_words, host_length, longest_token, ext_php`
- vs. c0029-20261219T145913Z: entraram ['host_length', 'num_question']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.917

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7316 | 0.0076 |
| modelo_b | xgboost | 0.7661 | 0.0058 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0345)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7732 | Vigente: 0.7723 | Δ: 0.0009 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=+0.0009 (desafiante 0.7732 x vigente 0.7723); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0004 | f1_macro = 0.7730 | accuracy = 0.7592
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
