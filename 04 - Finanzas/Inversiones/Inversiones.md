---
tags: [finanzas, inversiones, portfolio]
---

# 📈 Inversiones

> Última actualización: 29/06/2026 · Ficheros: `_adjuntos/acciones_etfs.xlsx` · `_adjuntos/inversiones.xlsx`

## Cuentas

| Cuenta | Plataforma | Valor actual | Invertido | G/P total | % Rent. |
|--------|-----------|-------------|----------|---------|---------|
| 🟢 TradeRepublic | Trade Republic | 10.183,66 € | ~6.302 € | +3.881,54 € | +61,6% |
| 🔵 Trading212 | Trading 212 | 5.928,40 € | ~4.990 € | +938,41 € | +18,8% |
| **Total** | | **16.112,06 €** | **~11.292 €** | **+4.819,95 €** | **+42,7%** |

Este es el importe que figura como "Invertido" en [[Plan Financiero]]. 10 posiciones únicas en total (GOOGL, AMZN y META están duplicados entre las dos cuentas).

## 🟢 Trade Republic — Posiciones (29/06/2026)

| Ticker | Nombre | Cant. | P. Compra (€) | P. Actual (€) | Valor (€) | G/P (€) | % Rent. |
|--------|--------|-------|--------------|--------------|----------|---------|---------|
| ASML | ASML N.V. | 1,909604 | 655,36 | 1.638,40 | 3.128,70 | +1.877,22 | +150,00% |
| GOOGL | Alphabet (A) | 9,738914 | 147,89 | 309,10 | 3.010,30 | +1.569,97 | +109,00% |
| AMZN | Amazon.com | 10,094361 | 173,95 | 210,05 | 2.120,32 | +364,36 | +20,75% |
| META | Meta Platforms (A) | 2,127424 | 552,76 | 494,55 | 1.052,12 | −123,83 | −10,53% |
| HIMS | Hims & Hers Health | 29,566916 | 22,94 | 29,50 | 872,22 | +193,82 | +28,57% |
| **TOTAL** | | | | | **10.183,66 €** | **+3.881,54 €** | **+61,59%** |

## 🔵 Trading 212 — Posiciones (29/06/2026)

| Ticker | Nombre | Cant. | P. Compra (€) | P. Actual (€) | Valor (€) | G/P (€) | % Rent. |
|--------|--------|-------|--------------|--------------|----------|---------|---------|
| GOOGL | Alphabet (Class A) | 4,0317141 | 155,99 | 309,27 | 1.246,88 | +617,97 | +98,26% |
| AMZN | Amazon | 5,8666148 | 194,40 | 210,07 | 1.232,38 | +91,91 | +8,06% |
| META | Meta Platforms | 2,0277731 | 533,02 | 494,04 | 1.001,81 | −79,03 | −7,31% |
| TSM | Taiwan Semiconductor | 2,1160536 | 154,06 | 395,52 | 836,94 | +510,95 | +156,74% |
| SOFI | SoFi Technologies | 45,386333 | 12,35 | 15,93 | 722,86 | +162,24 | +28,94% |
| DUOL | Duolingo | 3,4045566 | 215,61 | 102,11 | 347,63 | −386,42 | −52,64% |
| MA | Mastercard | 0,7 | 422,59 | 446,67 | 312,67 | +16,86 | +5,70% |
| DASH | DoorDash | 1,3973885 | 159,80 | 162,61 | 227,23 | +3,93 | +1,76% |
| **TOTAL** | | | | | **5.928,40 €** | **+938,41 €** | **+18,81%** |

## Estructura del fichero `inversiones.xlsx`

- **TradeRepublic / Trading212**: una hoja por cuenta. Actualiza el Precio Actual (col. F) cada vez que quieras refrescar los datos.
- **Consolidado**: suma automáticamente cantidades e importes de ambas hojas por ticker.
- **Aportaciones**: registro histórico de depósitos/retiradas por cuenta.

## Estrategia

- **Horizonte temporal:** largo plazo
- **Perfil de riesgo:** — *(por definir)*
- **Distribución objetivo:** — *(por definir)*

> Recordatorio de [[Plan Financiero]]: el dinero de la boda (horizonte ~2 años) y buena parte del de la casa (según cuánto le asignes) **no deberían estar en renta variable** — revisa si estas 10 posiciones ya incluyen dinero que en realidad tiene un horizonte corto.

## Notas

| Fecha | Nota |
|-------|------|
| 29/06/2026 | Datos iniciales cargados desde captura app TR. META en negativo (−10,53%) en ambas cuentas. |

## Dashboard visual

Hay un dashboard con gráficas (`../dashboard.mdx`) que requiere un entorno React/MDX (Next.js, Docusaurus) — Obsidian no lo renderiza. Queda guardado como referencia; pendiente construir una versión equivalente como artefacto interactivo más adelante.

Relacionado: [[Plan Financiero]] · [[Ahorros]] · [[Seguimiento Mensual Finanzas]]
