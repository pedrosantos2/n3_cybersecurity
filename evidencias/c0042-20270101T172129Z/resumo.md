## Ciclo `c0042-20270101T172129Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0042-20270101T172129Z` |
| data_version | `dv042-e70a9f66` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/53172300028 |
| commit | `09ee3aa424` |

### Dados
- Lotes novos incorporados: lote_0042 (4932 registros novos únicos)
- Base consolidada: 232202 registros; partições: {'treino': 162598, 'teste': 34939, 'validacao': 34665}

### Votação de features (3 métodos)
- 29 features eleitas: `ratio_digits, kw_cms, ratio_letters, num_params, url_length, num_path_tokens, query_length, path_length, num_slash, num_special, num_ampersand, path_depth, tld_com, has_exec_extension, num_equal, num_letters, ratio_special, has_ip, digits_in_host, entropy, num_digits, kw_malware, num_dots, tld_ip, ext_php, host_length, has_query, longest_token, num_suspicious_words`
- vs. c0041-20261231T171010Z: entraram ['ext_php', 'host_length']; saíram ['num_hyphen', 'num_question', 'num_underscore', 'tld_de']
- Estabilidade entre folds (Jaccard médio): 0.909

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7365 | 0.0046 |
| modelo_b | xgboost | 0.7674 | 0.0027 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0309)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7678 | Vigente: 0.7772 | Δ: -0.0094 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0094 (desafiante 0.7678 x vigente 0.7772); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7779 | accuracy = 0.7644
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.003 (`tld`)
