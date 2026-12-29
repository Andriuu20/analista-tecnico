# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**680 señales** del 21/06/2025 al 28/12/2026. Acierto (precio a favor al vencer): **48,1 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = -1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 397 | 49,9 % | -0.19 R |
| 52-55 % | 252 | 46,0 % | -0.16 R |
| 55-58 % | 31 | 41,9 % | -0.17 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 223 | 53,8 % | -0.20 R |
| EUR/GBP | 115 | 45,2 % | -0.07 R |
| GBP/JPY | 105 | 48,6 % | -0.16 R |
| EUR/JPY | 63 | 36,5 % | -0.42 R |
| USD/CHF | 47 | 51,1 % | +0.03 R |
| ETH/USDT | 41 | 48,8 % | -0.17 R |
| SOL/USDT | 33 | 48,5 % | -0.14 R |
| USD/CAD | 24 | 41,7 % | -0.32 R |
| USD/JPY | 10 | 70,0 % | +0.31 R |
| Oro (XAU/USD) | 10 | 40,0 % | -0.04 R |
| XRP/USDT | 6 | 0,0 % | -1.11 R |
| GBP/USD | 2 | 0,0 % | -1.07 R |
| EUR/USD | 1 | 0,0 % | -1.17 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 402 | 46,0 % | -0.19 R |
| 15m | 183 | 46,4 % | -0.23 R |
| 5m | 73 | 57,5 % | +0.02 R |
| 4h | 22 | 68,2 % | -0.16 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 459 | 47,3 % | -0.21 R |
| 1-2 h | 183 | 49,2 % | -0.07 R |
| 30-59 min | 38 | 52,6 % | -0.33 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 374 | 47,6 % | -0.19 R |
| fibonacci | 119 | 56,3 % | -0.03 R |
| estocastico | 88 | 43,2 % | -0.30 R |
| soportes | 55 | 49,1 % | -0.18 R |
| fvg | 31 | 32,3 % | -0.41 R |
| velas | 11 | 72,7 % | +0.53 R |
| bos | 7 | 28,6 % | +0.10 R |
| medias | 6 | 33,3 % | -0.45 R |
| barrida | 2 | 0,0 % | -1.14 R |
| ruptura | 1 | 0,0 % | -1.17 R |
| rsi | 1 | 0,0 % | -1.08 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 154 | 50,0 % | -0.13 R |
| 12-16 h | 143 | 44,1 % | -0.22 R |
| 08-12 h | 122 | 43,4 % | -0.29 R |
| 04-08 h | 100 | 43,0 % | -0.02 R |
| 00-04 h | 85 | 52,9 % | -0.17 R |
| 20-24 h | 76 | 60,5 % | -0.23 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 318 | 45,9 % | -0.21 R |
| lateral (<20) | 216 | 50,0 % | -0.23 R |
| débil (20-25) | 146 | 50,0 % | -0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 381 | 46,7 % | -0.16 R |
| alta | 175 | 46,9 % | -0.18 R |
| baja | 124 | 54,0 % | -0.22 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 291 | 51,5 % | -0.11 R |
| sin tendencia | 259 | 45,9 % | -0.26 R |
| en contra | 130 | 44,6 % | -0.17 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 497 | 46,7 % | -0.20 R |
| en contra | 178 | 51,1 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 475 | 48,0 % | -0.20 R |
| a favor | 205 | 48,3 % | -0.12 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 08/10 16:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.12 % |
| 23/09 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.09 % |
| 19/12 17:15 | ETH/USDT | 5m | COMPRAR | 75 min | medias | -2.05 % |
| 10/11 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.04 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 09/12 07:30 | BTC/USDT | 15m | VENDER | 150 min | estocastico | -2.02 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**765 señales** del 08/01/2021 al 25/12/2026. Acierto (precio a favor al vencer): **51,0 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = 0.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **Oro (XAU/USD)** | acierta | 60,0 % en 110 | pocos casos en la segunda mitad | ⏳ faltan datos |
| franja = **08-12 h** | acierta | 66,0 % en 50 | después 59,3 % en 54 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 446 | 49,6 % | -0.07 R |
| 52-55 % | 290 | 53,4 % | -0.06 R |
| 55-58 % | 29 | 48,3 % | +0.25 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 142 | 50,7 % | -0.08 R |
| Oro (XAU/USD) | 130 | 56,9 % | +0.07 R |
| GBP/JPY | 116 | 47,4 % | -0.11 R |
| SOL/USDT | 110 | 56,4 % | -0.03 R |
| EUR/JPY | 68 | 47,1 % | -0.03 R |
| ETH/USDT | 53 | 47,2 % | -0.20 R |
| USD/JPY | 34 | 44,1 % | -0.02 R |
| AUD/USD | 31 | 35,5 % | -0.06 R |
| BTC/USDT | 28 | 60,7 % | -0.15 R |
| GBP/USD | 28 | 42,9 % | -0.14 R |
| EUR/GBP | 19 | 63,2 % | -0.06 R |
| EUR/USD | 3 | 33,3 % | +0.32 R |
| USD/CAD | 2 | 50,0 % | +0.86 R |
| XRP/USDT | 1 | 100,0 % | — |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 405 | 50,9 % | -0.10 R |
| 1h | 154 | 48,7 % | -0.06 R |
| 1d | 151 | 53,6 % | +0.05 R |
| 15m | 55 | 50,9 % | +0.05 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 313 | 55,0 % | -0.05 R |
| 4-12 h | 230 | 48,3 % | -0.03 R |
| 12-24 h | 178 | 49,4 % | -0.13 R |
| 1-2 días | 44 | 43,2 % | +0.17 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 345 | 51,6 % | -0.05 R |
| bollinger | 173 | 54,3 % | -0.04 R |
| estocastico | 91 | 56,0 % | +0.03 R |
| ruptura | 63 | 46,0 % | -0.10 R |
| barrida | 30 | 43,3 % | -0.07 R |
| fibonacci | 25 | 48,0 % | -0.21 R |
| velas | 24 | 41,7 % | -0.07 R |
| choch | 11 | 45,5 % | +0.16 R |
| rsi | 6 | 16,7 % | -0.85 R |
| bos | 5 | 40,0 % | +0.55 R |
| medias | 5 | 60,0 % | -0.39 R |
| order_block | 2 | 100,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 218 | 50,5 % | -0.06 R |
| 00-04 h | 125 | 46,4 % | -0.09 R |
| 20-24 h | 111 | 46,8 % | -0.30 R |
| 12-16 h | 106 | 53,8 % | +0.17 R |
| 08-12 h | 104 | 62,5 % | +0.05 R |
| 16-20 h | 101 | 47,5 % | -0.07 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 329 | 49,5 % | -0.06 R |
| lateral (<20) | 264 | 58,0 % | -0.01 R |
| débil (20-25) | 172 | 43,0 % | -0.10 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 426 | 51,4 % | -0.06 R |
| baja | 180 | 51,1 % | +0.03 R |
| alta | 159 | 49,7 % | -0.14 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 303 | 48,5 % | +0.00 R |
| sin tendencia | 268 | 53,4 % | -0.02 R |
| en contra | 194 | 51,5 % | -0.19 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 458 | 53,5 % | -0.05 R |
| en contra | 305 | 47,2 % | -0.05 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 438 | 53,2 % | -0.04 R |
| a favor | 327 | 48,0 % | -0.07 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 17/11 21:00 | BTC/USDT | 4h | COMPRAR | 4800 min | bollinger | -10.70 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -8.99 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**189 señales** del 28/10/2026 al 28/12/2026. Acierto (precio a favor al vencer): **53,4 %** · resultado medio con SL/TP tras costes: **-0.23 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 125 | 51,2 % | -0.36 R |
| 52-55 % | 51 | 56,9 % | +0.01 R |
| 55-58 % | 13 | 61,5 % | +0.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 38 | 52,6 % | -0.10 R |
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| USD/CHF | 20 | 50,0 % | -0.01 R |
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
| 5m | 99 | 62,6 % | -0.06 R |
| 15m | 70 | 47,1 % | -0.32 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 134 | 56,0 % | -0.12 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 27 | 37,0 % | -0.50 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.34 R |
| soportes | 43 | 62,8 % | -0.28 R |
| estocastico | 30 | 46,7 % | -0.24 R |
| barrida | 28 | 50,0 % | -0.26 R |
| fibonacci | 25 | 68,0 % | +0.10 R |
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
| 00-04 h | 48 | 66,7 % | -0.13 R |
| 20-24 h | 27 | 40,7 % | -0.25 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 83 | 49,4 % | -0.10 R |
| lateral (<20) | 68 | 58,8 % | -0.31 R |
| débil (20-25) | 38 | 52,6 % | -0.37 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 111 | 51,4 % | -0.38 R |
| alta | 45 | 53,3 % | -0.19 R |
| baja | 33 | 60,6 % | +0.21 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 78 | 55,1 % | -0.29 R |
| sin tendencia | 65 | 53,8 % | -0.07 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 128 | 49,2 % | -0.30 R |
| en contra | 59 | 64,4 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 124 | 46,8 % | -0.32 R |
| a favor | 65 | 66,2 % | -0.04 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |
| 17/12 13:30 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.29 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 17/12 09:45 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.05 % |
| 28/12 00:45 | BTC/USDT | 15m | COMPRAR | 150 min | estocastico | -1.04 % |
| 09/12 17:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.94 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 28/12 03:15 | BTC/USDT | 15m | COMPRAR | 150 min | estocastico | -0.87 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**99 señales** del 28/10/2026 al 28/12/2026. Acierto (precio a favor al vencer): **42,4 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = -1.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **normal** | falla | 32,4 % en 37 | pocos casos en la segunda mitad | ⏳ faltan datos |
| tendencia_txt = **sin tendencia** | falla | 22,6 % en 31 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 26,2 % en 42 | después 54,3 % en 46 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 33,3 % en 42 | después 50,0 % en 38 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 61 | 41,0 % | -0.23 R |
| 52-55 % | 38 | 44,7 % | -0.39 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 26 | 53,8 % | -0.28 R |
| USD/CHF | 24 | 37,5 % | +0.12 R |
| GBP/JPY | 22 | 27,3 % | -0.58 R |
| EUR/GBP | 9 | 55,6 % | -0.16 R |
| ETH/USDT | 8 | 12,5 % | -1.02 R |
| GBP/USD | 4 | 75,0 % | +0.57 R |
| XRP/USDT | 3 | 66,7 % | -1.04 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 59 | 45,8 % | -0.26 R |
| 1h | 31 | 35,5 % | -0.39 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 42 | 40,5 % | -0.36 R |
| 4-12 h | 25 | 52,0 % | -0.27 R |
| 12-24 h | 24 | 29,2 % | -0.58 R |
| 1-2 días | 8 | 62,5 % | +0.61 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 36 | 47,2 % | -0.15 R |
| estocastico | 35 | 48,6 % | -0.31 R |
| soportes | 23 | 21,7 % | -0.43 R |
| barrida | 6 | 66,7 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 21 | 47,6 % | -0.52 R |
| 16-20 h | 19 | 52,6 % | -0.16 R |
| 08-12 h | 17 | 41,2 % | +0.07 R |
| 00-04 h | 16 | 18,8 % | -1.08 R |
| 20-24 h | 16 | 50,0 % | -0.09 R |
| 04-08 h | 10 | 40,0 % | -0.15 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 57 | 43,9 % | -0.34 R |
| lateral (<20) | 22 | 54,5 % | +0.08 R |
| débil (20-25) | 20 | 25,0 % | -0.59 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 57 | 38,6 % | -0.14 R |
| alta | 28 | 39,3 % | -0.52 R |
| baja | 14 | 64,3 % | -0.58 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 39 | 48,7 % | +0.12 R |
| sin tendencia | 39 | 25,6 % | -0.66 R |
| en contra | 21 | 61,9 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 88 | 40,9 % | -0.44 R |
| en contra | 8 | 37,5 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 80 | 41,2 % | -0.38 R |
| a favor | 19 | 47,4 % | +0.05 R |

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
| 24/12 17:00 | ETH/USDT | 4h | VENDER | 3600 min | bollinger | -3.72 % |
| 12/11 13:00 | ETH/USDT | 4h | COMPRAR | 720 min | barrida | -3.71 % |
