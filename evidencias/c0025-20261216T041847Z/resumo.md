## Ciclo `c0025-20261216T041847Z` — decisão: **PROMOVER**

| Campo | Valor |
|---|---|
| cycle_id | `c0025-20261216T041847Z` |
| data_version | `dv025-2b846da9` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/49717029878 |
| commit | `6858b6b6d4` |

### Dados
- Lotes novos incorporados: lote_0025 (4937 registros novos únicos)
- Base consolidada: 148449 registros; partições: {'treino': 103852, 'teste': 22407, 'validacao': 22190}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_params, num_letters, num_special, num_slash, ratio_special, num_ampersand, path_depth, tld_com, has_ip, ratio_letters, num_digits, num_equal, path_length, ratio_digits, digits_in_host, has_exec_extension, entropy, kw_malware, ext_php, query_length, url_length, has_query, num_dots, num_hyphen, host_length, tld_ip, num_suspicious_words, longest_token`
- vs. c0024-20261215T063525Z: entraram ['host_length', 'num_suspicious_words']; saíram ['num_question']
- Estabilidade entre folds (Jaccard médio): 0.876

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7342 | 0.0113 |
| modelo_b | xgboost | 0.7659 | 0.0066 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0318)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7712 | Vigente: 0.7677 | Δ: 0.0034 | limiar: 0.002
- Decisão: **promover** — todas as regras de promoção foram satisfeitas

### Previsões com o vigente (teste reservado)
- Vigente: v0004 | f1_macro = 0.7734 | accuracy = 0.7591
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`num_path_tokens`)
