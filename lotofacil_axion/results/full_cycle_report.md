# Modelo Axion Lotofácil 0.3, ciclo integral

Execução: 2026-12-09T02:01:25.196744-03:00
Histórico: concursos 1 a 3849, 3849 observações, de 2003-09-29 a 2026-12-08.
Fonte principal: https://gist.githubusercontent.com/jovakf1/0efbe4f3cfde6d4308ade85178f23e1a/raw/lotofacil.txt.
SHA-256 da fonte bruta: `4673a4cb7ac02cdadd43840981319e7580025be9cf97359eaf18536a39f41dbe`.

## Desenho da validação

- Validação aninhada temporal, com treino expansivo e blocos externos de até 400 concursos.
- Cada configuração foi selecionada somente em uma janela interna anterior ao bloco externo.
- Carteiras externas com 10 jogos, distância Johnson mínima de cinco substituições.
- Benchmark pareado: média de 25 carteiras aleatórias diversificadas por concurso.

## Resultados agregados fora da amostra

- Previsões externas: 3349 em 9 blocos.
- Aposta única: média 9.0442, IC95% [9.001791579575993, 9.086294416243655], p contra 9 = 0.03809.
- Repetição do concurso anterior: média 8.9704, p contra 9 = 0.1627.
- Carteira de 10: melhor jogo médio 10.8041.
- Benchmark aleatório diversificado: 10.8846.
- Diferença pareada modelo menos benchmark: -0.0804, IC95% [-0.10854732756046598, -0.05160794266945375], p = 2.205e-08.

## Configurações selecionadas por bloco

- Bloco 1: concursos 501 a 900, `marg_w500_hl250.0_pr100.0`, single 8.995, carteira 10.780, aleatória 10.892.
- Bloco 2: concursos 901 a 1300, `marg_w500_hl250.0_pr100.0`, single 9.043, carteira 10.723, aleatória 10.875.
- Bloco 3: concursos 1301 a 1700, `blend_w120_lw0.25`, single 9.092, carteira 10.805, aleatória 10.888.
- Bloco 4: concursos 1701 a 2100, `blend_w120_lw0.75`, single 9.015, carteira 10.830, aleatória 10.887.
- Bloco 5: concursos 2101 a 2500, `marg_w500_hlNone_pr100.0`, single 9.070, carteira 10.770, aleatória 10.877.
- Bloco 6: concursos 2501 a 2900, `marg_w500_hlNone_pr100.0`, single 9.070, carteira 10.870, aleatória 10.886.
- Bloco 7: concursos 2901 a 3300, `marg_w500_hlNone_pr100.0`, single 9.107, carteira 10.860, aleatória 10.884.
- Bloco 8: concursos 3301 a 3700, `marg_w500_hlNone_pr100.0`, single 8.985, carteira 10.818, aleatória 10.888.
- Bloco 9: concursos 3701 a 3849, `marg_w60_hl30.0_pr100.0`, single 8.980, carteira 10.745, aleatória 10.883.

## Regimes e mudanças detectadas

- Quebras de frequência candidatas, índices: [].
- Quebras de cadência candidatas, índices: [160, 710, 2000].
- Essas quebras são diagnósticas. Não foram usadas para olhar o futuro durante a seleção aninhada.

## Previsão prospectiva registrada

- Próximo concurso: 3850.
- Último concurso observado: 3849.
- Configuração: `marg_w30_hlNone_pr100.0`.
- Jogo de maior escore: 02 03 05 10 12 13 15 16 17 18 20 21 22 23 24.
- Manifesto: `results/prediction_3850_manifest.json`.
- Hash interno: `12cac0aecb1f836cca9656d137572bdb92c77a46f02cdba1242007ee3081f7b3`.

## Conclusão metodológica

Uma vantagem só deve ser reconhecida quando a diferença fora da amostra superar o benchmark, possuir intervalo de confiança positivo e persistir entre blocos temporais. A seleção de uma carteira não constitui garantia de premiação.
