# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**731 señales** del 02/10/2025 al 16/12/2026. Acierto (precio a favor al vencer): **50,3 %** · resultado medio con SL/TP tras costes: **-0.20 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 418 | 51,9 % | -0.23 R |
| 52-55 % | 273 | 47,6 % | -0.14 R |
| 55-58 % | 35 | 51,4 % | -0.31 R |
| ≥58 % | 5 | 60,0 % | +0.12 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 164 | 52,4 % | -0.04 R |
| XRP/USDT | 155 | 52,9 % | -0.16 R |
| GBP/JPY | 111 | 48,6 % | -0.24 R |
| EUR/JPY | 80 | 50,0 % | -0.10 R |
| SOL/USDT | 80 | 50,0 % | -0.38 R |
| Oro (XAU/USD) | 51 | 39,2 % | -0.71 R |
| USD/CHF | 32 | 56,2 % | -0.06 R |
| USD/JPY | 27 | 59,3 % | -0.37 R |
| ETH/USDT | 13 | 46,2 % | +0.56 R |
| AUD/USD | 10 | 20,0 % | -1.19 R |
| GBP/USD | 5 | 60,0 % | -0.44 R |
| USD/CAD | 3 | 33,3 % | +0.19 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 280 | 50,0 % | -0.07 R |
| 15m | 224 | 51,3 % | -0.26 R |
| 5m | 166 | 50,6 % | -0.18 R |
| 4h | 61 | 47,5 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 454 | 50,7 % | -0.19 R |
| 1-2 h | 181 | 49,7 % | -0.11 R |
| 30-59 min | 96 | 50,0 % | -0.40 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 246 | 50,0 % | -0.13 R |
| estocastico | 154 | 53,9 % | -0.14 R |
| barrida | 110 | 50,9 % | -0.34 R |
| soportes | 100 | 46,0 % | -0.42 R |
| fibonacci | 54 | 51,9 % | -0.19 R |
| velas | 43 | 53,5 % | -0.28 R |
| fvg | 21 | 38,1 % | +0.35 R |
| bos | 13 | 38,5 % | -0.22 R |
| divergencia | 3 | 33,3 % | -0.38 R |
| rsi | 1 | 100,0 % | -1.23 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 150 | 56,0 % | +0.12 R |
| 12-16 h | 149 | 49,0 % | -0.29 R |
| 08-12 h | 126 | 51,6 % | -0.21 R |
| 20-24 h | 108 | 45,4 % | -0.25 R |
| 04-08 h | 103 | 46,6 % | -0.28 R |
| 00-04 h | 95 | 51,6 % | -0.38 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 313 | 49,2 % | -0.27 R |
| lateral (<20) | 275 | 50,9 % | -0.18 R |
| débil (20-25) | 143 | 51,7 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 392 | 48,0 % | -0.26 R |
| alta | 190 | 48,4 % | -0.13 R |
| baja | 149 | 59,1 % | -0.11 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 313 | 47,3 % | -0.29 R |
| sin tendencia | 275 | 52,0 % | -0.10 R |
| en contra | 143 | 53,8 % | -0.20 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 557 | 51,2 % | -0.18 R |
| en contra | 169 | 47,9 % | -0.26 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 478 | 50,6 % | -0.21 R |
| a favor | 253 | 49,8 % | -0.17 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 14/11 21:45 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -2.92 % |
| 21/11 12:30 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -2.68 % |
| 06/12 12:00 | XRP/USDT | 15m | VENDER | 150 min | barrida | -2.28 % |
| 14/12 23:10 | SOL/USDT | 5m | COMPRAR | 50 min | barrida | -2.09 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 27/11 14:00 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -2.00 % |
| 25/11 19:15 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.84 % |
| 05/12 19:20 | ETH/USDT | 5m | COMPRAR | 75 min | fvg | -1.83 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**653 señales** del 21/12/2020 al 16/12/2026. Acierto (precio a favor al vencer): **51,1 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **Oro (XAU/USD)** | acierta | 60,0 % en 105 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 373 | 51,2 % | -0.03 R |
| 52-55 % | 243 | 51,0 % | -0.08 R |
| 55-58 % | 35 | 54,3 % | +0.13 R |
| ≥58 % | 2 | 0,0 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| Oro (XAU/USD) | 126 | 56,3 % | +0.01 R |
| SOL/USDT | 123 | 59,3 % | -0.01 R |
| GBP/JPY | 74 | 43,2 % | -0.26 R |
| ETH/USDT | 68 | 48,5 % | -0.12 R |
| USD/CHF | 68 | 54,4 % | +0.02 R |
| EUR/GBP | 54 | 55,6 % | +0.15 R |
| GBP/USD | 49 | 40,8 % | -0.00 R |
| AUD/USD | 36 | 38,9 % | -0.25 R |
| EUR/JPY | 36 | 41,7 % | -0.21 R |
| BTC/USDT | 11 | 45,5 % | -0.05 R |
| USD/CAD | 7 | 42,9 % | +0.68 R |
| USD/JPY | 1 | 100,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 360 | 53,3 % | -0.03 R |
| 1d | 147 | 53,7 % | -0.02 R |
| 1h | 120 | 43,3 % | -0.13 R |
| 15m | 26 | 42,3 % | -0.04 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 287 | 57,1 % | -0.04 R |
| 4-12 h | 193 | 45,1 % | -0.06 R |
| 12-24 h | 110 | 44,5 % | -0.14 R |
| 1-2 días | 63 | 54,0 % | +0.14 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 276 | 53,6 % | +0.03 R |
| bollinger | 171 | 49,1 % | -0.11 R |
| estocastico | 71 | 63,4 % | -0.10 R |
| fibonacci | 50 | 44,0 % | -0.29 R |
| barrida | 37 | 48,6 % | +0.21 R |
| ruptura | 32 | 40,6 % | -0.09 R |
| supertrend | 19 | 31,6 % | +0.05 R |
| choch | 4 | 25,0 % | -1.06 R |
| bos | 1 | 100,0 % | -1.06 R |
| order_block | 1 | 100,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 207 | 55,6 % | +0.03 R |
| 00-04 h | 101 | 49,5 % | -0.06 R |
| 12-16 h | 95 | 49,5 % | +0.06 R |
| 20-24 h | 89 | 47,2 % | -0.23 R |
| 08-12 h | 86 | 53,5 % | +0.01 R |
| 16-20 h | 75 | 45,3 % | -0.21 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 277 | 49,5 % | -0.06 R |
| lateral (<20) | 244 | 55,7 % | -0.08 R |
| débil (20-25) | 132 | 46,2 % | +0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 367 | 49,6 % | -0.06 R |
| baja | 152 | 59,2 % | +0.09 R |
| alta | 134 | 46,3 % | -0.14 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 251 | 49,0 % | -0.04 R |
| sin tendencia | 209 | 50,7 % | -0.05 R |
| en contra | 193 | 54,4 % | -0.05 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 421 | 52,3 % | -0.05 R |
| en contra | 231 | 48,9 % | -0.04 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 379 | 51,5 % | -0.05 R |
| a favor | 274 | 50,7 % | -0.04 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger+estocastico | -15.17 % |
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 09/06 14:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -9.45 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**166 señales** del 28/10/2026 al 17/12/2026. Acierto (precio a favor al vencer): **53,0 %** · resultado medio con SL/TP tras costes: **-0.28 R** · no se distingue del azar todavía (z = 0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 110 | 51,8 % | -0.39 R |
| 52-55 % | 46 | 56,5 % | -0.02 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 17 | 47,1 % | -0.22 R |
| XRP/USDT | 16 | 37,5 % | -0.54 R |
| GBP/JPY | 12 | 50,0 % | -0.62 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 86 | 60,5 % | -0.17 R |
| 15m | 62 | 51,6 % | -0.32 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 119 | 53,8 % | -0.21 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 19 | 42,1 % | -0.39 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 24 | 58,3 % | -0.15 R |
| fibonacci | 16 | 62,5 % | -0.23 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 46 | 60,9 % | -0.12 R |
| 00-04 h | 40 | 67,5 % | -0.19 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 21 | 38,1 % | -0.37 R |
| 12-16 h | 18 | 50,0 % | -0.75 R |
| 16-20 h | 16 | 37,5 % | -0.43 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 68 | 50,0 % | -0.16 R |
| lateral (<20) | 61 | 57,4 % | -0.31 R |
| débil (20-25) | 37 | 51,4 % | -0.44 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 95 | 50,5 % | -0.41 R |
| alta | 40 | 52,5 % | -0.33 R |
| baja | 31 | 61,3 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 67 | 50,7 % | -0.36 R |
| sin tendencia | 54 | 57,4 % | -0.14 R |
| en contra | 45 | 51,1 % | -0.33 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 116 | 50,0 % | -0.34 R |
| en contra | 50 | 60,0 % | -0.15 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 114 | 49,1 % | -0.33 R |
| a favor | 52 | 61,5 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 09/12 17:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.94 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 17/12 07:15 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -0.83 % |
| 08/12 21:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.70 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 13/12 18:15 | XRP/USDT | 15m | VENDER | 150 min | barrida | -0.52 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**73 señales** del 28/10/2026 al 17/12/2026. Acierto (precio a favor al vencer): **41,1 %** · resultado medio con SL/TP tras costes: **-0.22 R** · no se distingue del azar todavía (z = -1.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 18,2 % en 33 | después 58,1 % en 31 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 19,4 % en 31 | después 60,0 % en 30 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 42 | 42,9 % | -0.16 R |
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
| EUR/JPY | 1 | 0,0 % | — |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 46 | 41,3 % | -0.20 R |
| 1h | 20 | 45,0 % | -0.38 R |
| 15m | 7 | 28,6 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 33 | 36,4 % | -0.30 R |
| 4-12 h | 21 | 47,6 % | -0.20 R |
| 12-24 h | 13 | 30,8 % | -0.57 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.15 R |
| estocastico | 26 | 42,3 % | -0.20 R |
| soportes | 14 | 28,6 % | -0.41 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 1 | 0,0 % | -1.12 R |
| ruptura | 1 | 0,0 % | — |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 15 | 46,7 % | +0.07 R |
| 12-16 h | 14 | 35,7 % | -0.47 R |
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 16-20 h | 12 | 41,7 % | -0.01 R |
| 00-04 h | 10 | 20,0 % | -1.06 R |
| 04-08 h | 9 | 44,4 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 47 | 36,2 % | -0.28 R |
| lateral (<20) | 16 | 68,8 % | +0.09 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.13 R |
| alta | 18 | 38,9 % | -0.51 R |
| baja | 6 | 66,7 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 36 | 22,2 % | -0.64 R |
| a favor | 19 | 63,2 % | +0.42 R |
| en contra | 18 | 55,6 % | -0.01 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 64 | 37,5 % | -0.40 R |
| en contra | 6 | 50,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 61 | 39,3 % | -0.32 R |
| a favor | 12 | 50,0 % | +0.30 R |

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
