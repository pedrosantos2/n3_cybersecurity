## Ciclo `c0027-20261217T154754Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0027-20261217T154754Z` |
| data_version | `dv027-c6190301` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/50092655396 |
| commit | `17fc7269ce` |

### Dados
- Lotes novos incorporados: lote_0027 (4936 registros novos únicos)
- Base consolidada: 158308 registros; partições: {'treino': 110733, 'teste': 23944, 'validacao': 23631}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, num_params, path_length, num_letters, tld_com, num_slash, has_ip, query_length, num_special, has_exec_extension, path_depth, ratio_digits, ratio_special, digits_in_host, num_equal, ratio_letters, url_length, entropy, num_ampersand, kw_malware, num_digits, num_dots, ext_php, num_hyphen, has_query, num_suspicious_words, tld_ip, longest_token`
- vs. c0026-20261216T192707Z: entraram -; saíram ['host_length', 'num_question']
- Estabilidade entre folds (Jaccard médio): 0.911

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7369 | 0.0080 |
| modelo_b | xgboost | 0.7686 | 0.0067 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0317)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7616 | Vigente: 0.7716 | Δ: -0.0100 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0100 (desafiante 0.7616 x vigente 0.7716); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0004 | f1_macro = 0.7733 | accuracy = 0.7593
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
