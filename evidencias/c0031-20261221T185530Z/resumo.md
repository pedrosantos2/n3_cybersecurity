## Ciclo `c0031-20261221T185530Z` — decisão: **PROMOVER**

| Campo | Valor |
|---|---|
| cycle_id | `c0031-20261221T185530Z` |
| data_version | `dv031-f80e98d3` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/50874300594 |
| commit | `87a1ba38dc` |

### Dados
- Lotes novos incorporados: lote_0031 (4926 registros novos únicos)
- Base consolidada: 178013 registros; partições: {'treino': 124580, 'teste': 26884, 'validacao': 26549}

### Votação de features (3 métodos)
- 32 features eleitas: `kw_cms, num_params, num_path_tokens, ratio_digits, num_letters, ratio_letters, url_length, num_slash, tld_com, num_special, num_ampersand, has_query, path_length, ratio_special, path_depth, has_exec_extension, has_ip, num_equal, num_digits, query_length, digits_in_host, num_hyphen, entropy, kw_malware, num_dots, num_question, tld_ip, host_length, ext_php, num_suspicious_words, ext_html, longest_token`
- vs. c0030-20261220T151444Z: entraram ['ext_html']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.917

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7362 | 0.0052 |
| modelo_b | xgboost | 0.7696 | 0.0069 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0334)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7777 | Vigente: 0.7725 | Δ: 0.0052 | limiar: 0.002
- Decisão: **promover** — todas as regras de promoção foram satisfeitas

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7787 | accuracy = 0.7644
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`tld`)
