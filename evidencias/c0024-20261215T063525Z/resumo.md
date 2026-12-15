## Ciclo `c0024-20261215T063525Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0024-20261215T063525Z` |
| data_version | `dv024-2eb78b2c` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/49480386374 |
| commit | `4afef498ff` |

### Dados
- Lotes novos incorporados: lote_0024 (4937 registros novos únicos)
- Base consolidada: 143512 registros; partições: {'treino': 100404, 'teste': 21678, 'validacao': 21430}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, num_equal, num_letters, num_slash, tld_com, url_length, has_ip, num_special, has_exec_extension, path_depth, ratio_digits, ratio_letters, num_params, digits_in_host, ratio_special, path_length, num_digits, entropy, kw_malware, num_ampersand, has_query, num_question, query_length, ext_php, num_dots, tld_ip, longest_token, num_hyphen`
- vs. c0023-20261214T005223Z: entraram -; saíram ['num_suspicious_words']
- Estabilidade entre folds (Jaccard médio): 0.917

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7302 | 0.0086 |
| modelo_b | xgboost | 0.7661 | 0.0056 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0359)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7581 | Vigente: 0.7686 | Δ: -0.0105 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0105 (desafiante 0.7581 x vigente 0.7686); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7679 | accuracy = 0.7656
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
