## Ciclo `c0011-20261129T174630Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0011-20261129T174630Z` |
| data_version | `dv011-57010312` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/46291371676 |
| commit | `5402fdfe78` |

### Dados
- Lotes novos incorporados: lote_0011 (4945 registros novos únicos)
- Base consolidada: 79362 registros; partições: {'treino': 55639, 'teste': 11923, 'validacao': 11800}

### Votação de features (3 métodos)
- 31 features eleitas: `kw_cms, num_params, num_path_tokens, ratio_digits, num_slash, tld_com, num_ampersand, url_length, num_letters, has_exec_extension, has_ip, has_query, ratio_letters, path_depth, ratio_special, num_equal, num_digits, path_length, digits_in_host, num_special, entropy, kw_malware, query_length, num_question, num_dots, ext_html, tld_ip, num_hyphen, num_suspicious_words, ext_php, longest_token`
- vs. c0010-20261128T173108Z: entraram ['ext_html', 'num_question', 'num_suspicious_words']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.930

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7375 | 0.0053 |
| modelo_b | xgboost | 0.7641 | 0.0034 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0266)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7648 | Vigente: 0.7712 | Δ: -0.0064 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0064 (desafiante 0.7648 x vigente 0.7712); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7714 | accuracy = 0.7668
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`tld`)
