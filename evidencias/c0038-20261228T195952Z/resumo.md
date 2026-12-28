## Ciclo `c0038-20261228T195952Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0038-20261228T195952Z` |
| data_version | `dv038-b67f548b` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/52373960959 |
| commit | `8b9ca99faa` |

### Dados
- Lotes novos incorporados: lote_0038 (4927 registros novos únicos)
- Base consolidada: 212500 registros; partições: {'treino': 148747, 'teste': 32046, 'validacao': 31707}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_letters, path_length, num_params, num_slash, tld_com, query_length, has_ip, path_depth, has_exec_extension, num_special, has_query, ratio_digits, ratio_letters, num_equal, num_digits, url_length, ratio_special, digits_in_host, entropy, num_dots, kw_malware, num_question, num_ampersand, num_suspicious_words, host_length, tld_ip, longest_token, ext_php`
- vs. c0037-20261227T160753Z: entraram -; saíram ['num_hyphen']
- Estabilidade entre folds (Jaccard médio): 0.917

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7387 | 0.0065 |
| modelo_b | xgboost | 0.7695 | 0.0062 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0308)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7700 | Vigente: 0.7785 | Δ: -0.0084 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0084 (desafiante 0.7700 x vigente 0.7785); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7774 | accuracy = 0.7639
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.003 (`tld`)
