## Ciclo `c0034-20261224T162758Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0034-20261224T162758Z` |
| data_version | `dv034-77629f97` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/51624645072 |
| commit | `d496acbc88` |

### Dados
- Lotes novos incorporados: lote_0034 (4929 registros novos únicos)
- Base consolidada: 192799 registros; partições: {'treino': 134941, 'teste': 29133, 'validacao': 28725}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, num_params, url_length, num_letters, num_slash, tld_com, num_ampersand, num_digits, has_exec_extension, has_ip, path_depth, has_query, num_equal, ratio_digits, ratio_letters, path_length, ratio_special, entropy, kw_malware, num_dots, num_special, digits_in_host, query_length, num_hyphen, tld_ip, ext_php, num_suspicious_words, longest_token`
- vs. c0033-20261223T163530Z: entraram -; saíram ['host_length']
- Estabilidade entre folds (Jaccard médio): 0.906

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7389 | 0.0014 |
| modelo_b | xgboost | 0.7671 | 0.0049 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0283)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7653 | Vigente: 0.7781 | Δ: -0.0127 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0127 (desafiante 0.7653 x vigente 0.7781); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7777 | accuracy = 0.7640
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.005 (`ratio_special`)
