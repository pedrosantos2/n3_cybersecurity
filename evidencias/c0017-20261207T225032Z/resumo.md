## Ciclo `c0017-20261207T225032Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0017-20261207T225032Z` |
| data_version | `dv017-5105c6ea` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/47938047449 |
| commit | `07ad33e232` |

### Dados
- Lotes novos incorporados: lote_0017 (4939 registros novos únicos)
- Base consolidada: 109002 registros; partições: {'treino': 76327, 'teste': 16430, 'validacao': 16245}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, url_length, num_params, num_letters, num_slash, num_digits, tld_com, path_depth, num_special, has_exec_extension, has_ip, has_query, ratio_digits, path_length, ratio_letters, ratio_special, num_equal, digits_in_host, num_ampersand, query_length, kw_malware, entropy, num_dots, num_hyphen, num_suspicious_words, tld_ip, ext_php, longest_token`
- vs. c0016-20261206T175159Z: entraram -; saíram ['num_question']
- Estabilidade entre folds (Jaccard médio): 0.967

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7361 | 0.0070 |
| modelo_b | xgboost | 0.7647 | 0.0067 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0286)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7619 | Vigente: 0.7702 | Δ: -0.0082 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0082 (desafiante 0.7619 x vigente 0.7702); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7686 | accuracy = 0.7647
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.007 (`tld`)
