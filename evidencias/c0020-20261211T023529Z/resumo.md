## Ciclo `c0020-20261211T023529Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0020-20261211T023529Z` |
| data_version | `dv020-24a7177e` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/48699171200 |
| commit | `7b4e14a364` |

### Dados
- Lotes novos incorporados: lote_0020 (4930 registros novos únicos)
- Base consolidada: 123793 registros; partições: {'treino': 86744, 'teste': 18625, 'validacao': 18424}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, ratio_digits, num_letters, num_path_tokens, ratio_letters, path_length, num_params, query_length, num_slash, ratio_special, num_special, tld_com, path_depth, has_ip, url_length, digits_in_host, has_exec_extension, num_digits, num_equal, num_ampersand, entropy, kw_malware, num_dots, tld_ip, has_query, host_length, num_suspicious_words, ext_php, longest_token`
- vs. c0019-20261210T000350Z: entraram -; saíram ['num_hyphen']
- Estabilidade entre folds (Jaccard médio): 0.911

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7355 | 0.0049 |
| modelo_b | xgboost | 0.7658 | 0.0067 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0304)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7629 | Vigente: 0.7694 | Δ: -0.0065 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0065 (desafiante 0.7629 x vigente 0.7694); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7685 | accuracy = 0.7657
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.009 (`tld`)
