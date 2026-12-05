## Ciclo `c0015-20261205T175708Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0015-20261205T175708Z` |
| data_version | `dv015-c5f381a3` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/47550688792 |
| commit | `0998cd1318` |

### Dados
- Lotes novos incorporados: lote_0015 (4940 registros novos únicos)
- Base consolidada: 99125 registros; partições: {'treino': 69416, 'teste': 14916, 'validacao': 14793}

### Votação de features (3 métodos)
- 31 features eleitas: `kw_cms, num_params, num_path_tokens, num_special, num_slash, tld_com, num_ampersand, has_ip, num_dots, num_hyphen, ratio_digits, ratio_letters, path_depth, num_equal, path_length, ratio_special, digits_in_host, has_exec_extension, num_digits, num_letters, kw_malware, query_length, url_length, entropy, has_query, ext_html, host_length, tld_ip, num_suspicious_words, ext_php, longest_token`
- vs. c0014-20261203T113004Z: entraram ['ext_html']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.954

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7336 | 0.0066 |
| modelo_b | xgboost | 0.7651 | 0.0062 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0315)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7705 | Vigente: 0.7700 | Δ: 0.0005 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=+0.0005 (desafiante 0.7705 x vigente 0.7700); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7714 | accuracy = 0.7668
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
