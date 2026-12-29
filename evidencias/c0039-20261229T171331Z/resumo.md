## Ciclo `c0039-20261229T171331Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0039-20261229T171331Z` |
| data_version | `dv039-b576ad9e` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/52572024397 |
| commit | `49515591c3` |

### Dados
- Lotes novos incorporados: lote_0039 (4911 registros novos únicos)
- Base consolidada: 217411 registros; partições: {'treino': 152205, 'teste': 32793, 'validacao': 32413}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_params, num_slash, tld_com, path_depth, num_digits, url_length, has_ip, num_special, has_exec_extension, has_query, num_letters, ratio_digits, num_equal, ratio_special, ratio_letters, digits_in_host, entropy, path_length, kw_malware, num_dots, tld_ip, query_length, num_ampersand, num_question, host_length, num_suspicious_words, ext_php, longest_token`
- vs. c0038-20261228T195952Z: entraram -; saíram -
- Estabilidade entre folds (Jaccard médio): 0.936

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7370 | 0.0011 |
| modelo_b | xgboost | 0.7693 | 0.0033 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0322)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7702 | Vigente: 0.7789 | Δ: -0.0088 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0088 (desafiante 0.7702 x vigente 0.7789); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7774 | accuracy = 0.7638
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`tld`)
