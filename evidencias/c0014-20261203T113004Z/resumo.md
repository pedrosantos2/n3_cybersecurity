## Ciclo `c0014-20261203T113004Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0014-20261203T113004Z` |
| data_version | `dv014-b3ee71f7` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/47096338318 |
| commit | `f44f2fcc96` |

### Dados
- Lotes novos incorporados: lote_0014 (4940 registros novos únicos)
- Base consolidada: 94185 registros; partições: {'treino': 65992, 'teste': 14134, 'validacao': 14059}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, ratio_digits, ratio_letters, num_path_tokens, num_params, num_letters, url_length, num_slash, ratio_special, tld_com, num_special, path_depth, has_ip, path_length, digits_in_host, has_exec_extension, num_ampersand, query_length, entropy, num_digits, num_equal, kw_malware, num_dots, has_query, host_length, ext_php, num_hyphen, num_suspicious_words, tld_ip, longest_token`
- vs. c0013-20261202T065235Z: entraram ['num_hyphen', 'num_suspicious_words']; saíram ['ext_html', 'num_question']
- Estabilidade entre folds (Jaccard médio): 0.940

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7301 | 0.0113 |
| modelo_b | xgboost | 0.7602 | 0.0079 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0301)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7665 | Vigente: 0.7705 | Δ: -0.0040 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0040 (desafiante 0.7665 x vigente 0.7705); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0003 | f1_macro = 0.7719 | accuracy = 0.7672
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.010 (`tld`)
