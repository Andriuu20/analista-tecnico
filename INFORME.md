# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**565 señales** del 02/10/2025 al 12/12/2026. Acierto (precio a favor al vencer): **51,7 %** · resultado medio con SL/TP tras costes: **-0.14 R** · no se distingue del azar todavía (z = 0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| tendencia_txt = **a favor** | acierta | 63,6 % en 121 | después 49,6 % en 115 casos | ❔ no se repite |
| zona_txt = **en contra** | acierta | 63,6 % en 66 | después 51,3 % en 115 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 351 | 53,0 % | -0.06 R |
| 52-55 % | 178 | 48,9 % | -0.22 R |
| 55-58 % | 29 | 55,2 % | -0.47 R |
| ≥58 % | 7 | 42,9 % | -0.67 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 116 | 52,6 % | -0.20 R |
| SOL/USDT | 113 | 48,7 % | -0.14 R |
| GBP/JPY | 106 | 52,8 % | -0.17 R |
| USD/JPY | 72 | 58,3 % | +0.06 R |
| EUR/GBP | 58 | 48,3 % | -0.17 R |
| USD/CHF | 43 | 48,8 % | -0.22 R |
| XRP/USDT | 32 | 43,8 % | +0.08 R |
| Oro (XAU/USD) | 15 | 53,3 % | -0.29 R |
| GBP/USD | 6 | 66,7 % | -1.21 R |
| BTC/USDT | 3 | 100,0 % | +1.93 R |
| AUD/USD | 1 | 0,0 % | -1.24 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 15m | 174 | 52,9 % | -0.19 R |
| 1h | 169 | 46,7 % | -0.16 R |
| 5m | 151 | 52,3 % | -0.15 R |
| 4h | 71 | 59,2 % | +0.05 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 241 | 50,6 % | -0.09 R |
| 1-2 h | 204 | 51,0 % | -0.15 R |
| 30-59 min | 120 | 55,0 % | -0.20 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 183 | 47,5 % | -0.17 R |
| barrida | 104 | 51,0 % | -0.18 R |
| soportes | 82 | 56,1 % | -0.28 R |
| fibonacci | 72 | 51,4 % | -0.09 R |
| velas | 69 | 59,4 % | +0.08 R |
| estocastico | 37 | 54,1 % | +0.03 R |
| bos | 12 | 50,0 % | -0.26 R |
| fvg | 6 | 50,0 % | -0.08 R |
| divergencia | 4 | 25,0 % | -0.58 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 126 | 52,4 % | +0.00 R |
| 12-16 h | 124 | 53,2 % | -0.16 R |
| 00-04 h | 91 | 48,4 % | -0.21 R |
| 04-08 h | 78 | 48,7 % | -0.13 R |
| 08-12 h | 75 | 57,3 % | -0.20 R |
| 20-24 h | 71 | 49,3 % | -0.20 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 227 | 50,7 % | -0.19 R |
| lateral (<20) | 222 | 52,7 % | -0.14 R |
| débil (20-25) | 116 | 51,7 % | -0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 293 | 49,8 % | -0.17 R |
| alta | 158 | 49,4 % | -0.11 R |
| baja | 114 | 59,6 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 236 | 56,8 % | -0.13 R |
| sin tendencia | 227 | 46,7 % | -0.12 R |
| en contra | 102 | 51,0 % | -0.19 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 377 | 49,6 % | -0.15 R |
| en contra | 181 | 55,8 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 340 | 50,9 % | -0.18 R |
| a favor | 225 | 52,9 % | -0.07 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 06/12 13:15 | XRP/USDT | 5m | VENDER | 50 min | barrida | -3.44 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 15/11 02:00 | SOL/USDT | 15m | COMPRAR | 30 min | barrida | -2.33 % |
| 05/12 05:25 | XRP/USDT | 5m | VENDER | 50 min | barrida | -2.20 % |
| 08/12 18:10 | SOL/USDT | 5m | VENDER | 50 min | barrida | -2.16 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 10/12 01:25 | SOL/USDT | 5m | COMPRAR | 50 min | barrida | -1.36 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**711 señales** del 01/02/2021 al 11/12/2026. Acierto (precio a favor al vencer): **50,4 %** · resultado medio con SL/TP tras costes: **-0.06 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| plazo = **2-5 días** | acierta | 58,4 % en 149 | después 52,3 % en 130 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 432 | 50,9 % | -0.09 R |
| 52-55 % | 235 | 48,9 % | -0.02 R |
| 55-58 % | 41 | 53,7 % | +0.16 R |
| ≥58 % | 3 | 33,3 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 125 | 55,2 % | +0.08 R |
| USD/CHF | 125 | 56,0 % | -0.11 R |
| Oro (XAU/USD) | 122 | 54,9 % | +0.05 R |
| ETH/USDT | 96 | 44,8 % | -0.19 R |
| GBP/JPY | 74 | 44,6 % | -0.25 R |
| EUR/GBP | 57 | 54,4 % | +0.07 R |
| GBP/USD | 47 | 40,4 % | +0.03 R |
| AUD/USD | 34 | 47,1 % | +0.16 R |
| EUR/JPY | 12 | 25,0 % | -0.76 R |
| USD/CAD | 10 | 40,0 % | +0.14 R |
| BTC/USDT | 8 | 37,5 % | -0.97 R |
| USD/JPY | 1 | 0,0 % | -1.08 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 447 | 51,0 % | -0.07 R |
| 1d | 142 | 53,5 % | +0.05 R |
| 1h | 114 | 45,6 % | -0.07 R |
| 15m | 8 | 25,0 % | -0.63 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 279 | 55,6 % | -0.02 R |
| 4-12 h | 253 | 45,8 % | -0.19 R |
| 12-24 h | 112 | 47,3 % | -0.06 R |
| 1-2 días | 67 | 50,7 % | +0.30 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 360 | 52,5 % | -0.06 R |
| bollinger | 178 | 49,4 % | -0.03 R |
| estocastico | 69 | 62,3 % | -0.00 R |
| fibonacci | 39 | 41,0 % | -0.34 R |
| barrida | 34 | 47,1 % | +0.20 R |
| supertrend | 20 | 30,0 % | -0.03 R |
| ruptura | 14 | 35,7 % | -0.22 R |
| choch | 4 | 25,0 % | -1.06 R |
| medias | 1 | 0,0 % | -1.08 R |
| order_block | 1 | 100,0 % | -1.02 R |
| velas | 1 | 0,0 % | -1.13 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 211 | 50,2 % | -0.07 R |
| 00-04 h | 115 | 53,0 % | -0.00 R |
| 12-16 h | 111 | 48,6 % | -0.11 R |
| 08-12 h | 97 | 53,6 % | -0.01 R |
| 20-24 h | 96 | 45,8 % | +0.01 R |
| 16-20 h | 81 | 50,6 % | -0.17 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 293 | 50,2 % | -0.04 R |
| lateral (<20) | 267 | 55,1 % | -0.08 R |
| débil (20-25) | 151 | 42,4 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 380 | 48,7 % | -0.14 R |
| baja | 178 | 55,6 % | +0.10 R |
| alta | 153 | 48,4 % | -0.03 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 299 | 47,8 % | -0.07 R |
| sin tendencia | 211 | 51,2 % | -0.03 R |
| en contra | 201 | 53,2 % | -0.06 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 469 | 52,2 % | -0.01 R |
| en contra | 241 | 46,9 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 437 | 51,0 % | -0.01 R |
| a favor | 274 | 49,3 % | -0.13 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**153 señales** del 28/10/2026 al 12/12/2026. Acierto (precio a favor al vencer): **52,9 %** · resultado medio con SL/TP tras costes: **-0.27 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 100 | 52,0 % | -0.42 R |
| 52-55 % | 43 | 55,8 % | +0.06 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 16 | 50,0 % | -0.16 R |
| XRP/USDT | 13 | 38,5 % | -0.49 R |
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
| 15m | 53 | 54,7 % | -0.27 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 113 | 54,9 % | -0.19 R |
| 30-59 min | 24 | 50,0 % | -0.63 R |
| 2-4 h | 16 | 43,8 % | -0.33 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| barrida | 22 | 45,5 % | -0.26 R |
| estocastico | 22 | 59,1 % | -0.15 R |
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
| 08-12 h | 42 | 59,5 % | -0.08 R |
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
| débil (20-25) | 36 | 50,0 % | -0.47 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 85 | 50,6 % | -0.39 R |
| alta | 39 | 51,3 % | -0.31 R |
| baja | 29 | 62,1 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 60 | 51,7 % | -0.34 R |
| sin tendencia | 52 | 57,7 % | -0.18 R |
| en contra | 41 | 48,8 % | -0.29 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 107 | 48,6 % | -0.33 R |
| en contra | 46 | 63,0 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 104 | 48,1 % | -0.34 R |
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
**68 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **44,1 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = -1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 16,1 % en 31 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 38 | 47,4 % | -0.11 R |
| 52-55 % | 30 | 40,0 % | -0.25 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 20 | 50,0 % | -0.16 R |
| USD/CHF | 20 | 40,0 % | +0.31 R |
| GBP/JPY | 9 | 44,4 % | -0.62 R |
| EUR/GBP | 8 | 62,5 % | -0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 45 | 42,2 % | -0.16 R |
| 1h | 17 | 52,9 % | -0.33 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 32 | 37,5 % | -0.25 R |
| 4-12 h | 20 | 50,0 % | -0.26 R |
| 12-24 h | 10 | 40,0 % | -0.42 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.19 R |
| estocastico | 25 | 44,0 % | -0.13 R |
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
| 04-08 h | 9 | 44,4 % | +0.10 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 43 | 39,5 % | -0.19 R |
| lateral (<20) | 15 | 73,3 % | +0.03 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 47 | 40,4 % | -0.11 R |
| alta | 16 | 43,8 % | -0.46 R |
| baja | 5 | 80,0 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| a favor | 19 | 63,2 % | +0.40 R |
| en contra | 16 | 62,5 % | +0.13 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 60 | 40,0 % | -0.36 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 57 | 42,1 % | -0.28 R |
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
