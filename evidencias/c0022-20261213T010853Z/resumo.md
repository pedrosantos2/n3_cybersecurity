## Ciclo `c0022-20261213T010853Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0022-20261213T010853Z` |
| data_version | `dv022-837758bc` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/49049386483 |
| commit | `190dd0f080` |

### Dados
- Lotes novos incorporados: lote_0022 (4918 registros novos únicos)
- Base consolidada: 133649 registros; partições: {'treino': 93593, 'teste': 20174, 'validacao': 19882}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_params, num_path_tokens, url_length, num_slash, path_length, query_length, num_digits, path_depth, num_ampersand, tld_com, has_ip, host_length, num_letters, ratio_special, ratio_digits, num_equal, ratio_letters, has_exec_extension, digits_in_host, entropy, num_special, kw_malware, has_query, num_dots, num_hyphen, tld_ip, num_suspicious_words, ext_php, longest_token`
- vs. c0021-20261212T022715Z: entraram ['has_exec_extension']; saíram ['num_question']
- Estabilidade entre folds (Jaccard médio): 0.930

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7386 | 0.0077 |
| modelo_b | xgboost | 0.7694 | 0.0062 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0308)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7691 | Vigente: 0.7699 | Δ: -0.0008 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0008 (desafiante 0.7691 x vigente 0.7699); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7676 | accuracy = 0.7646
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
