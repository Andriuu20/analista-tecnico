# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**546 señales** del 26/11/2025 al 22/12/2026. Acierto (precio a favor al vencer): **49,8 %** · resultado medio con SL/TP tras costes: **-0.03 R** · no se distingue del azar todavía (z = -0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 280 | 50,4 % | -0.02 R |
| 52-55 % | 208 | 49,5 % | -0.05 R |
| 55-58 % | 49 | 46,9 % | +0.01 R |
| ≥58 % | 9 | 55,6 % | -0.37 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 147 | 51,7 % | +0.03 R |
| GBP/JPY | 117 | 47,9 % | -0.22 R |
| USD/CHF | 82 | 58,5 % | +0.08 R |
| SOL/USDT | 59 | 52,5 % | -0.20 R |
| EUR/JPY | 41 | 43,9 % | -0.10 R |
| ETH/USDT | 28 | 46,4 % | +0.47 R |
| Oro (XAU/USD) | 15 | 60,0 % | +0.40 R |
| AUD/USD | 12 | 33,3 % | -0.88 R |
| GBP/USD | 11 | 45,5 % | +0.63 R |
| EUR/USD | 9 | 22,2 % | -0.52 R |
| XRP/USDT | 9 | 44,4 % | +0.94 R |
| USD/CAD | 8 | 25,0 % | -0.56 R |
| USD/JPY | 8 | 50,0 % | -0.04 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 302 | 50,0 % | -0.04 R |
| 5m | 122 | 53,3 % | +0.05 R |
| 15m | 114 | 43,9 % | -0.10 R |
| 4h | 8 | 75,0 % | -0.03 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 277 | 49,5 % | -0.03 R |
| 1-2 h | 243 | 51,4 % | -0.00 R |
| 30-59 min | 26 | 38,5 % | -0.33 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 317 | 51,1 % | -0.06 R |
| fibonacci | 91 | 45,1 % | -0.08 R |
| soportes | 51 | 62,7 % | +0.06 R |
| estocastico | 34 | 44,1 % | -0.27 R |
| fvg | 24 | 37,5 % | -0.06 R |
| barrida | 13 | 46,2 % | +0.65 R |
| velas | 13 | 38,5 % | -0.28 R |
| divergencia | 8 | 37,5 % | +0.52 R |
| bos | 5 | 40,0 % | -0.24 R |
| rsi | 1 | 0,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 131 | 45,8 % | -0.13 R |
| 16-20 h | 125 | 50,4 % | -0.01 R |
| 08-12 h | 100 | 45,0 % | -0.09 R |
| 04-08 h | 72 | 48,6 % | +0.05 R |
| 00-04 h | 66 | 51,5 % | -0.04 R |
| 20-24 h | 52 | 67,3 % | +0.17 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 251 | 47,8 % | -0.11 R |
| lateral (<20) | 182 | 53,8 % | -0.03 R |
| débil (20-25) | 113 | 47,8 % | +0.13 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 311 | 49,8 % | +0.00 R |
| alta | 148 | 43,2 % | -0.18 R |
| baja | 87 | 60,9 % | +0.10 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 273 | 52,7 % | -0.02 R |
| sin tendencia | 196 | 46,9 % | -0.04 R |
| en contra | 77 | 46,8 % | -0.04 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 400 | 51,7 % | -0.01 R |
| en contra | 143 | 44,8 % | -0.11 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 370 | 51,4 % | +0.01 R |
| a favor | 176 | 46,6 % | -0.12 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 21/11 12:15 | ETH/USDT | 15m | VENDER | 75 min | fibonacci | -1.61 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 20/11 01:30 | ETH/USDT | 15m | COMPRAR | 75 min | fibonacci | -1.12 % |
| 25/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -1.11 % |
| 24/08 15:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.10 % |
| 25/08 04:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -0.96 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**718 señales** del 08/01/2021 al 19/12/2026. Acierto (precio a favor al vencer): **50,6 %** · resultado medio con SL/TP tras costes: **-0.00 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 437 | 49,4 % | -0.04 R |
| 52-55 % | 245 | 51,0 % | +0.02 R |
| 55-58 % | 35 | 62,9 % | +0.30 R |
| ≥58 % | 1 | 0,0 % | -1.03 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| Oro (XAU/USD) | 128 | 53,1 % | -0.01 R |
| SOL/USDT | 117 | 60,7 % | +0.08 R |
| GBP/JPY | 115 | 48,7 % | -0.17 R |
| USD/CHF | 107 | 57,0 % | +0.10 R |
| ETH/USDT | 67 | 43,3 % | -0.17 R |
| USD/JPY | 47 | 46,8 % | -0.09 R |
| EUR/JPY | 41 | 41,5 % | +0.11 R |
| GBP/USD | 31 | 35,5 % | +0.02 R |
| AUD/USD | 30 | 33,3 % | -0.09 R |
| EUR/GBP | 18 | 44,4 % | +0.13 R |
| BTC/USDT | 11 | 72,7 % | +0.68 R |
| USD/CAD | 5 | 40,0 % | +0.60 R |
| EUR/USD | 1 | 0,0 % | -1.05 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 403 | 51,6 % | +0.02 R |
| 1h | 144 | 48,6 % | -0.08 R |
| 1d | 143 | 50,3 % | -0.05 R |
| 15m | 28 | 46,4 % | +0.28 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 288 | 55,2 % | -0.01 R |
| 4-12 h | 209 | 44,5 % | -0.05 R |
| 12-24 h | 174 | 50,0 % | +0.01 R |
| 1-2 días | 47 | 51,1 % | +0.15 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 335 | 51,0 % | -0.01 R |
| bollinger | 147 | 53,1 % | +0.07 R |
| estocastico | 83 | 63,9 % | +0.02 R |
| ruptura | 36 | 41,7 % | +0.21 R |
| velas | 35 | 40,0 % | -0.08 R |
| fibonacci | 33 | 39,4 % | -0.37 R |
| barrida | 27 | 40,7 % | +0.03 R |
| choch | 10 | 50,0 % | -0.02 R |
| supertrend | 10 | 20,0 % | +0.17 R |
| bos | 6 | 50,0 % | +0.29 R |
| rsi | 4 | 50,0 % | -1.05 R |
| medias | 3 | 100,0 % | -0.06 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 213 | 50,2 % | -0.02 R |
| 00-04 h | 120 | 47,5 % | -0.04 R |
| 20-24 h | 113 | 46,9 % | -0.15 R |
| 12-16 h | 101 | 52,5 % | +0.10 R |
| 16-20 h | 86 | 50,0 % | +0.03 R |
| 08-12 h | 85 | 58,8 % | +0.12 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 310 | 51,0 % | +0.03 R |
| lateral (<20) | 262 | 52,3 % | -0.07 R |
| débil (20-25) | 146 | 46,6 % | +0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 374 | 51,1 % | +0.01 R |
| baja | 189 | 54,0 % | +0.09 R |
| alta | 155 | 45,2 % | -0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 281 | 48,0 % | +0.02 R |
| sin tendencia | 255 | 52,2 % | +0.01 R |
| en contra | 182 | 52,2 % | -0.06 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 446 | 53,6 % | -0.01 R |
| en contra | 266 | 45,9 % | +0.01 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 404 | 53,5 % | +0.03 R |
| a favor | 314 | 46,8 % | -0.04 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 27/08 06:00 | Oro (XAU/USD) | 1d | COMPRAR | 4320 min | soportes | -5.74 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**177 señales** del 28/10/2026 al 23/12/2026. Acierto (precio a favor al vencer): **52,5 %** · resultado medio con SL/TP tras costes: **-0.27 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 120 | 50,8 % | -0.38 R |
| 52-55 % | 47 | 57,4 % | +0.02 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 27 | 48,1 % | -0.17 R |
| XRP/USDT | 20 | 30,0 % | -0.47 R |
| USD/CHF | 19 | 47,4 % | -0.17 R |
| GBP/JPY | 14 | 50,0 % | -0.48 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| Oro (XAU/USD) | 7 | 57,1 % | -0.12 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 89 | 60,7 % | -0.14 R |
| 15m | 68 | 48,5 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 124 | 54,0 % | -0.18 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 25 | 40,0 % | -0.45 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 44 | 36,4 % | -0.43 R |
| soportes | 43 | 62,8 % | -0.28 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 18 | 61,1 % | -0.17 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| ruptura | 3 | 66,7 % | +0.17 R |
| velas | 2 | 100,0 % | +1.23 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 51 | 58,8 % | -0.12 R |
| 00-04 h | 42 | 66,7 % | -0.21 R |
| 20-24 h | 25 | 40,0 % | -0.25 R |
| 04-08 h | 22 | 40,9 % | -0.43 R |
| 12-16 h | 20 | 45,0 % | -0.54 R |
| 16-20 h | 17 | 41,2 % | -0.33 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 76 | 48,7 % | -0.11 R |
| lateral (<20) | 64 | 57,8 % | -0.35 R |
| débil (20-25) | 37 | 51,4 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 105 | 49,5 % | -0.39 R |
| alta | 41 | 53,7 % | -0.30 R |
| baja | 31 | 61,3 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 71 | 53,5 % | -0.35 R |
| sin tendencia | 60 | 53,3 % | -0.11 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 122 | 49,2 % | -0.35 R |
| en contra | 53 | 62,3 % | -0.14 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 121 | 47,1 % | -0.34 R |
| a favor | 56 | 64,3 % | -0.11 R |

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
**82 señales** del 28/10/2026 al 19/12/2026. Acierto (precio a favor al vencer): **45,1 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = -0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| temporalidad = **4h** | falla | 28,1 % en 32 | pocos casos en la segunda mitad | ⏳ faltan datos |
| fuerza_adx = **fuerte (≥25)** | falla | 29,0 % en 31 | pocos casos en la segunda mitad | ⏳ faltan datos |
| volatilidad = **normal** | falla | 23,3 % en 30 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 17,1 % en 35 | después 65,8 % en 38 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 22,9 % en 35 | después 66,7 % en 33 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 48 | 47,9 % | -0.20 R |
| 52-55 % | 34 | 41,2 % | -0.33 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 23 | 52,2 % | -0.16 R |
| USD/CHF | 22 | 40,9 % | +0.12 R |
| GBP/JPY | 14 | 35,7 % | -0.53 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| XRP/USDT | 2 | 50,0 % | -1.06 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 51 | 45,1 % | -0.19 R |
| 1h | 22 | 45,5 % | -0.36 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 36 | 38,9 % | -0.32 R |
| 4-12 h | 23 | 52,2 % | -0.27 R |
| 12-24 h | 16 | 37,5 % | -0.51 R |
| 1-2 días | 7 | 71,4 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 32 | 50,0 % | -0.12 R |
| estocastico | 30 | 46,7 % | -0.23 R |
| soportes | 16 | 31,2 % | -0.38 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 19 | 47,4 % | -0.49 R |
| 08-12 h | 15 | 46,7 % | +0.07 R |
| 16-20 h | 15 | 53,3 % | -0.02 R |
| 20-24 h | 14 | 50,0 % | -0.01 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |
| 04-08 h | 9 | 44,4 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 53 | 41,5 % | -0.32 R |
| lateral (<20) | 16 | 68,8 % | +0.08 R |
| débil (20-25) | 13 | 30,8 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.12 R |
| alta | 23 | 47,8 % | -0.52 R |
| baja | 10 | 70,0 % | -0.28 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 38 | 26,3 % | -0.66 R |
| a favor | 25 | 64,0 % | +0.40 R |
| en contra | 19 | 57,9 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 73 | 42,5 % | -0.40 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 68 | 44,1 % | -0.35 R |
| a favor | 14 | 50,0 % | +0.23 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 17/12 21:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -6.75 % |
| 14/11 09:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -5.78 % |
| 10/11 17:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -5.39 % |
| 09/11 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -5.20 % |
| 09/11 13:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -4.30 % |
| 14/11 05:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -3.92 % |
| 10/11 17:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -3.89 % |
| 12/11 13:00 | ETH/USDT | 4h | COMPRAR | 720 min | barrida | -3.71 % |
| 29/10 15:00 | XRP/USDT | 1h | COMPRAR | 1200 min | estocastico | -3.36 % |
