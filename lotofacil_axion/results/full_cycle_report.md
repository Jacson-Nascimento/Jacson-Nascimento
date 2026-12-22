# Modelo Axion Lotofácil 0.3, ciclo integral

Execução: 2026-12-21T23:22:57.549326-03:00
Histórico: concursos 1 a 3860, 3860 observações, de 2003-09-29 a 2026-12-21.
Fonte principal: https://gist.githubusercontent.com/jovakf1/0efbe4f3cfde6d4308ade85178f23e1a/raw/lotofacil.txt.
SHA-256 da fonte bruta: `796327b0dcfe2af5242b3830ba9b8cb030bcb04315e068e5faff76919623fd32`.

## Desenho da validação

- Validação aninhada temporal, com treino expansivo e blocos externos de até 400 concursos.
- Cada configuração foi selecionada somente em uma janela interna anterior ao bloco externo.
- Carteiras externas com 10 jogos, distância Johnson mínima de cinco substituições.
- Benchmark pareado: média de 25 carteiras aleatórias diversificadas por concurso.

## Resultados agregados fora da amostra

- Previsões externas: 3360 em 9 blocos.
- Aposta única: média 9.0437, IC95% [9.002678571428572, 9.086904761904762], p contra 9 = 0.03963.
- Repetição do concurso anterior: média 8.9702, p contra 9 = 0.1589.
- Carteira de 10: melhor jogo médio 10.8033.
- Benchmark aleatório diversificado: 10.8846.
- Diferença pareada modelo menos benchmark: -0.0813, IC95% [-0.10841815476190492, -0.052987797619047795], p = 1.422e-08.

## Configurações selecionadas por bloco

- Bloco 1: concursos 501 a 900, `marg_w500_hl250.0_pr100.0`, single 8.995, carteira 10.780, aleatória 10.892.
- Bloco 2: concursos 901 a 1300, `marg_w500_hl250.0_pr100.0`, single 9.043, carteira 10.723, aleatória 10.875.
- Bloco 3: concursos 1301 a 1700, `blend_w120_lw0.25`, single 9.092, carteira 10.805, aleatória 10.888.
- Bloco 4: concursos 1701 a 2100, `blend_w120_lw0.75`, single 9.015, carteira 10.830, aleatória 10.887.
- Bloco 5: concursos 2101 a 2500, `marg_w500_hlNone_pr100.0`, single 9.070, carteira 10.770, aleatória 10.877.
- Bloco 6: concursos 2501 a 2900, `marg_w500_hlNone_pr100.0`, single 9.070, carteira 10.870, aleatória 10.886.
- Bloco 7: concursos 2901 a 3300, `marg_w500_hlNone_pr100.0`, single 9.107, carteira 10.860, aleatória 10.884.
- Bloco 8: concursos 3301 a 3700, `marg_w500_hlNone_pr100.0`, single 8.985, carteira 10.818, aleatória 10.888.
- Bloco 9: concursos 3701 a 3860, `marg_w60_hl30.0_pr100.0`, single 8.975, carteira 10.731, aleatória 10.884.

## Regimes e mudanças detectadas

- Quebras de frequência candidatas, índices: [].
- Quebras de cadência candidatas, índices: [160, 710, 2000].
- Essas quebras são diagnósticas. Não foram usadas para olhar o futuro durante a seleção aninhada.

## Previsão prospectiva registrada

- Próximo concurso: 3861.
- Último concurso observado: 3860.
- Configuração: `marg_w30_hlNone_pr100.0`.
- Jogo de maior escore: 02 04 05 08 10 13 14 15 16 17 18 20 21 22 23.
- Manifesto: `results/prediction_3861_manifest.json`.
- Hash interno: `e3bfb74274a4d1462db6f1120fa2beab6797065c8deae8766fe0f178e5523d6f`.

## Conclusão metodológica

Uma vantagem só deve ser reconhecida quando a diferença fora da amostra superar o benchmark, possuir intervalo de confiança positivo e persistir entre blocos temporais. A seleção de uma carteira não constitui garantia de premiação.
