# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**672 señales** del 21/06/2025 al 27/12/2026. Acierto (precio a favor al vencer): **49,0 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = -0.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| franja = **20-24 h** | acierta | 71,1 % en 38 | después 48,8 % en 41 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 414 | 48,8 % | -0.21 R |
| 52-55 % | 224 | 50,4 % | -0.16 R |
| 55-58 % | 34 | 41,2 % | +0.05 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 145 | 51,7 % | -0.26 R |
| EUR/GBP | 135 | 48,1 % | -0.02 R |
| GBP/JPY | 101 | 51,5 % | -0.12 R |
| USD/CHF | 77 | 55,8 % | -0.04 R |
| EUR/JPY | 62 | 37,1 % | -0.37 R |
| USD/CAD | 44 | 50,0 % | -0.46 R |
| SOL/USDT | 42 | 40,5 % | -0.16 R |
| ETH/USDT | 29 | 51,7 % | -0.21 R |
| XRP/USDT | 16 | 37,5 % | -0.86 R |
| Oro (XAU/USD) | 11 | 45,5 % | +0.00 R |
| USD/JPY | 8 | 75,0 % | +0.21 R |
| EUR/USD | 1 | 0,0 % | -1.17 R |
| GBP/USD | 1 | 0,0 % | +2.86 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 357 | 46,8 % | -0.14 R |
| 15m | 211 | 46,9 % | -0.29 R |
| 5m | 85 | 57,6 % | -0.07 R |
| 4h | 19 | 73,7 % | -0.21 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 437 | 47,6 % | -0.22 R |
| 1-2 h | 203 | 52,7 % | -0.09 R |
| 30-59 min | 32 | 43,8 % | -0.24 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 335 | 47,5 % | -0.18 R |
| soportes | 115 | 53,9 % | -0.21 R |
| fibonacci | 107 | 53,3 % | -0.10 R |
| estocastico | 74 | 47,3 % | -0.32 R |
| fvg | 22 | 45,5 % | -0.15 R |
| barrida | 10 | 20,0 % | -0.35 R |
| velas | 8 | 75,0 % | +0.21 R |
| bos | 7 | 28,6 % | +0.10 R |
| rsi | 3 | 0,0 % | -1.11 R |
| divergencia | 1 | 0,0 % | +2.86 R |
| ruptura | 1 | 0,0 % | -1.17 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 154 | 43,5 % | -0.24 R |
| 16-20 h | 145 | 49,0 % | -0.18 R |
| 08-12 h | 117 | 44,4 % | -0.25 R |
| 04-08 h | 95 | 52,6 % | -0.06 R |
| 00-04 h | 82 | 51,2 % | -0.16 R |
| 20-24 h | 79 | 59,5 % | -0.14 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 307 | 45,3 % | -0.20 R |
| lateral (<20) | 231 | 52,4 % | -0.24 R |
| débil (20-25) | 134 | 51,5 % | -0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 380 | 47,6 % | -0.18 R |
| alta | 162 | 45,7 % | -0.24 R |
| baja | 130 | 56,9 % | -0.11 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 306 | 51,3 % | -0.17 R |
| sin tendencia | 247 | 47,8 % | -0.20 R |
| en contra | 119 | 45,4 % | -0.16 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 483 | 48,7 % | -0.18 R |
| en contra | 184 | 49,5 % | -0.19 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 458 | 49,1 % | -0.21 R |
| a favor | 214 | 48,6 % | -0.13 R |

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
| 09/12 07:30 | BTC/USDT | 15m | VENDER | 150 min | estocastico | -2.02 % |
| 09/12 14:30 | BTC/USDT | 15m | VENDER | 150 min | estocastico | -1.94 % |
| 07/12 07:45 | XRP/USDT | 15m | VENDER | 225 min | rsi | -1.84 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**779 señales** del 08/01/2021 al 26/12/2026. Acierto (precio a favor al vencer): **49,9 %** · resultado medio con SL/TP tras costes: **-0.10 R** · no se distingue del azar todavía (z = -0.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| dia = **lun** | falla | 37,3 % en 67 | después 47,5 % en 80 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 474 | 48,9 % | -0.11 R |
| 52-55 % | 276 | 52,2 % | -0.08 R |
| 55-58 % | 29 | 44,8 % | +0.05 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 143 | 51,0 % | -0.08 R |
| Oro (XAU/USD) | 128 | 56,2 % | +0.02 R |
| GBP/JPY | 125 | 48,0 % | -0.19 R |
| SOL/USDT | 111 | 54,1 % | -0.08 R |
| ETH/USDT | 69 | 42,0 % | -0.29 R |
| EUR/JPY | 63 | 42,9 % | -0.22 R |
| USD/JPY | 56 | 50,0 % | +0.09 R |
| AUD/USD | 30 | 36,7 % | -0.03 R |
| BTC/USDT | 29 | 58,6 % | -0.15 R |
| GBP/USD | 16 | 50,0 % | +0.12 R |
| EUR/GBP | 8 | 37,5 % | -0.07 R |
| XRP/USDT | 1 | 100,0 % | — |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 433 | 49,7 % | -0.10 R |
| 1d | 145 | 53,8 % | +0.01 R |
| 1h | 133 | 47,4 % | -0.21 R |
| 15m | 68 | 48,5 % | -0.07 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 304 | 55,3 % | -0.03 R |
| 4-12 h | 275 | 45,8 % | -0.09 R |
| 12-24 h | 165 | 49,1 % | -0.25 R |
| 1-2 días | 35 | 40,0 % | -0.04 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 371 | 49,9 % | -0.11 R |
| bollinger | 155 | 51,6 % | -0.07 R |
| estocastico | 85 | 58,8 % | -0.03 R |
| ruptura | 64 | 46,9 % | -0.10 R |
| velas | 42 | 45,2 % | +0.05 R |
| fibonacci | 28 | 35,7 % | -0.45 R |
| barrida | 16 | 50,0 % | +0.12 R |
| medias | 6 | 66,7 % | -0.51 R |
| rsi | 6 | 16,7 % | -0.85 R |
| bos | 5 | 40,0 % | +0.55 R |
| order_block | 4 | 50,0 % | -1.04 R |
| choch | 3 | 33,3 % | -1.08 R |
| supertrend | 3 | 100,0 % | +0.97 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 219 | 49,8 % | -0.11 R |
| 20-24 h | 121 | 43,0 % | -0.22 R |
| 00-04 h | 118 | 45,8 % | -0.14 R |
| 12-16 h | 113 | 54,0 % | +0.00 R |
| 08-12 h | 104 | 60,6 % | +0.06 R |
| 16-20 h | 104 | 48,1 % | -0.13 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 327 | 49,2 % | -0.09 R |
| lateral (<20) | 277 | 54,5 % | -0.10 R |
| débil (20-25) | 175 | 44,0 % | -0.11 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 429 | 50,8 % | -0.09 R |
| baja | 192 | 51,6 % | +0.00 R |
| alta | 158 | 45,6 % | -0.23 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 312 | 47,8 % | -0.03 R |
| sin tendencia | 264 | 53,0 % | -0.08 R |
| en contra | 203 | 49,3 % | -0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 462 | 51,7 % | -0.08 R |
| en contra | 310 | 47,7 % | -0.11 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 443 | 52,6 % | -0.06 R |
| a favor | 336 | 46,4 % | -0.14 R |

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
**188 señales** del 28/10/2026 al 28/12/2026. Acierto (precio a favor al vencer): **53,7 %** · resultado medio con SL/TP tras costes: **-0.21 R** · no se distingue del azar todavía (z = 1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 124 | 51,6 % | -0.35 R |
| 52-55 % | 51 | 56,9 % | +0.05 R |
| 55-58 % | 13 | 61,5 % | +0.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 37 | 54,1 % | -0.01 R |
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
| 5m | 98 | 63,3 % | -0.05 R |
| 15m | 70 | 47,1 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 133 | 56,4 % | -0.11 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 27 | 37,0 % | -0.45 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.34 R |
| soportes | 43 | 62,8 % | -0.28 R |
| estocastico | 30 | 46,7 % | -0.18 R |
| barrida | 28 | 50,0 % | -0.26 R |
| fibonacci | 24 | 70,8 % | +0.15 R |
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
| 00-04 h | 48 | 66,7 % | -0.08 R |
| 20-24 h | 26 | 42,3 % | -0.21 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 83 | 49,4 % | -0.07 R |
| lateral (<20) | 67 | 59,7 % | -0.29 R |
| débil (20-25) | 38 | 52,6 % | -0.37 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 111 | 51,4 % | -0.37 R |
| alta | 45 | 53,3 % | -0.17 R |
| baja | 32 | 62,5 % | +0.26 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 78 | 55,1 % | -0.27 R |
| sin tendencia | 64 | 54,7 % | -0.05 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 127 | 49,6 % | -0.28 R |
| en contra | 59 | 64,4 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 124 | 46,8 % | -0.31 R |
| a favor | 64 | 67,2 % | -0.02 R |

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
**95 señales** del 28/10/2026 al 25/12/2026. Acierto (precio a favor al vencer): **43,2 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = -1.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| temporalidad = **4h** | falla | 33,3 % en 36 | pocos casos en la segunda mitad | ⏳ faltan datos |
| volatilidad = **normal** | falla | 28,6 % en 35 | pocos casos en la segunda mitad | ⏳ faltan datos |
| tendencia_txt = **sin tendencia** | falla | 20,0 % en 30 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 20,5 % en 39 | después 57,4 % en 47 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 28,2 % en 39 | después 57,9 % en 38 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 57 | 42,1 % | -0.21 R |
| 52-55 % | 38 | 44,7 % | -0.39 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 26 | 53,8 % | -0.28 R |
| USD/CHF | 24 | 37,5 % | +0.12 R |
| GBP/JPY | 19 | 31,6 % | -0.53 R |
| EUR/GBP | 9 | 55,6 % | -0.16 R |
| ETH/USDT | 8 | 12,5 % | -1.02 R |
| XRP/USDT | 3 | 66,7 % | -1.04 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 59 | 45,8 % | -0.26 R |
| 1h | 27 | 37,0 % | -0.36 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 42 | 40,5 % | -0.36 R |
| 4-12 h | 25 | 52,0 % | -0.27 R |
| 12-24 h | 20 | 30,0 % | -0.54 R |
| 1-2 días | 8 | 62,5 % | +0.61 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 36 | 47,2 % | -0.15 R |
| estocastico | 35 | 48,6 % | -0.31 R |
| soportes | 20 | 25,0 % | -0.38 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 21 | 47,6 % | -0.52 R |
| 16-20 h | 19 | 52,6 % | -0.16 R |
| 08-12 h | 17 | 41,2 % | +0.07 R |
| 20-24 h | 16 | 50,0 % | -0.09 R |
| 00-04 h | 12 | 16,7 % | -1.08 R |
| 04-08 h | 10 | 40,0 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 57 | 43,9 % | -0.34 R |
| lateral (<20) | 19 | 57,9 % | +0.08 R |
| débil (20-25) | 19 | 26,3 % | -0.54 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 56 | 37,5 % | -0.12 R |
| alta | 25 | 44,0 % | -0.52 R |
| baja | 14 | 64,3 % | -0.58 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 39 | 25,6 % | -0.66 R |
| a favor | 36 | 52,8 % | +0.17 R |
| en contra | 20 | 60,0 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 86 | 40,7 % | -0.43 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 77 | 42,9 % | -0.38 R |
| a favor | 18 | 44,4 % | +0.15 R |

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
