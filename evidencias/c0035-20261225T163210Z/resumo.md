## Ciclo `c0035-20261225T163210Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0035-20261225T163210Z` |
| data_version | `dv035-9b49fa3b` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/51814931738 |
| commit | `554c522d83` |

### Dados
- Lotes novos incorporados: lote_0035 (4933 registros novos únicos)
- Base consolidada: 197732 registros; partições: {'treino': 138389, 'teste': 29852, 'validacao': 29491}

### Votação de features (3 métodos)
- 29 features eleitas: `kw_cms, num_path_tokens, num_params, path_length, num_letters, query_length, num_slash, num_ampersand, has_ip, num_special, has_exec_extension, path_depth, tld_com, ratio_digits, num_equal, ratio_letters, ratio_special, num_digits, url_length, digits_in_host, kw_malware, entropy, num_dots, has_query, tld_ip, num_suspicious_words, ext_php, host_length, longest_token`
- vs. c0034-20261224T162758Z: entraram ['host_length']; saíram ['num_hyphen']
- Estabilidade entre folds (Jaccard médio): 0.941

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7334 | 0.0045 |
| modelo_b | xgboost | 0.7663 | 0.0071 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0329)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7677 | Vigente: 0.7779 | Δ: -0.0102 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0102 (desafiante 0.7677 x vigente 0.7779); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7775 | accuracy = 0.7640
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`ratio_special`)
