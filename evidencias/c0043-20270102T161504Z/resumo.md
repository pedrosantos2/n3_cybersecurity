## Ciclo `c0043-20270102T161504Z` — decisão: **MANTER**

| Campo | Valor |
|---|---|
| cycle_id | `c0043-20270102T161504Z` |
| data_version | `dv043-d72a21ab` |
| gatilho | `schedule` |
| execução | https://github.com/pedrosantos2/n3_cybersecurity/actions/runs/53322968695 |
| commit | `6170937e7f` |

### Dados
- Lotes novos incorporados: lote_0043 (4920 registros novos únicos)
- Base consolidada: 237122 registros; partições: {'treino': 166012, 'teste': 35663, 'validacao': 35447}

### Votação de features (3 métodos)
- 30 features eleitas: `kw_cms, num_path_tokens, num_params, tld_com, has_ip, num_special, num_slash, url_length, has_exec_extension, path_depth, ratio_letters, ratio_digits, num_letters, ratio_special, num_equal, path_length, num_ampersand, digits_in_host, num_digits, query_length, entropy, kw_malware, num_dots, tld_ip, num_suspicious_words, has_query, host_length, ext_html, num_hyphen, longest_token`
- vs. c0042-20270101T172129Z: entraram ['ext_html', 'num_hyphen']; saíram ['ext_php']
- Estabilidade entre folds (Jaccard médio): 0.911

### Competição (validação cruzada, f1_macro)
| Papel | Algoritmo | Média | Desvio |
|---|---|---|---|
| modelo_a | random_forest | 0.7399 | 0.0040 |
| modelo_b | xgboost | 0.7716 | 0.0038 |

Vencedor do ciclo: **modelo_b (xgboost)** — maior média de f1_macro na validação cruzada (Δ=0.0316)

### Promoção controlada (holdout de validação)
- Desafiante: 0.7756 | Vigente: 0.7767 | Δ: -0.0011 | limiar: 0.002
- Decisão: **manter** — supera_vigente: Δ=-0.0011 (desafiante 0.7756 x vigente 0.7767); limiar 0.002

### Previsões com o vigente (teste reservado)
- Vigente: v0005 | f1_macro = 0.7781 | accuracy = 0.7645
- Teste integrado: todas as verificações OK

### Monitoramento de drift (critério 10)
- Nível: **estavel**
- PSI máximo 0.004 (`longest_token`)
