## Ciclo `c0040-20261230T200358Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0040-20261230T200358Z` |
| data_version | `dv040-f40c32e0` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/52797084614 |
| commit | `d9257626e7` |

### Dados
- Lotes novos incorporados: lote_0040 (4929 registros novos únicos)
- Base consolidada: 222340 registros; partições: {'treino': 155635, 'teste': 33533, 'validacao': 33172}

### Votação de features (3 métodos)
- 31 features eleitas: `kw_cms, num_params, num_path_tokens, path_length, num_letters, tld_com, num_slash, query_length, has_ip, num_special, ratio_letters, ratio_digits, digits_in_host, path_depth, has_exec_extension, num_digits, ratio_special, num_equal, url_length, num_ampersand, kw_malware, entropy, num_dots, has_query, tld_ip, num_hyphen, num_suspicious_words, ext_html, host_length, ext_php, longest_token`
- vs. c0039-20261229T171331Z: entraram ['ext_html', 'num_hyphen']; saíram ['num_question']
- Estabilidade entre folds (Jaccard médio): 0.922

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7369 | 0.0048 |
| modelo_b | xgboost | 0.7656 | 0.0024 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0287)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7796 | Vigente: 0.7784 | Δ: 0.0013 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=+0.0013 (desafiante 0.7796 x vigente 0.7784); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7773 | accuracy = 0.7637
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`tld`)
