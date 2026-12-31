# Modelo Axion Lotofácil 0.3, ciclo integral

Execução: 2026-12-30T22:17:54.135362-03:00
Histórico: concursos 1 a 3867, 3867 observações, de 2003-09-29 a 2026-12-30.
Fonte principal: https://gist.githubusercontent.com/jovakf1/0efbe4f3cfde6d4308ade85178f23e1a/raw/lotofacil.txt.
SHA-256 da fonte bruta: `3793dc27324b5b848f5b8d38567e4ea4ae5d4a8b96746f197057799764e54bd1`.

## Desenho da validação

- Validação aninhada temporal, com treino expansivo e blocos externos de até 400 concursos.
- Cada configuração foi selecionada somente em uma janela interna anterior ao bloco externo.
- Carteiras externas com 10 jogos, distância Johnson mínima de cinco substituições.
- Benchmark pareado: média de 25 carteiras aleatórias diversificadas por concurso.

## Resultados agregados fora da amostra

- Previsões externas: 3367 em 9 blocos.
- Aposta única: média 9.0434, IC95% [9.001485001485001, 9.084942084942085], p contra 9 = 0.04125.
- Repetição do concurso anterior: média 8.9730, p contra 9 = 0.2006.
- Carteira de 10: melhor jogo médio 10.8031.
- Benchmark aleatório diversificado: 10.8847.
- Diferença pareada modelo menos benchmark: -0.0816, IC95% [-0.10986783486783502, -0.05386219186219204], p = 1.205e-08.

## Configurações selecionadas por bloco

- Bloco 1: concursos 501 a 900, `marg_w500_hl250.0_pr100.0`, single 8.995, carteira 10.780, aleatória 10.892.
- Bloco 2: concursos 901 a 1300, `marg_w500_hl250.0_pr100.0`, single 9.043, carteira 10.723, aleatória 10.875.
- Bloco 3: concursos 1301 a 1700, `blend_w120_lw0.25`, single 9.092, carteira 10.805, aleatória 10.888.
- Bloco 4: concursos 1701 a 2100, `blend_w120_lw0.75`, single 9.015, carteira 10.830, aleatória 10.887.
- Bloco 5: concursos 2101 a 2500, `marg_w500_hlNone_pr100.0`, single 9.070, carteira 10.770, aleatória 10.877.
- Bloco 6: concursos 2501 a 2900, `marg_w500_hlNone_pr100.0`, single 9.070, carteira 10.870, aleatória 10.886.
- Bloco 7: concursos 2901 a 3300, `marg_w500_hlNone_pr100.0`, single 9.107, carteira 10.860, aleatória 10.884.
- Bloco 8: concursos 3301 a 3700, `marg_w500_hlNone_pr100.0`, single 8.985, carteira 10.818, aleatória 10.888.
- Bloco 9: concursos 3701 a 3867, `marg_w60_hl30.0_pr100.0`, single 8.970, carteira 10.731, aleatória 10.886.

## Regimes e mudanças detectadas

- Quebras de frequência candidatas, índices: [].
- Quebras de cadência candidatas, índices: [160, 710, 2000].
- Essas quebras são diagnósticas. Não foram usadas para olhar o futuro durante a seleção aninhada.

## Previsão prospectiva registrada

- Próximo concurso: 3868.
- Último concurso observado: 3867.
- Configuração: `repeatmix_rw0.25`.
- Jogo de maior escore: 01 02 03 07 08 09 11 12 13 15 18 21 22 24 25.
- Manifesto: `results/prediction_3868_manifest.json`.
- Hash interno: `3e19d9118ef7754a6a4ab648360f50ce66e39fb8a2158b2b5069f6b7ec5f803c`.

## Conclusão metodológica

Uma vantagem só deve ser reconhecida quando a diferença fora da amostra superar o benchmark, possuir intervalo de confiança positivo e persistir entre blocos temporais. A seleção de uma carteira não constitui garantia de premiação.
