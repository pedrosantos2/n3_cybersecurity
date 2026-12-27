## Ciclo `c0037-20261227T160753Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0037-20261227T160753Z` |
| data_version | `dv037-f30f3a82` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/52134968602 |
| commit | `73fe846917` |

### Dados
- Lotes novos incorporados: lote_0037 (4923 registros novos únicos)
- Base consolidada: 207573 registros; partições: {'treino': 145281, 'teste': 31333, 'validacao': 30959}

### Votação de features (3 métodos)
- 31 features eleitas: `kw_cms, num_params, num_letters, num_path_tokens, path_length, tld_com, query_length, num_slash, num_ampersand, has_ip, has_query, ratio_digits, ratio_letters, has_exec_extension, num_equal, digits_in_host, path_depth, ratio_special, url_length, num_digits, num_special, entropy, kw_malware, num_dots, num_question, tld_ip, num_hyphen, ext_php, num_suspicious_words, host_length, longest_token`
- vs. c0036-20261226T154119Z: entraram ['ext_php', 'num_hyphen', 'num_question']; saíram ['ext_html']
- Estabilidade entre folds (Jaccard médio): 0.917

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7356 | 0.0064 |
| modelo_b | xgboost | 0.7693 | 0.0040 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0337)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7741 | Vigente: 0.7783 | Δ: -0.0042 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0042 (desafiante 0.7741 x vigente 0.7783); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7777 | accuracy = 0.7643
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`ratio_special`)
