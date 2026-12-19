## Ciclo `c0029-20261219T145913Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0029-20261219T145913Z` |
| data_version | `dv029-812eaafe` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/50501842872 |
| commit | `48de981e03` |

### Dados
- Lotes novos incorporados: lote_0029 (4926 registros novos únicos)
- Base consolidada: 168162 registros; partições: {'treino': 117688, 'teste': 25390, 'validacao': 25084}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_params, num_path_tokens, num_letters, path_length, num_slash, tld_com, query_length, num_ampersand, path_depth, has_ip, num_special, has_exec_extension, ratio_digits, ratio_letters, ratio_special, url_length, num_equal, digits_in_host, entropy, num_digits, kw_malware, num_dots, has_query, tld_ip, num_suspicious_words, num_hyphen, ext_php, longest_token`
- vs. c0028-20261218T154521Z: entraram -; saíram ['host_length']
- Estabilidade entre folds (Jaccard médio): 0.954

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7363 | 0.0038 |
| modelo_b | xgboost | 0.7691 | 0.0050 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0328)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7644 | Vigente: 0.7716 | Δ: -0.0072 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0072 (desafiante 0.7644 x vigente 0.7716); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0004 | f1_macro = 0.7729 | accuracy = 0.7590
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`tld`)
