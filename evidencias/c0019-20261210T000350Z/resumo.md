## Ciclo `c0019-20261210T000350Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0019-20261210T000350Z` |
| data_version | `dv019-abfd8116` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/48436068426 |
| commit | `d3b17445c0` |

### Dados
- Lotes novos incorporados: lote_0019 (4928 registros novos únicos)
- Base consolidada: 118863 registros; partições: {'treino': 83297, 'teste': 17884, 'validacao': 17682}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_params, num_special, num_letters, ratio_special, digits_in_host, num_slash, tld_com, path_depth, has_exec_extension, has_ip, num_dots, host_length, path_length, ratio_letters, ratio_digits, num_digits, url_length, num_equal, query_length, entropy, num_ampersand, num_hyphen, kw_malware, num_suspicious_words, ext_php, tld_ip, has_query, longest_token`
- vs. c0018-20261208T212106Z: entraram ['num_hyphen']; saíram -
- Estabilidade entre folds (Jaccard médio): 0.961

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7362 | 0.0073 |
| modelo_b | xgboost | 0.7678 | 0.0058 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0316)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7696 | Vigente: 0.7686 | Δ: 0.0010 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=+0.0010 (desafiante 0.7696 x vigente 0.7686); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7684 | accuracy = 0.7650
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
