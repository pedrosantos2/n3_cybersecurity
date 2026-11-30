## Ciclo `c0012-20261130T223005Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0012-20261130T223005Z` |
| data_version | `dv012-5f7dcfe2` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/46527522860 |
| commit | `82ef0b4446` |

### Dados
- Lotes novos incorporados: lote_0012 (4940 registros novos únicos)
- Base consolidada: 84302 registros; partições: {'treino': 59100, 'teste': 12639, 'validacao': 12563}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, ratio_digits, ratio_letters, num_params, num_letters, num_special, url_length, tld_com, num_slash, path_depth, ratio_special, path_length, digits_in_host, entropy, has_ip, has_exec_extension, num_equal, num_hyphen, kw_malware, num_digits, num_ampersand, num_dots, query_length, has_query, ext_php, host_length, num_suspicious_words, longest_token, tld_ip`
- vs. c0011-20261129T174630Z: entraram ['host_length']; saíram ['ext_html', 'num_question']
- Estabilidade entre folds (Jaccard médio): 0.922

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7339 | 0.0038 |
| modelo_b | xgboost | 0.7616 | 0.0032 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0277)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7705 | Vigente: 0.7707 | Δ: -0.0003 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0003 (desafiante 0.7705 x vigente 0.7707); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7727 | accuracy = 0.7678
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.009 (`tld`)
