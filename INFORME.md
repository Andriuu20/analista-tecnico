# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**662 señales** del 02/10/2025 al 11/12/2026. Acierto (precio a favor al vencer): **51,4 %** · resultado medio con SL/TP tras costes: **-0.13 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **lateral (<20)** | acierta | 60,5 % en 119 | después 50,8 % en 120 casos | ❔ no se repite |
| tendencia_txt = **a favor** | acierta | 58,9 % en 141 | después 47,7 % en 132 casos | ❔ no se repite |
| zona_txt = **en contra** | acierta | 62,3 % en 69 | después 50,0 % en 124 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 421 | 52,5 % | -0.13 R |
| 52-55 % | 199 | 49,7 % | -0.06 R |
| 55-58 % | 36 | 47,2 % | -0.56 R |
| ≥58 % | 6 | 50,0 % | -0.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 179 | 53,1 % | -0.05 R |
| EUR/JPY | 102 | 52,9 % | -0.21 R |
| SOL/USDT | 100 | 50,0 % | -0.12 R |
| GBP/JPY | 89 | 52,8 % | -0.17 R |
| USD/JPY | 71 | 59,2 % | +0.02 R |
| USD/CHF | 65 | 41,5 % | -0.21 R |
| XRP/USDT | 15 | 40,0 % | -0.21 R |
| Oro (XAU/USD) | 15 | 53,3 % | -0.29 R |
| GBP/USD | 12 | 58,3 % | -0.16 R |
| BTC/USDT | 11 | 36,4 % | -0.70 R |
| ETH/USDT | 2 | 0,0 % | -1.05 R |
| AUD/USD | 1 | 0,0 % | -1.24 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 298 | 51,7 % | -0.07 R |
| 5m | 169 | 49,1 % | -0.25 R |
| 15m | 125 | 48,8 % | -0.22 R |
| 4h | 70 | 60,0 % | +0.01 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 380 | 52,9 % | -0.06 R |
| 1-2 h | 214 | 49,5 % | -0.19 R |
| 30-59 min | 68 | 48,5 % | -0.39 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 257 | 51,8 % | -0.06 R |
| estocastico | 118 | 46,6 % | -0.19 R |
| soportes | 82 | 57,3 % | -0.23 R |
| velas | 68 | 60,3 % | +0.04 R |
| fibonacci | 65 | 44,6 % | -0.28 R |
| barrida | 59 | 54,2 % | -0.21 R |
| bos | 12 | 50,0 % | -0.26 R |
| divergencia | 10 | 40,0 % | +0.31 R |
| fvg | 5 | 20,0 % | -0.47 R |
| rsi | 2 | 0,0 % | -1.05 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 155 | 52,3 % | -0.17 R |
| 16-20 h | 152 | 53,9 % | +0.06 R |
| 08-12 h | 98 | 48,0 % | -0.29 R |
| 04-08 h | 91 | 50,5 % | -0.08 R |
| 20-24 h | 87 | 44,8 % | -0.24 R |
| 00-04 h | 79 | 57,0 % | -0.20 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 283 | 48,8 % | -0.21 R |
| lateral (<20) | 239 | 55,6 % | -0.12 R |
| débil (20-25) | 140 | 49,3 % | -0.02 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 348 | 50,3 % | -0.16 R |
| alta | 195 | 48,7 % | -0.14 R |
| baja | 119 | 58,8 % | -0.06 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 275 | 49,5 % | -0.09 R |
| a favor | 273 | 53,5 % | -0.14 R |
| en contra | 114 | 50,9 % | -0.23 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 461 | 50,3 % | -0.09 R |
| en contra | 193 | 54,4 % | -0.23 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 425 | 51,8 % | -0.11 R |
| a favor | 237 | 50,6 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 14:20 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -4.04 % |
| 03/12 06:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -3.19 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 03/12 10:25 | ETH/USDT | 5m | COMPRAR | 75 min | rsi | -2.20 % |
| 03/12 12:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -2.13 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 29/11 12:40 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -1.93 % |
| 29/11 20:50 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -1.92 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**739 señales** del 01/02/2021 al 11/12/2026. Acierto (precio a favor al vencer): **50,2 %** · resultado medio con SL/TP tras costes: **-0.04 R** · no se distingue del azar todavía (z = 0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **Oro (XAU/USD)** | acierta | 60,2 % en 98 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 445 | 51,2 % | -0.05 R |
| 52-55 % | 249 | 49,0 % | +0.00 R |
| 55-58 % | 42 | 45,2 % | -0.05 R |
| ≥58 % | 3 | 66,7 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 137 | 54,0 % | +0.01 R |
| USD/CHF | 125 | 56,8 % | -0.09 R |
| Oro (XAU/USD) | 122 | 54,9 % | +0.05 R |
| ETH/USDT | 97 | 43,3 % | -0.08 R |
| GBP/JPY | 87 | 47,1 % | -0.14 R |
| EUR/GBP | 58 | 53,4 % | +0.07 R |
| GBP/USD | 47 | 40,4 % | +0.03 R |
| AUD/USD | 34 | 47,1 % | +0.16 R |
| USD/CAD | 13 | 46,2 % | +0.15 R |
| EUR/JPY | 13 | 23,1 % | -0.86 R |
| BTC/USDT | 5 | 20,0 % | -0.93 R |
| USD/JPY | 1 | 0,0 % | -1.08 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 454 | 50,4 % | -0.05 R |
| 1d | 142 | 53,5 % | +0.05 R |
| 1h | 132 | 47,0 % | -0.05 R |
| 15m | 11 | 36,4 % | -0.50 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 274 | 55,5 % | -0.00 R |
| 4-12 h | 249 | 44,6 % | -0.17 R |
| 12-24 h | 126 | 50,0 % | -0.01 R |
| 1-2 días | 90 | 50,0 % | +0.20 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 368 | 53,0 % | -0.03 R |
| bollinger | 190 | 47,4 % | +0.00 R |
| estocastico | 71 | 62,0 % | -0.05 R |
| fibonacci | 43 | 39,5 % | -0.45 R |
| barrida | 33 | 48,5 % | +0.24 R |
| supertrend | 20 | 30,0 % | -0.03 R |
| ruptura | 14 | 35,7 % | -0.29 R |
| choch | 5 | 20,0 % | -1.07 R |
| order_block | 3 | 66,7 % | +0.31 R |
| velas | 3 | 66,7 % | +0.17 R |
| medias | 1 | 0,0 % | -1.08 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 216 | 50,0 % | -0.05 R |
| 00-04 h | 119 | 52,1 % | +0.00 R |
| 12-16 h | 114 | 47,4 % | -0.09 R |
| 08-12 h | 106 | 55,7 % | +0.08 R |
| 20-24 h | 97 | 44,3 % | -0.02 R |
| 16-20 h | 87 | 51,7 % | -0.14 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 308 | 51,0 % | -0.03 R |
| lateral (<20) | 273 | 54,2 % | -0.05 R |
| débil (20-25) | 158 | 41,8 % | -0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 395 | 49,4 % | -0.10 R |
| baja | 188 | 52,7 % | +0.08 R |
| alta | 156 | 49,4 % | -0.01 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 307 | 47,9 % | -0.03 R |
| sin tendencia | 225 | 49,8 % | -0.02 R |
| en contra | 207 | 54,1 % | -0.06 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 488 | 51,8 % | +0.00 R |
| en contra | 251 | 47,0 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 452 | 50,9 % | +0.02 R |
| a favor | 287 | 49,1 % | -0.12 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 18/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -17.18 % |
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**152 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **52,6 %** · resultado medio con SL/TP tras costes: **-0.27 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 99 | 51,5 % | -0.41 R |
| 52-55 % | 43 | 55,8 % | +0.06 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 16 | 50,0 % | -0.16 R |
| XRP/USDT | 12 | 33,3 % | -0.43 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| GBP/JPY | 7 | 57,1 % | -0.67 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 82 | 58,5 % | -0.19 R |
| 15m | 52 | 53,8 % | -0.25 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 113 | 54,9 % | -0.19 R |
| 30-59 min | 24 | 50,0 % | -0.63 R |
| 2-4 h | 15 | 40,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| barrida | 21 | 42,9 % | -0.22 R |
| fibonacci | 11 | 72,7 % | -0.09 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 41 | 58,5 % | -0.06 R |
| 00-04 h | 39 | 66,7 % | -0.26 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 20 | 40,0 % | -0.37 R |
| 12-16 h | 14 | 50,0 % | -0.84 R |
| 16-20 h | 13 | 38,5 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 63 | 49,2 % | -0.11 R |
| lateral (<20) | 54 | 59,3 % | -0.33 R |
| débil (20-25) | 35 | 48,6 % | -0.45 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 85 | 50,6 % | -0.39 R |
| alta | 39 | 51,3 % | -0.31 R |
| baja | 28 | 60,7 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 59 | 50,8 % | -0.33 R |
| sin tendencia | 52 | 57,7 % | -0.18 R |
| en contra | 41 | 48,8 % | -0.29 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 106 | 48,1 % | -0.33 R |
| en contra | 46 | 63,0 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 103 | 47,6 % | -0.34 R |
| a favor | 49 | 63,3 % | -0.12 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 09/12 17:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.94 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 08/12 21:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.70 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 05/12 22:15 | XRP/USDT | 5m | VENDER | 50 min | bollinger | -0.52 % |
| 14/11 18:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi+bollinger | -0.51 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**68 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **44,1 %** · resultado medio con SL/TP tras costes: **-0.16 R** · no se distingue del azar todavía (z = -1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 16,1 % en 31 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 38 | 47,4 % | -0.11 R |
| 52-55 % | 30 | 40,0 % | -0.23 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 20 | 50,0 % | -0.12 R |
| USD/CHF | 20 | 40,0 % | +0.31 R |
| GBP/JPY | 9 | 44,4 % | -0.62 R |
| EUR/GBP | 8 | 62,5 % | -0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 45 | 42,2 % | -0.14 R |
| 1h | 17 | 52,9 % | -0.33 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 32 | 37,5 % | -0.23 R |
| 4-12 h | 20 | 50,0 % | -0.26 R |
| 12-24 h | 10 | 40,0 % | -0.42 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.19 R |
| estocastico | 25 | 44,0 % | -0.09 R |
| soportes | 11 | 36,4 % | -0.24 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 13 | 38,5 % | -0.53 R |
| 08-12 h | 13 | 53,8 % | +0.35 R |
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 16-20 h | 11 | 45,5 % | -0.01 R |
| 04-08 h | 9 | 44,4 % | +0.26 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 43 | 39,5 % | -0.17 R |
| lateral (<20) | 15 | 73,3 % | +0.03 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 47 | 40,4 % | -0.11 R |
| alta | 16 | 43,8 % | -0.41 R |
| baja | 5 | 80,0 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| a favor | 19 | 63,2 % | +0.40 R |
| en contra | 16 | 62,5 % | +0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 60 | 40,0 % | -0.35 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 57 | 42,1 % | -0.26 R |
| a favor | 11 | 54,5 % | +0.30 R |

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
