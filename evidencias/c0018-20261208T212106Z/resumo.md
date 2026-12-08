## Ciclo `c0018-20261208T212106Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0018-20261208T212106Z` |
| data_version | `dv018-52689952` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/48163932838 |
| commit | `7dfbfb7ba6` |

### Dados
- Lotes novos incorporados: lote_0018 (4933 registros novos únicos)
- Base consolidada: 113935 registros; partições: {'treino': 79841, 'teste': 17122, 'validacao': 16972}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, ratio_letters, num_letters, ratio_digits, url_length, num_params, num_slash, has_ip, tld_com, path_depth, num_special, has_exec_extension, num_equal, path_length, digits_in_host, ratio_special, num_ampersand, num_digits, kw_malware, num_dots, entropy, query_length, tld_ip, has_query, num_suspicious_words, host_length, ext_php, longest_token`
- vs. c0017-20261207T225032Z: entraram ['host_length']; saíram ['num_hyphen']
- Estabilidade entre folds (Jaccard médio): 0.948

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7326 | 0.0063 |
| modelo_b | xgboost | 0.7623 | 0.0034 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0297)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7638 | Vigente: 0.7698 | Δ: -0.0060 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0060 (desafiante 0.7638 x vigente 0.7698); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7684 | accuracy = 0.7649
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
