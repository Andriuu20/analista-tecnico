# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**653 señales** del 21/06/2025 al 26/12/2026. Acierto (precio a favor al vencer): **50,1 %** · resultado medio con SL/TP tras costes: **-0.07 R** · no se distingue del azar todavía (z = 0.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 389 | 50,4 % | -0.09 R |
| 52-55 % | 204 | 49,0 % | -0.11 R |
| 55-58 % | 57 | 50,9 % | +0.28 R |
| ≥58 % | 3 | 66,7 % | -0.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 149 | 55,0 % | -0.07 R |
| EUR/GBP | 148 | 44,6 % | -0.10 R |
| GBP/JPY | 101 | 51,5 % | -0.12 R |
| USD/CHF | 89 | 57,3 % | +0.11 R |
| SOL/USDT | 41 | 46,3 % | -0.18 R |
| EUR/JPY | 40 | 40,0 % | -0.39 R |
| ETH/USDT | 29 | 55,2 % | +0.43 R |
| USD/CAD | 24 | 41,7 % | -0.32 R |
| Oro (XAU/USD) | 14 | 50,0 % | +0.45 R |
| USD/JPY | 12 | 58,3 % | -0.04 R |
| XRP/USDT | 4 | 25,0 % | -1.12 R |
| EUR/USD | 1 | 0,0 % | -1.17 R |
| GBP/USD | 1 | 0,0 % | +2.86 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 352 | 46,3 % | -0.16 R |
| 15m | 162 | 48,1 % | -0.01 R |
| 5m | 119 | 60,5 % | +0.18 R |
| 4h | 20 | 70,0 % | -0.25 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 378 | 46,0 % | -0.19 R |
| 1-2 h | 244 | 57,0 % | +0.15 R |
| 30-59 min | 31 | 45,2 % | -0.24 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 304 | 47,7 % | -0.19 R |
| fibonacci | 140 | 56,4 % | +0.14 R |
| soportes | 107 | 54,2 % | +0.01 R |
| estocastico | 68 | 38,2 % | -0.25 R |
| fvg | 23 | 52,2 % | +0.10 R |
| velas | 9 | 66,7 % | +0.07 R |
| bos | 7 | 28,6 % | +0.10 R |
| divergencia | 4 | 25,0 % | +0.43 R |
| rsi | 3 | 33,3 % | -1.13 R |
| medias | 3 | 66,7 % | +1.72 R |
| barrida | 2 | 0,0 % | -1.14 R |
| ruptura | 1 | 0,0 % | -1.17 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 140 | 51,4 % | -0.13 R |
| 12-16 h | 140 | 46,4 % | -0.07 R |
| 08-12 h | 119 | 47,9 % | -0.26 R |
| 04-08 h | 89 | 51,7 % | +0.14 R |
| 20-24 h | 83 | 51,8 % | -0.01 R |
| 00-04 h | 82 | 53,7 % | +0.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 302 | 48,3 % | -0.10 R |
| lateral (<20) | 219 | 52,1 % | -0.11 R |
| débil (20-25) | 132 | 50,8 % | +0.09 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 370 | 48,4 % | -0.04 R |
| alta | 168 | 49,4 % | -0.09 R |
| baja | 115 | 56,5 % | -0.12 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 297 | 51,9 % | -0.07 R |
| sin tendencia | 232 | 50,9 % | -0.02 R |
| en contra | 124 | 44,4 % | -0.15 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 452 | 48,7 % | -0.15 R |
| en contra | 198 | 53,0 % | +0.11 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 428 | 49,5 % | -0.13 R |
| a favor | 225 | 51,1 % | +0.06 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 08/10 16:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.12 % |
| 23/09 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.09 % |
| 10/11 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.04 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 22/12 08:10 | BTC/USDT | 5m | VENDER | 100 min | fibonacci | -1.65 % |
| 22/12 05:40 | BTC/USDT | 5m | COMPRAR | 100 min | fibonacci | -1.63 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**760 señales** del 08/01/2021 al 24/12/2026. Acierto (precio a favor al vencer): **50,8 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = 0.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 461 | 49,7 % | -0.06 R |
| 52-55 % | 268 | 53,4 % | -0.02 R |
| 55-58 % | 31 | 45,2 % | -0.03 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 145 | 51,0 % | -0.08 R |
| Oro (XAU/USD) | 128 | 56,2 % | +0.02 R |
| GBP/JPY | 125 | 48,0 % | -0.19 R |
| SOL/USDT | 104 | 57,7 % | -0.02 R |
| EUR/JPY | 72 | 44,4 % | -0.09 R |
| ETH/USDT | 60 | 43,3 % | -0.05 R |
| USD/JPY | 46 | 50,0 % | +0.07 R |
| AUD/USD | 30 | 36,7 % | -0.03 R |
| BTC/USDT | 17 | 58,8 % | +0.19 R |
| EUR/GBP | 17 | 58,8 % | +0.06 R |
| GBP/USD | 16 | 50,0 % | +0.12 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 415 | 50,1 % | -0.03 R |
| 1d | 145 | 53,8 % | +0.01 R |
| 1h | 145 | 49,7 % | -0.18 R |
| 15m | 55 | 50,9 % | +0.05 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 293 | 54,6 % | -0.01 R |
| 4-12 h | 259 | 48,3 % | -0.02 R |
| 12-24 h | 171 | 49,1 % | -0.17 R |
| 1-2 días | 37 | 45,9 % | +0.06 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 363 | 50,4 % | -0.06 R |
| bollinger | 154 | 52,6 % | +0.03 R |
| estocastico | 76 | 59,2 % | -0.02 R |
| ruptura | 63 | 46,0 % | -0.10 R |
| velas | 42 | 47,6 % | +0.10 R |
| fibonacci | 32 | 43,8 % | -0.34 R |
| barrida | 16 | 50,0 % | +0.12 R |
| choch | 12 | 41,7 % | +0.06 R |
| rsi | 6 | 16,7 % | -0.85 R |
| order_block | 4 | 50,0 % | -1.04 R |
| medias | 3 | 100,0 % | -0.06 R |
| bos | 1 | 0,0 % | -1.03 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 218 | 50,5 % | -0.05 R |
| 12-16 h | 116 | 51,7 % | +0.03 R |
| 00-04 h | 114 | 48,2 % | -0.08 R |
| 20-24 h | 114 | 41,2 % | -0.11 R |
| 08-12 h | 101 | 64,4 % | +0.05 R |
| 16-20 h | 97 | 50,5 % | -0.10 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 315 | 49,5 % | -0.03 R |
| lateral (<20) | 276 | 55,8 % | -0.07 R |
| débil (20-25) | 169 | 45,0 % | -0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 422 | 51,7 % | -0.05 R |
| baja | 184 | 52,2 % | +0.06 R |
| alta | 154 | 46,8 % | -0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 305 | 49,5 % | +0.02 R |
| sin tendencia | 261 | 53,3 % | -0.02 R |
| en contra | 194 | 49,5 % | -0.18 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 448 | 52,7 % | -0.03 R |
| en contra | 306 | 48,4 % | -0.07 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 429 | 53,6 % | -0.00 R |
| a favor | 331 | 47,1 % | -0.10 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 17/11 21:00 | BTC/USDT | 4h | COMPRAR | 4800 min | bollinger | -10.70 % |
| 25/08 10:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -10.69 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 09/06 14:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -9.45 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -8.99 % |
| 20/08 14:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -7.25 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**185 señales** del 28/10/2026 al 26/12/2026. Acierto (precio a favor al vencer): **54,1 %** · resultado medio con SL/TP tras costes: **-0.23 R** · no se distingue del azar todavía (z = 1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 124 | 51,6 % | -0.35 R |
| 52-55 % | 48 | 58,3 % | -0.01 R |
| 55-58 % | 13 | 61,5 % | +0.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 34 | 55,9 % | -0.09 R |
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
| 5m | 97 | 62,9 % | -0.08 R |
| 15m | 68 | 48,5 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 132 | 56,1 % | -0.13 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 25 | 40,0 % | -0.45 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.34 R |
| soportes | 43 | 62,8 % | -0.28 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 23 | 69,6 % | +0.03 R |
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
| 00-04 h | 45 | 68,9 % | -0.15 R |
| 20-24 h | 26 | 42,3 % | -0.21 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 80 | 50,0 % | -0.11 R |
| lateral (<20) | 67 | 59,7 % | -0.29 R |
| débil (20-25) | 38 | 52,6 % | -0.37 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 110 | 51,8 % | -0.37 R |
| alta | 43 | 53,5 % | -0.24 R |
| baja | 32 | 62,5 % | +0.26 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 76 | 56,6 % | -0.27 R |
| sin tendencia | 63 | 54,0 % | -0.09 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 125 | 50,4 % | -0.28 R |
| en contra | 58 | 63,8 % | -0.17 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 122 | 47,5 % | -0.31 R |
| a favor | 63 | 66,7 % | -0.07 R |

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
**90 señales** del 28/10/2026 al 24/12/2026. Acierto (precio a favor al vencer): **43,3 %** · resultado medio con SL/TP tras costes: **-0.26 R** · no se distingue del azar todavía (z = -1.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| temporalidad = **4h** | falla | 33,3 % en 36 | pocos casos en la segunda mitad | ⏳ faltan datos |
| volatilidad = **normal** | falla | 29,4 % en 34 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 21,1 % en 38 | después 58,1 % en 43 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 28,9 % en 38 | después 57,1 % en 35 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 53 | 43,4 % | -0.20 R |
| 52-55 % | 37 | 43,2 % | -0.35 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 25 | 52,0 % | -0.21 R |
| USD/CHF | 23 | 39,1 % | +0.12 R |
| GBP/JPY | 18 | 33,3 % | -0.53 R |
| ETH/USDT | 8 | 12,5 % | -1.02 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| XRP/USDT | 2 | 50,0 % | -1.06 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 56 | 44,6 % | -0.21 R |
| 1h | 25 | 40,0 % | -0.36 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 39 | 38,5 % | -0.34 R |
| 4-12 h | 24 | 54,2 % | -0.27 R |
| 12-24 h | 19 | 31,6 % | -0.51 R |
| 1-2 días | 8 | 62,5 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 35 | 48,6 % | -0.12 R |
| estocastico | 32 | 46,9 % | -0.26 R |
| soportes | 19 | 26,3 % | -0.38 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 20 | 45,0 % | -0.49 R |
| 16-20 h | 18 | 50,0 % | -0.02 R |
| 08-12 h | 17 | 41,2 % | +0.07 R |
| 20-24 h | 15 | 53,3 % | -0.09 R |
| 04-08 h | 10 | 40,0 % | -0.03 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 55 | 41,8 % | -0.32 R |
| débil (20-25) | 18 | 27,8 % | -0.45 R |
| lateral (<20) | 17 | 64,7 % | +0.08 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 53 | 37,7 % | -0.12 R |
| alta | 24 | 45,8 % | -0.52 R |
| baja | 13 | 61,5 % | -0.39 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 38 | 26,3 % | -0.66 R |
| a favor | 32 | 53,1 % | +0.33 R |
| en contra | 20 | 60,0 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 81 | 40,7 % | -0.41 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 73 | 42,5 % | -0.35 R |
| a favor | 17 | 47,1 % | +0.15 R |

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
