## Ciclo `c0013-20261202T065235Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0013-20261202T065235Z` |
| data_version | `dv013-813fada7` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/46827946327 |
| commit | `166365bad4` |

### Dados
- Lotes novos incorporados: lote_0013 (4943 registros novos únicos)
- Base consolidada: 89245 registros; partições: {'treino': 62503, 'teste': 13407, 'validacao': 13335}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_params, num_letters, url_length, tld_com, num_ampersand, num_slash, has_ip, has_exec_extension, path_depth, has_query, ratio_digits, ratio_letters, ratio_special, num_equal, path_length, digits_in_host, num_digits, kw_malware, num_special, entropy, query_length, num_dots, num_question, host_length, tld_ip, ext_php, longest_token, ext_html`
- vs. c0012-20261130T223005Z: entraram ['ext_html', 'num_question']; saíram ['num_hyphen', 'num_suspicious_words']
- Estabilidade entre folds (Jaccard médio): 0.928

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7351 | 0.0055 |
| modelo_b | xgboost | 0.7609 | 0.0085 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0259)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7655 | Vigente: 0.7703 | Δ: -0.0049 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0049 (desafiante 0.7655 x vigente 0.7703); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7727 | accuracy = 0.7673
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.007 (`tld`)
