## Ciclo `c0016-20261206T175159Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0016-20261206T175159Z` |
| data_version | `dv016-86d46244` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/47681587058 |
| commit | `47a20e3ad5` |

### Dados
- Lotes novos incorporados: lote_0016 (4938 registros novos únicos)
- Base consolidada: 104063 registros; partições: {'treino': 72864, 'teste': 15665, 'validacao': 15534}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_letters, num_params, url_length, num_equal, num_slash, tld_com, has_exec_extension, has_ip, path_depth, has_query, num_hyphen, ratio_digits, path_length, ratio_letters, digits_in_host, ratio_special, entropy, num_digits, query_length, num_special, num_ampersand, kw_malware, num_dots, num_question, tld_ip, num_suspicious_words, ext_php, longest_token`
- vs. c0015-20261205T175708Z: entraram ['num_question']; saíram ['ext_html', 'host_length']
- Estabilidade entre folds (Jaccard médio): 0.937

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7378 | 0.0042 |
| modelo_b | xgboost | 0.7660 | 0.0060 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0282)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7605 | Vigente: 0.7696 | Δ: -0.0090 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0090 (desafiante 0.7605 x vigente 0.7696); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7706 | accuracy = 0.7662
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.006 (`tld`)
