## Ciclo `c0041-20261231T171010Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0041-20261231T171010Z` |
| data_version | `dv041-340e2a0b` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/53005602117 |
| commit | `5fa4d41951` |

### Dados
- Lotes novos incorporados: lote_0041 (4930 registros novos únicos)
- Base consolidada: 227270 registros; partições: {'treino': 159129, 'teste': 34227, 'validacao': 33914}

### Votação de features (3 métodos)
- 31 features eleitas: `kw_cms, num_params, num_letters, num_path_tokens, url_length, num_ampersand, num_slash, digits_in_host, path_depth, has_exec_extension, tld_com, has_ip, ratio_letters, num_digits, ratio_digits, num_equal, entropy, path_length, ratio_special, num_special, kw_malware, query_length, num_dots, num_hyphen, has_query, tld_ip, num_question, longest_token, tld_de, num_suspicious_words, num_underscore`
- vs. c0040-20261230T200358Z: entraram ['num_question', 'num_underscore', 'tld_de']; saíram ['ext_html', 'ext_php', 'host_length']
- Estabilidade entre folds (Jaccard médio): 0.948

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7366 | 0.0037 |
| modelo_b | xgboost | 0.7660 | 0.0038 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0294)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7629 | Vigente: 0.7781 | Δ: -0.0153 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0153 (desafiante 0.7629 x vigente 0.7781); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7778 | accuracy = 0.7642
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`ratio_special`)
