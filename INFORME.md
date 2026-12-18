# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**608 señales** del 02/10/2025 al 17/12/2026. Acierto (precio a favor al vencer): **48,2 %** · resultado medio con SL/TP tras costes: **-0.13 R** · no se distingue del azar todavía (z = -0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 345 | 50,7 % | -0.16 R |
| 52-55 % | 236 | 43,2 % | -0.08 R |
| 55-58 % | 19 | 63,2 % | -0.32 R |
| ≥58 % | 8 | 50,0 % | -0.22 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 154 | 50,6 % | +0.06 R |
| XRP/USDT | 136 | 52,2 % | -0.14 R |
| GBP/JPY | 80 | 43,8 % | -0.30 R |
| SOL/USDT | 73 | 53,4 % | -0.13 R |
| EUR/JPY | 65 | 44,6 % | -0.02 R |
| Oro (XAU/USD) | 52 | 34,6 % | -0.71 R |
| USD/JPY | 19 | 63,2 % | +0.11 R |
| AUD/USD | 11 | 36,4 % | -0.44 R |
| GBP/USD | 11 | 45,5 % | -0.08 R |
| ETH/USDT | 5 | 40,0 % | +0.54 R |
| USD/CHF | 1 | 0,0 % | -1.16 R |
| USD/CAD | 1 | 0,0 % | -1.15 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 291 | 48,8 % | -0.02 R |
| 15m | 223 | 48,0 % | -0.22 R |
| 5m | 60 | 51,7 % | -0.01 R |
| 4h | 34 | 38,2 % | -0.88 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 433 | 49,2 % | -0.13 R |
| 1-2 h | 118 | 44,9 % | -0.15 R |
| 30-59 min | 57 | 47,4 % | -0.14 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 249 | 46,6 % | -0.09 R |
| estocastico | 162 | 53,1 % | -0.14 R |
| barrida | 63 | 52,4 % | +0.00 R |
| soportes | 53 | 39,6 % | -0.59 R |
| fibonacci | 48 | 47,9 % | -0.30 R |
| bos | 12 | 33,3 % | -0.49 R |
| divergencia | 10 | 40,0 % | +0.71 R |
| fvg | 9 | 44,4 % | +0.35 R |
| medias | 8 | 25,0 % | -0.32 R |
| velas | 3 | 66,7 % | +0.30 R |
| rsi | 1 | 100,0 % | -1.23 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 124 | 54,8 % | +0.09 R |
| 12-16 h | 123 | 43,1 % | -0.21 R |
| 08-12 h | 106 | 52,8 % | -0.19 R |
| 04-08 h | 94 | 46,8 % | -0.11 R |
| 20-24 h | 84 | 45,2 % | -0.10 R |
| 00-04 h | 77 | 44,2 % | -0.37 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 285 | 46,3 % | -0.23 R |
| lateral (<20) | 197 | 52,3 % | -0.06 R |
| débil (20-25) | 126 | 46,0 % | -0.02 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 345 | 44,9 % | -0.20 R |
| alta | 142 | 49,3 % | -0.01 R |
| baja | 121 | 56,2 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 256 | 45,7 % | -0.25 R |
| sin tendencia | 248 | 50,4 % | -0.02 R |
| en contra | 104 | 49,0 % | -0.12 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 493 | 49,1 % | -0.16 R |
| en contra | 110 | 43,6 % | -0.02 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 432 | 49,1 % | -0.12 R |
| a favor | 176 | 46,0 % | -0.16 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 14/11 21:45 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -2.92 % |
| 21/11 12:30 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -2.68 % |
| 06/12 12:00 | XRP/USDT | 15m | VENDER | 150 min | barrida | -2.28 % |
| 13/11 23:30 | ETH/USDT | 15m | COMPRAR | 225 min | fibonacci | -2.17 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 27/11 14:00 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -2.00 % |
| 25/11 19:15 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.84 % |
| 16/12 14:45 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -1.83 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**677 señales** del 21/12/2020 al 16/12/2026. Acierto (precio a favor al vencer): **51,6 %** · resultado medio con SL/TP tras costes: **-0.04 R** · no se distingue del azar todavía (z = 0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 403 | 52,9 % | -0.01 R |
| 52-55 % | 234 | 48,3 % | -0.12 R |
| 55-58 % | 38 | 60,5 % | +0.13 R |
| ≥58 % | 2 | 0,0 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| Oro (XAU/USD) | 128 | 53,9 % | -0.00 R |
| SOL/USDT | 123 | 58,5 % | +0.04 R |
| USD/CHF | 102 | 52,9 % | -0.03 R |
| GBP/JPY | 76 | 56,6 % | -0.07 R |
| ETH/USDT | 70 | 47,1 % | -0.14 R |
| AUD/USD | 47 | 40,4 % | -0.20 R |
| EUR/GBP | 43 | 46,5 % | -0.04 R |
| GBP/USD | 40 | 40,0 % | +0.11 R |
| EUR/JPY | 17 | 35,3 % | -0.69 R |
| USD/JPY | 13 | 69,2 % | +0.05 R |
| BTC/USDT | 11 | 45,5 % | -0.10 R |
| USD/CAD | 7 | 42,9 % | +0.68 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 374 | 51,6 % | -0.03 R |
| 1d | 149 | 51,7 % | -0.03 R |
| 1h | 130 | 52,3 % | +0.03 R |
| 15m | 24 | 45,8 % | -0.59 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 279 | 54,8 % | -0.06 R |
| 4-12 h | 192 | 48,4 % | -0.01 R |
| 12-24 h | 145 | 50,3 % | -0.12 R |
| 1-2 días | 61 | 49,2 % | +0.10 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 324 | 52,5 % | -0.03 R |
| bollinger | 157 | 51,6 % | -0.02 R |
| estocastico | 75 | 60,0 % | -0.01 R |
| fibonacci | 48 | 43,8 % | -0.27 R |
| barrida | 36 | 47,2 % | +0.13 R |
| ruptura | 16 | 37,5 % | -0.40 R |
| supertrend | 11 | 18,2 % | +0.42 R |
| bos | 6 | 50,0 % | +0.29 R |
| rsi | 6 | 66,7 % | -0.67 R |
| choch | 3 | 33,3 % | -1.08 R |
| medias | 2 | 100,0 % | +0.94 R |
| order_block | 1 | 100,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 211 | 56,4 % | -0.02 R |
| 00-04 h | 114 | 49,1 % | -0.04 R |
| 12-16 h | 101 | 47,5 % | -0.05 R |
| 08-12 h | 93 | 52,7 % | -0.00 R |
| 20-24 h | 87 | 42,5 % | -0.20 R |
| 16-20 h | 71 | 56,3 % | +0.04 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 284 | 51,4 % | -0.03 R |
| lateral (<20) | 257 | 56,4 % | -0.05 R |
| débil (20-25) | 136 | 42,6 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 373 | 50,1 % | -0.09 R |
| baja | 168 | 56,5 % | +0.09 R |
| alta | 136 | 49,3 % | -0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 269 | 50,9 % | -0.08 R |
| sin tendencia | 209 | 51,7 % | -0.04 R |
| en contra | 199 | 52,3 % | +0.01 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 455 | 52,5 % | -0.07 R |
| en contra | 220 | 49,5 % | +0.01 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 396 | 52,3 % | -0.02 R |
| a favor | 281 | 50,5 % | -0.07 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger+estocastico | -15.17 % |
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 29/01 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -10.84 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 09/06 14:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -9.45 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**172 señales** del 28/10/2026 al 18/12/2026. Acierto (precio a favor al vencer): **51,7 %** · resultado medio con SL/TP tras costes: **-0.28 R** · no se distingue del azar todavía (z = 0.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 116 | 50,0 % | -0.39 R |
| 52-55 % | 46 | 56,5 % | -0.02 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| XRP/USDT | 20 | 30,0 % | -0.47 R |
| USD/CHF | 17 | 47,1 % | -0.22 R |
| GBP/JPY | 14 | 50,0 % | -0.62 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 86 | 60,5 % | -0.17 R |
| 15m | 68 | 48,5 % | -0.32 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 121 | 53,7 % | -0.21 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 23 | 34,8 % | -0.36 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 18 | 61,1 % | -0.23 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 48 | 58,3 % | -0.18 R |
| 00-04 h | 41 | 65,9 % | -0.19 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 21 | 38,1 % | -0.41 R |
| 12-16 h | 20 | 45,0 % | -0.54 R |
| 16-20 h | 17 | 41,2 % | -0.43 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 73 | 47,9 % | -0.17 R |
| lateral (<20) | 62 | 56,5 % | -0.31 R |
| débil (20-25) | 37 | 51,4 % | -0.44 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 100 | 48,0 % | -0.40 R |
| alta | 41 | 53,7 % | -0.33 R |
| baja | 31 | 61,3 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 68 | 51,5 % | -0.39 R |
| sin tendencia | 58 | 53,4 % | -0.13 R |
| en contra | 46 | 50,0 % | -0.33 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 120 | 49,2 % | -0.36 R |
| en contra | 50 | 60,0 % | -0.15 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 119 | 47,1 % | -0.32 R |
| a favor | 53 | 62,3 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |
| 17/12 13:30 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.29 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 17/12 09:45 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.05 % |
| 09/12 17:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.94 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 17/12 09:15 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -0.83 % |
| 17/12 07:15 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -0.83 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**74 señales** del 28/10/2026 al 17/12/2026. Acierto (precio a favor al vencer): **41,9 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = -1.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 17,6 % en 34 | después 61,3 % en 31 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 18,8 % en 32 | después 63,3 % en 30 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 43 | 44,2 % | -0.20 R |
| 52-55 % | 31 | 38,7 % | -0.31 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 21 | 38,1 % | +0.18 R |
| SOL/USDT | 20 | 50,0 % | -0.16 R |
| GBP/JPY | 12 | 33,3 % | -0.74 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |
| USD/JPY | 1 | 100,0 % | -0.94 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 46 | 41,3 % | -0.20 R |
| 1h | 20 | 45,0 % | -0.38 R |
| 15m | 8 | 37,5 % | -0.19 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 33 | 36,4 % | -0.30 R |
| 4-12 h | 22 | 50,0 % | -0.28 R |
| 12-24 h | 13 | 30,8 % | -0.57 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.15 R |
| estocastico | 26 | 42,3 % | -0.20 R |
| soportes | 14 | 28,6 % | -0.41 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 2 | 50,0 % | -1.03 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 15 | 40,0 % | -0.50 R |
| 08-12 h | 15 | 46,7 % | +0.07 R |
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 16-20 h | 12 | 41,7 % | -0.01 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |
| 04-08 h | 9 | 44,4 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 48 | 37,5 % | -0.31 R |
| lateral (<20) | 16 | 68,8 % | +0.09 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.13 R |
| alta | 19 | 42,1 % | -0.53 R |
| baja | 6 | 66,7 % | -0.28 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 37 | 24,3 % | -0.65 R |
| a favor | 19 | 63,2 % | +0.42 R |
| en contra | 18 | 55,6 % | -0.08 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 65 | 38,5 % | -0.40 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 62 | 40,3 % | -0.33 R |
| a favor | 12 | 50,0 % | +0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 14/11 09:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -5.78 % |
| 10/11 17:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -5.39 % |
| 09/11 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -5.20 % |
| 09/11 13:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -4.30 % |
| 14/11 05:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -3.92 % |
| 10/11 17:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -3.89 % |
| 12/11 13:00 | ETH/USDT | 4h | COMPRAR | 720 min | barrida | -3.71 % |
| 29/10 15:00 | XRP/USDT | 1h | COMPRAR | 1200 min | estocastico | -3.36 % |
| 10/11 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -3.22 % |
