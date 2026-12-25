# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**610 señales** del 22/06/2025 al 24/12/2026. Acierto (precio a favor al vencer): **50,7 %** · resultado medio con SL/TP tras costes: **-0.11 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 348 | 50,3 % | -0.16 R |
| 52-55 % | 213 | 52,6 % | -0.09 R |
| 55-58 % | 40 | 42,5 % | +0.08 R |
| ≥58 % | 9 | 55,6 % | +0.23 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 166 | 51,2 % | +0.01 R |
| GBP/JPY | 142 | 52,1 % | -0.19 R |
| EUR/JPY | 71 | 36,6 % | -0.27 R |
| USD/CHF | 60 | 63,3 % | -0.03 R |
| Oro (XAU/USD) | 56 | 51,8 % | -0.81 R |
| SOL/USDT | 56 | 50,0 % | -0.03 R |
| ETH/USDT | 32 | 46,9 % | +0.41 R |
| BTC/USDT | 15 | 60,0 % | -0.09 R |
| USD/JPY | 10 | 50,0 % | +0.31 R |
| GBP/USD | 1 | 0,0 % | +2.86 R |
| XRP/USDT | 1 | 0,0 % | -1.05 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 360 | 47,8 % | -0.08 R |
| 15m | 135 | 50,4 % | -0.02 R |
| 5m | 64 | 64,1 % | +0.04 R |
| 4h | 51 | 54,9 % | -0.93 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 354 | 48,0 % | -0.16 R |
| 1-2 h | 241 | 53,9 % | -0.06 R |
| 30-59 min | 15 | 60,0 % | -0.06 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 330 | 52,4 % | -0.04 R |
| fibonacci | 101 | 47,5 % | +0.05 R |
| soportes | 76 | 52,6 % | -0.58 R |
| estocastico | 41 | 41,5 % | -0.20 R |
| fvg | 34 | 47,1 % | -0.27 R |
| bos | 15 | 40,0 % | -0.37 R |
| ruptura | 9 | 55,6 % | -0.78 R |
| barrida | 8 | 75,0 % | +0.33 R |
| divergencia | 5 | 40,0 % | +0.92 R |
| velas | 2 | 0,0 % | -1.04 R |
| rsi | 1 | 100,0 % | -1.13 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 145 | 46,9 % | -0.03 R |
| 16-20 h | 130 | 50,8 % | -0.04 R |
| 08-12 h | 97 | 47,4 % | -0.20 R |
| 00-04 h | 81 | 50,6 % | -0.29 R |
| 20-24 h | 81 | 61,7 % | -0.20 R |
| 04-08 h | 76 | 50,0 % | -0.00 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 280 | 50,4 % | -0.12 R |
| lateral (<20) | 224 | 50,9 % | -0.15 R |
| débil (20-25) | 106 | 50,9 % | -0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 346 | 52,6 % | -0.09 R |
| alta | 157 | 46,5 % | -0.14 R |
| baja | 107 | 50,5 % | -0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 313 | 52,7 % | -0.17 R |
| sin tendencia | 211 | 49,3 % | -0.06 R |
| en contra | 86 | 46,5 % | -0.03 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 427 | 52,0 % | -0.07 R |
| en contra | 180 | 47,8 % | -0.23 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 400 | 50,7 % | -0.08 R |
| a favor | 210 | 50,5 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 13/11 01:45 | SOL/USDT | 15m | COMPRAR | 150 min | bollinger | -2.75 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 21/11 12:15 | ETH/USDT | 15m | VENDER | 75 min | fibonacci | -1.61 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 04/08 22:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -1.40 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 09/07 02:00 | ETH/USDT | 4h | VENDER | 240 min | bollinger | -1.28 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**701 señales** del 08/01/2021 al 23/12/2026. Acierto (precio a favor al vencer): **50,5 %** · resultado medio con SL/TP tras costes: **-0.00 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **Oro (XAU/USD)** | acierta | 60,4 % en 106 | pocos casos en la segunda mitad | ⏳ faltan datos |
| franja = **08-12 h** | acierta | 65,9 % en 41 | después 62,0 % en 50 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 431 | 50,1 % | -0.02 R |
| 52-55 % | 240 | 52,1 % | +0.01 R |
| 55-58 % | 30 | 43,3 % | +0.21 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 148 | 52,7 % | -0.03 R |
| Oro (XAU/USD) | 128 | 56,2 % | +0.02 R |
| SOL/USDT | 105 | 57,1 % | +0.05 R |
| GBP/JPY | 91 | 46,2 % | -0.09 R |
| ETH/USDT | 63 | 47,6 % | -0.03 R |
| EUR/JPY | 46 | 39,1 % | -0.16 R |
| USD/JPY | 38 | 36,8 % | -0.05 R |
| AUD/USD | 30 | 36,7 % | -0.03 R |
| EUR/GBP | 21 | 52,4 % | +0.19 R |
| GBP/USD | 15 | 46,7 % | -0.12 R |
| BTC/USDT | 9 | 77,8 % | +0.74 R |
| USD/CAD | 7 | 57,1 % | +1.04 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 403 | 50,6 % | -0.01 R |
| 1d | 145 | 53,8 % | +0.01 R |
| 1h | 118 | 49,2 % | +0.02 R |
| 15m | 35 | 40,0 % | +0.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 289 | 55,0 % | +0.02 R |
| 4-12 h | 239 | 46,0 % | -0.04 R |
| 12-24 h | 133 | 48,9 % | -0.01 R |
| 1-2 días | 40 | 50,0 % | +0.10 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 334 | 52,1 % | +0.01 R |
| bollinger | 150 | 54,0 % | +0.10 R |
| estocastico | 79 | 59,5 % | +0.07 R |
| ruptura | 45 | 40,0 % | -0.04 R |
| velas | 32 | 34,4 % | -0.11 R |
| fibonacci | 29 | 37,9 % | -0.57 R |
| barrida | 24 | 45,8 % | +0.14 R |
| rsi | 7 | 14,3 % | -0.67 R |
| bos | 6 | 50,0 % | +0.29 R |
| choch | 4 | 50,0 % | -0.64 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 215 | 51,6 % | +0.02 R |
| 00-04 h | 106 | 46,2 % | -0.14 R |
| 20-24 h | 99 | 37,4 % | -0.18 R |
| 12-16 h | 95 | 55,8 % | +0.19 R |
| 16-20 h | 95 | 48,4 % | +0.01 R |
| 08-12 h | 91 | 63,7 % | +0.10 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 293 | 50,5 % | -0.01 R |
| lateral (<20) | 257 | 54,5 % | -0.02 R |
| débil (20-25) | 151 | 43,7 % | +0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 371 | 49,9 % | -0.05 R |
| baja | 177 | 54,2 % | +0.15 R |
| alta | 153 | 47,7 % | -0.05 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 272 | 48,5 % | +0.05 R |
| sin tendencia | 252 | 53,6 % | +0.06 R |
| en contra | 177 | 49,2 % | -0.16 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 442 | 52,7 % | +0.00 R |
| en contra | 254 | 46,9 % | -0.01 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 415 | 53,0 % | +0.05 R |
| a favor | 286 | 46,9 % | -0.07 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -8.99 % |
| 20/08 14:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -7.25 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 27/08 06:00 | Oro (XAU/USD) | 1d | COMPRAR | 4320 min | soportes | -5.74 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**183 señales** del 28/10/2026 al 25/12/2026. Acierto (precio a favor al vencer): **53,6 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = 1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 123 | 51,2 % | -0.39 R |
| 52-55 % | 47 | 57,4 % | +0.02 R |
| 55-58 % | 13 | 61,5 % | +0.08 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| BTC/USDT | 32 | 53,1 % | -0.11 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| USD/CHF | 20 | 50,0 % | -0.15 R |
| XRP/USDT | 20 | 30,0 % | -0.47 R |
| GBP/JPY | 14 | 50,0 % | -0.48 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| Oro (XAU/USD) | 7 | 57,1 % | -0.12 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 95 | 62,1 % | -0.12 R |
| 15m | 68 | 48,5 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 130 | 55,4 % | -0.16 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 25 | 40,0 % | -0.45 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.41 R |
| soportes | 43 | 62,8 % | -0.28 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 21 | 66,7 % | +0.03 R |
| rsi | 11 | 54,5 % | -0.53 R |
| ruptura | 5 | 60,0 % | -0.33 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 52 | 59,6 % | -0.14 R |
| 00-04 h | 44 | 68,2 % | -0.21 R |
| 20-24 h | 25 | 40,0 % | -0.25 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 79 | 49,4 % | -0.13 R |
| lateral (<20) | 66 | 59,1 % | -0.28 R |
| débil (20-25) | 38 | 52,6 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 108 | 50,9 % | -0.38 R |
| alta | 43 | 53,5 % | -0.31 R |
| baja | 32 | 62,5 % | +0.26 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 75 | 56,0 % | -0.31 R |
| sin tendencia | 62 | 53,2 % | -0.11 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 124 | 50,0 % | -0.32 R |
| en contra | 57 | 63,2 % | -0.16 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 122 | 47,5 % | -0.34 R |
| a favor | 61 | 65,6 % | -0.08 R |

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
**85 señales** del 28/10/2026 al 24/12/2026. Acierto (precio a favor al vencer): **44,7 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = -1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| temporalidad = **4h** | falla | 30,3 % en 33 | pocos casos en la segunda mitad | ⏳ faltan datos |
| fuerza_adx = **fuerte (≥25)** | falla | 31,2 % en 32 | pocos casos en la segunda mitad | ⏳ faltan datos |
| volatilidad = **normal** | falla | 25,8 % en 31 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 17,1 % en 35 | después 63,4 % en 41 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 25,0 % en 36 | después 63,6 % en 33 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 50 | 46,0 % | -0.20 R |
| 52-55 % | 35 | 42,9 % | -0.33 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 24 | 54,2 % | -0.16 R |
| USD/CHF | 23 | 39,1 % | +0.12 R |
| GBP/JPY | 15 | 33,3 % | -0.53 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| XRP/USDT | 2 | 50,0 % | -1.06 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 53 | 45,3 % | -0.19 R |
| 1h | 23 | 43,5 % | -0.36 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 38 | 39,5 % | -0.32 R |
| 4-12 h | 23 | 52,2 % | -0.27 R |
| 12-24 h | 17 | 35,3 % | -0.51 R |
| 1-2 días | 7 | 71,4 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 32 | 50,0 % | -0.12 R |
| estocastico | 32 | 46,9 % | -0.23 R |
| soportes | 17 | 29,4 % | -0.38 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 19 | 47,4 % | -0.49 R |
| 08-12 h | 16 | 43,8 % | +0.07 R |
| 16-20 h | 15 | 53,3 % | -0.02 R |
| 20-24 h | 15 | 53,3 % | -0.01 R |
| 04-08 h | 10 | 40,0 % | -0.03 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 53 | 41,5 % | -0.32 R |
| lateral (<20) | 16 | 68,8 % | +0.08 R |
| débil (20-25) | 16 | 31,2 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 50 | 38,0 % | -0.12 R |
| alta | 24 | 45,8 % | -0.52 R |
| baja | 11 | 72,7 % | -0.28 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 38 | 26,3 % | -0.66 R |
| a favor | 27 | 59,3 % | +0.40 R |
| en contra | 20 | 60,0 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 76 | 42,1 % | -0.40 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 69 | 43,5 % | -0.35 R |
| a favor | 16 | 50,0 % | +0.23 R |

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
