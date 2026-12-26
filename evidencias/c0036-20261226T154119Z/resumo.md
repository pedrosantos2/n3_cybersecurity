## Ciclo `c0036-20261226T154119Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0036-20261226T154119Z` |
| data_version | `dv036-f61f8676` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/51969622053 |
| commit | `b35121ae17` |

### Dados
- Lotes novos incorporados: lote_0036 (4918 registros novos únicos)
- Base consolidada: 202650 registros; partições: {'treino': 141801, 'teste': 30606, 'validacao': 30243}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, num_letters, num_params, tld_com, num_slash, url_length, num_special, ratio_special, has_ip, has_exec_extension, path_depth, ratio_digits, ratio_letters, path_length, query_length, ext_html, digits_in_host, entropy, num_digits, num_equal, kw_malware, num_ampersand, num_dots, tld_ip, has_query, host_length, num_suspicious_words, longest_token`
- vs. c0035-20261225T163210Z: entraram ['ext_html']; saíram ['ext_php']
- Estabilidade entre folds (Jaccard médio): 0.936

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7391 | 0.0023 |
| modelo_b | xgboost | 0.7712 | 0.0033 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0321)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7708 | Vigente: 0.7785 | Δ: -0.0077 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0077 (desafiante 0.7708 x vigente 0.7785); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7773 | accuracy = 0.7638
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
