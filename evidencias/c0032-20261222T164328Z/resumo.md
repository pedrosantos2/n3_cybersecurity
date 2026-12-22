## Ciclo `c0032-20261222T164328Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0032-20261222T164328Z` |
| data_version | `dv032-a963039c` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/51112821271 |
| commit | `3d48a657ce` |

### Dados
- Lotes novos incorporados: lote_0032 (4933 registros novos únicos)
- Base consolidada: 182946 registros; partições: {'treino': 128043, 'teste': 27607, 'validacao': 27296}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_params, ratio_digits, num_path_tokens, ratio_letters, num_letters, url_length, num_slash, num_special, tld_com, num_ampersand, has_exec_extension, has_ip, num_hyphen, path_depth, num_digits, digits_in_host, ratio_special, num_equal, path_length, entropy, query_length, kw_malware, num_dots, tld_ip, ext_html, num_suspicious_words, has_query, ext_php, longest_token`
- vs. c0031-20261221T185530Z: entraram -; saíram ['host_length', 'num_question']
- Estabilidade entre folds (Jaccard médio): 0.936

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7375 | 0.0033 |
| modelo_b | xgboost | 0.7714 | 0.0041 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0339)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7691 | Vigente: 0.7781 | Δ: -0.0090 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0090 (desafiante 0.7691 x vigente 0.7781); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7779 | accuracy = 0.7639
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
