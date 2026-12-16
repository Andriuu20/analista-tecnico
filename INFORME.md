# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**564 señales** del 11/12/2025 al 15/12/2026. Acierto (precio a favor al vencer): **48,6 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = -0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **baja** | acierta | 63,3 % en 60 | después 58,3 % en 36 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 326 | 49,7 % | -0.18 R |
| 52-55 % | 205 | 46,3 % | -0.18 R |
| 55-58 % | 23 | 52,2 % | -0.18 R |
| ≥58 % | 10 | 50,0 % | -0.45 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 123 | 47,2 % | -0.22 R |
| EUR/GBP | 118 | 51,7 % | -0.04 R |
| EUR/JPY | 86 | 50,0 % | -0.15 R |
| SOL/USDT | 80 | 48,8 % | -0.29 R |
| XRP/USDT | 67 | 43,3 % | -0.11 R |
| USD/CHF | 32 | 56,2 % | -0.06 R |
| USD/JPY | 27 | 59,3 % | -0.37 R |
| GBP/USD | 14 | 35,7 % | -0.31 R |
| AUD/USD | 6 | 16,7 % | -1.21 R |
| Oro (XAU/USD) | 5 | 40,0 % | -1.04 R |
| BTC/USDT | 4 | 25,0 % | -0.13 R |
| USD/CAD | 2 | 50,0 % | +0.87 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 238 | 47,9 % | -0.06 R |
| 5m | 154 | 50,6 % | -0.29 R |
| 15m | 147 | 44,9 % | -0.24 R |
| 4h | 25 | 64,0 % | -0.39 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 297 | 47,8 % | -0.14 R |
| 1-2 h | 195 | 49,2 % | -0.13 R |
| 30-59 min | 72 | 50,0 % | -0.53 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 193 | 47,2 % | -0.14 R |
| barrida | 99 | 51,5 % | -0.25 R |
| soportes | 83 | 53,0 % | -0.18 R |
| estocastico | 81 | 48,1 % | -0.19 R |
| fibonacci | 50 | 50,0 % | -0.11 R |
| velas | 42 | 52,4 % | -0.35 R |
| divergencia | 16 | 25,0 % | +0.02 R |
| fvg | 6 | 16,7 % | +0.04 R |
| bos | 4 | 25,0 % | -1.04 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 127 | 53,5 % | +0.09 R |
| 12-16 h | 118 | 50,8 % | -0.26 R |
| 08-12 h | 98 | 40,8 % | -0.33 R |
| 20-24 h | 81 | 53,1 % | -0.04 R |
| 00-04 h | 72 | 47,2 % | -0.36 R |
| 04-08 h | 68 | 42,6 % | -0.33 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 251 | 46,2 % | -0.29 R |
| lateral (<20) | 199 | 50,8 % | -0.15 R |
| débil (20-25) | 114 | 50,0 % | +0.01 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 298 | 45,3 % | -0.25 R |
| alta | 170 | 47,1 % | -0.14 R |
| baja | 96 | 61,5 % | -0.04 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 228 | 48,2 % | -0.24 R |
| sin tendencia | 222 | 47,3 % | -0.14 R |
| en contra | 114 | 51,8 % | -0.15 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 417 | 49,6 % | -0.14 R |
| en contra | 143 | 46,2 % | -0.28 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 356 | 48,6 % | -0.21 R |
| a favor | 208 | 48,6 % | -0.13 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 14/11 21:45 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -2.92 % |
| 06/12 12:00 | XRP/USDT | 15m | VENDER | 150 min | barrida | -2.28 % |
| 14/12 23:10 | SOL/USDT | 5m | COMPRAR | 50 min | barrida | -2.09 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 27/11 14:00 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -2.00 % |
| 15/12 17:50 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.69 % |
| 24/11 09:00 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -1.63 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**684 señales** del 21/12/2020 al 15/12/2026. Acierto (precio a favor al vencer): **51,3 %** · resultado medio con SL/TP tras costes: **-0.04 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 392 | 52,6 % | -0.04 R |
| 52-55 % | 248 | 50,0 % | -0.06 R |
| 55-58 % | 42 | 50,0 % | +0.03 R |
| ≥58 % | 2 | 0,0 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 129 | 55,0 % | +0.04 R |
| Oro (XAU/USD) | 125 | 53,6 % | -0.04 R |
| GBP/JPY | 83 | 51,8 % | -0.10 R |
| ETH/USDT | 77 | 49,4 % | -0.17 R |
| USD/CHF | 73 | 54,8 % | -0.05 R |
| EUR/GBP | 55 | 56,4 % | +0.01 R |
| GBP/USD | 48 | 39,6 % | -0.03 R |
| AUD/USD | 36 | 38,9 % | -0.25 R |
| EUR/JPY | 35 | 45,7 % | -0.20 R |
| BTC/USDT | 17 | 52,9 % | +0.33 R |
| USD/CAD | 6 | 50,0 % | +0.99 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 378 | 52,1 % | -0.03 R |
| 1d | 145 | 52,4 % | -0.05 R |
| 1h | 136 | 49,3 % | -0.09 R |
| 15m | 25 | 44,0 % | -0.04 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 291 | 56,4 % | -0.05 R |
| 4-12 h | 188 | 45,7 % | -0.01 R |
| 12-24 h | 138 | 50,0 % | -0.18 R |
| 1-2 días | 67 | 47,8 % | +0.15 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 306 | 54,2 % | -0.03 R |
| bollinger | 177 | 49,7 % | +0.02 R |
| estocastico | 72 | 62,5 % | -0.08 R |
| fibonacci | 49 | 42,9 % | -0.36 R |
| barrida | 34 | 47,1 % | +0.13 R |
| ruptura | 30 | 43,3 % | -0.06 R |
| supertrend | 19 | 31,6 % | +0.05 R |
| choch | 4 | 25,0 % | -1.06 R |
| order_block | 1 | 100,0 % | -1.02 R |
| rsi | 1 | 0,0 % | -1.11 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 208 | 54,3 % | -0.05 R |
| 00-04 h | 114 | 50,9 % | -0.06 R |
| 12-16 h | 100 | 52,0 % | +0.05 R |
| 20-24 h | 99 | 45,5 % | -0.13 R |
| 08-12 h | 91 | 53,8 % | +0.03 R |
| 16-20 h | 72 | 47,2 % | -0.11 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 279 | 50,2 % | +0.01 R |
| lateral (<20) | 254 | 56,3 % | -0.10 R |
| débil (20-25) | 151 | 45,0 % | -0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 382 | 49,0 % | -0.09 R |
| baja | 163 | 60,7 % | +0.10 R |
| alta | 139 | 46,8 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 257 | 49,0 % | -0.09 R |
| sin tendencia | 231 | 50,6 % | -0.02 R |
| en contra | 196 | 55,1 % | -0.02 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 442 | 52,3 % | -0.04 R |
| en contra | 242 | 49,6 % | -0.05 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 407 | 52,6 % | -0.02 R |
| a favor | 277 | 49,5 % | -0.08 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 29/01 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -10.84 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**161 señales** del 28/10/2026 al 16/12/2026. Acierto (precio a favor al vencer): **52,8 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 105 | 51,4 % | -0.42 R |
| 52-55 % | 46 | 56,5 % | -0.02 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 17 | 47,1 % | -0.22 R |
| XRP/USDT | 14 | 35,7 % | -0.54 R |
| GBP/JPY | 10 | 50,0 % | -0.51 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 7 | 71,4 % | -0.76 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 85 | 60,0 % | -0.22 R |
| 15m | 58 | 51,7 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 117 | 53,8 % | -0.20 R |
| 30-59 min | 27 | 55,6 % | -0.67 R |
| 2-4 h | 17 | 41,2 % | -0.39 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| barrida | 27 | 48,1 % | -0.40 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| fibonacci | 14 | 64,3 % | -0.10 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 45 | 60,0 % | -0.13 R |
| 00-04 h | 39 | 66,7 % | -0.26 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 20 | 40,0 % | -0.37 R |
| 12-16 h | 18 | 50,0 % | -0.75 R |
| 16-20 h | 14 | 35,7 % | -0.32 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 64 | 50,0 % | -0.13 R |
| lateral (<20) | 60 | 56,7 % | -0.36 R |
| débil (20-25) | 37 | 51,4 % | -0.47 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 91 | 50,5 % | -0.40 R |
| alta | 40 | 52,5 % | -0.33 R |
| baja | 30 | 60,0 % | +0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 64 | 51,6 % | -0.35 R |
| sin tendencia | 53 | 56,6 % | -0.20 R |
| en contra | 44 | 50,0 % | -0.33 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 112 | 49,1 % | -0.36 R |
| en contra | 49 | 61,2 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 110 | 48,2 % | -0.35 R |
| a favor | 51 | 62,7 % | -0.17 R |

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
| 13/12 18:15 | XRP/USDT | 15m | VENDER | 150 min | barrida | -0.52 % |
| 05/12 22:15 | XRP/USDT | 5m | VENDER | 50 min | bollinger | -0.52 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**72 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **41,7 %** · resultado medio con SL/TP tras costes: **-0.21 R** · no se distingue del azar todavía (z = -1.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 18,2 % en 33 | después 58,1 % en 31 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 19,4 % en 31 | después 60,0 % en 30 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 41 | 43,9 % | -0.16 R |
| 52-55 % | 31 | 38,7 % | -0.28 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 21 | 38,1 % | +0.24 R |
| SOL/USDT | 20 | 50,0 % | -0.16 R |
| GBP/JPY | 12 | 33,3 % | -0.74 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 46 | 41,3 % | -0.18 R |
| 1h | 20 | 45,0 % | -0.38 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 33 | 36,4 % | -0.28 R |
| 4-12 h | 20 | 50,0 % | -0.20 R |
| 12-24 h | 13 | 30,8 % | -0.57 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.15 R |
| estocastico | 26 | 42,3 % | -0.16 R |
| soportes | 14 | 28,6 % | -0.41 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 15 | 46,7 % | +0.07 R |
| 12-16 h | 14 | 35,7 % | -0.47 R |
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 16-20 h | 12 | 41,7 % | -0.01 R |
| 04-08 h | 9 | 44,4 % | +0.10 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 46 | 37,0 % | -0.26 R |
| lateral (<20) | 16 | 68,8 % | +0.09 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.13 R |
| alta | 18 | 38,9 % | -0.48 R |
| baja | 5 | 80,0 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 36 | 22,2 % | -0.64 R |
| a favor | 19 | 63,2 % | +0.42 R |
| en contra | 17 | 58,8 % | +0.05 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 64 | 37,5 % | -0.39 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 61 | 39,3 % | -0.31 R |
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
