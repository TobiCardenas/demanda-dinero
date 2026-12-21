# Validación del panel (snapshot 2026-12-21)

Errores: 0 · Advertencias: 1

## Advertencias

- AVISO IPC var. m/m INDEC vs BCRA id 27 (±0,1 pp) antes de 2024-12: {'2017-01': '0.3pp', '2017-02': '0.4pp'}

## Chequeos

- OK  circ_public: continuo 2016-01..2026-11
- OK  cc_priv: continuo 2016-01..2026-11
- OK  ca_priv: continuo 2016-01..2026-11
- OK  m2_priv: continuo 2016-01..2026-11
- OK  m2_trans_priv: continuo 2021-01..2026-11
- OK  dav_nr: continuo 2021-01..2026-11
- OK  rate_pf30: continuo 2016-01..2026-11
- OK  rate_badlar: continuo 2016-01..2026-11
- OK  fx_a3500: continuo 2016-01..2026-11
- OK  ipc_headline: continuo 2016-12..2026-11
- OK  ipc_core: continuo 2016-12..2026-10
- OK  emae_orig: continuo 2016-01..2026-10
- OK  emae_sa: continuo 2016-01..2026-10
- OK  transf_push_ars_monto: continuo 2017-01..2026-10
- OK  pct_monto: continuo 2021-01..2026-10
- OK  debit_card_monto: continuo 2017-01..2026-09
- OK  m3_priv: continuo 2016-01..2026-11
- OK  fci_psp_saldo: continuo 2023-08..2026-09
- OK  m2_amp: continuo 2023-08..2026-09
- OK  circ_public diario: sin saltos > 7 días corridos
- OK  m2_trans_priv diario: sin saltos > 7 días corridos
- OK  cc_priv diario: sin saltos > 7 días corridos
- OK  ca_priv diario: sin saltos > 7 días corridos
- OK  rate_pf30 diario: sin saltos > 7 días corridos
- OK  circ_public: último 2026-11 = 27,269,499.94 dentro de [1e+06, 1e+09]
- OK  dav_nr: último 2026-11 = 40,230,235.94 dentro de [1e+06, 1e+09]
- OK  m2_trans_priv: último 2026-11 = 67,499,735.88 dentro de [1e+06, 1e+09]
- OK  m2_priv: último 2026-11 = 81,127,946.71 dentro de [1e+06, 1e+09]
- OK  m3_priv: último 2026-11 = 155,607,241.53 dentro de [1e+06, 1e+10]
- OK  fci_psp_saldo: último 2026-09 = 9,253,871.87 dentro de [100000, 1e+09]
- OK  rate_pf30: último 2026-11 = 21.36 dentro de [0.5, 300]
- OK  rate_badlar: último 2026-11 = 22.38 dentro de [0.5, 300]
- OK  ipc_headline: último 2026-11 = 12,980.68 dentro de [100, 1e+07]
- OK  ipc_core: último 2026-10 = 12,844.64 dentro de [100, 1e+07]
- OK  emae_sa: último 2026-10 = 152.15 dentro de [50, 400]
- OK  emae_orig: último 2026-10 = 150.02 dentro de [50, 400]
- OK  circ_public: sin valores negativos
- OK  dav_nr: sin valores negativos
- OK  m2_trans_priv: sin valores negativos
- OK  cc_priv: sin valores negativos
- OK  ca_priv: sin valores negativos
- OK  pf_priv: sin valores negativos
- OK  m3_priv: sin valores negativos
- OK  fci_psp_saldo: sin valores negativos
- OK  DAV no remunerados > 0 todos los días
- OK  M2 transaccional <= M2 privado todos los días (máx exceso -427,709)
- OK  depósitos privados en pesos: 94+95+96+97+98 = 106 - 104 (máx. dif. relativa 2.9e-16)
- OK  M3 privado >= M2 privado todos los días
- INFO M2 transaccional / M2 privado: 0.897 (2021-01-04) -> 0.828 (2026-12-15)
- OK  circulante id 67 vs id 17: máx. dif. relativa 7.66e-06 (2662 días)
- OK  IPC INDEC vs datos.gob.ar idénticos desde 2024-12
- OK  IPC var. m/m INDEC vs BCRA id 27 (±0,1 pp) desde 2024-12
- INFO IPC 2026-11: INDEC 1.5% / BCRA 1.5%
- OK  emae_orig INDEC vs datos.gob.ar, hasta 2024-08: máx. dif. 2.11e-09
- INFO emae_orig: dif. máx. en los últimos 24 meses (revisiones) 2.44e-03
- OK  emae_sa INDEC vs datos.gob.ar, hasta 2024-08: máx. dif. 2.74e-03
- INFO emae_sa: dif. máx. en los últimos 24 meses (revisiones) 5.81e-03
- OK  PIB nominal: último trimestre 2026Q2 (rezago 2 trimestres)

## Últimos datos (cotejar con la publicación oficial)

| Serie | Último mes | Valor | Var. % m/m |
|---|---|---|---|
| circ_public | 2026-11 | 27,269,499.94 | 2.35 |
| dav_nr | 2026-11 | 40,230,235.94 | 4.48 |
| m2_trans_priv | 2026-11 | 67,499,735.88 | 3.61 |
| rate_pf30 | 2026-11 | 21.36 | -1.49 |
| ipc_headline | 2026-11 | 12,980.68 | 1.52 |
| ipc_core | 2026-10 | 12,844.64 | 1.50 |
| emae_sa | 2026-10 | 152.15 | -0.04 |
| transf_push_ars_monto | 2026-10 | 106,207,358,620,345.00 | 6.48 |
| pct_monto | 2026-10 | 3,190,493,999,234.69 | 2.92 |
