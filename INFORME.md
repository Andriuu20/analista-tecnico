# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**601 señales** del 18/09/2025 al 05/12/2026. Acierto (precio a favor al vencer): **50,2 %** · resultado medio con SL/TP tras costes: **-0.19 R** · no se distingue del azar todavía (z = 0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **alta** | falla | 37,3 % en 75 | después 46,2 % en 106 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 401 | 51,1 % | -0.20 R |
| 52-55 % | 169 | 47,9 % | -0.16 R |
| 55-58 % | 22 | 54,5 % | -0.52 R |
| ≥58 % | 9 | 44,4 % | +0.17 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 136 | 49,3 % | -0.25 R |
| EUR/GBP | 116 | 46,6 % | -0.22 R |
| SOL/USDT | 95 | 48,4 % | -0.08 R |
| USD/JPY | 55 | 61,8 % | +0.05 R |
| GBP/JPY | 53 | 54,7 % | +0.02 R |
| Oro (XAU/USD) | 41 | 46,3 % | -0.86 R |
| ETH/USDT | 37 | 51,4 % | -0.18 R |
| BTC/USDT | 33 | 57,6 % | -0.04 R |
| XRP/USDT | 13 | 38,5 % | +0.05 R |
| GBP/USD | 11 | 54,5 % | -0.43 R |
| USD/CHF | 6 | 50,0 % | +0.17 R |
| AUD/USD | 4 | 25,0 % | -1.19 R |
| EUR/USD | 1 | 0,0 % | -1.20 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 231 | 45,5 % | -0.17 R |
| 15m | 155 | 53,5 % | -0.17 R |
| 5m | 139 | 51,1 % | -0.20 R |
| 4h | 76 | 56,6 % | -0.29 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 309 | 48,5 % | -0.21 R |
| 1-2 h | 191 | 52,4 % | -0.12 R |
| 30-59 min | 101 | 51,5 % | -0.28 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 244 | 47,1 % | -0.15 R |
| estocastico | 173 | 49,1 % | -0.27 R |
| velas | 52 | 59,6 % | +0.04 R |
| soportes | 43 | 58,1 % | -0.55 R |
| fibonacci | 36 | 61,1 % | +0.00 R |
| barrida | 23 | 47,8 % | -0.15 R |
| bos | 13 | 46,2 % | -0.63 R |
| fvg | 11 | 45,5 % | +0.15 R |
| divergencia | 6 | 33,3 % | +0.22 R |
| macd | 4 | 50,0 % | -1.09 R |
| rsi | 3 | 33,3 % | -1.12 R |
| ruptura | 1 | 0,0 % | -1.20 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 139 | 46,0 % | -0.23 R |
| 16-20 h | 118 | 50,0 % | -0.11 R |
| 08-12 h | 95 | 52,6 % | -0.11 R |
| 00-04 h | 85 | 57,6 % | -0.36 R |
| 04-08 h | 85 | 51,8 % | -0.09 R |
| 20-24 h | 79 | 45,6 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 268 | 47,8 % | -0.25 R |
| lateral (<20) | 208 | 51,0 % | -0.20 R |
| débil (20-25) | 125 | 54,4 % | -0.06 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 294 | 50,0 % | -0.18 R |
| alta | 181 | 42,5 % | -0.23 R |
| baja | 126 | 61,9 % | -0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 270 | 51,9 % | -0.28 R |
| sin tendencia | 226 | 49,6 % | -0.12 R |
| en contra | 105 | 47,6 % | -0.12 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 457 | 49,5 % | -0.17 R |
| en contra | 140 | 52,9 % | -0.27 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 420 | 51,0 % | -0.16 R |
| a favor | 181 | 48,6 % | -0.26 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 14:20 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -4.04 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 03/12 14:20 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -3.02 % |
| 03/12 15:00 | BTC/USDT | 5m | VENDER | 100 min | estocastico | -2.97 % |
| 03/12 06:30 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -2.70 % |
| 03/12 12:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -2.13 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**783 señales** del 01/02/2021 al 04/12/2026. Acierto (precio a favor al vencer): **50,2 %** · resultado medio con SL/TP tras costes: **-0.13 R** · no se distingue del azar todavía (z = 0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **débil (20-25)** | falla | 36,4 % en 88 | después 47,7 % en 88 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 471 | 50,1 % | -0.16 R |
| 52-55 % | 261 | 50,2 % | -0.09 R |
| 55-58 % | 49 | 51,0 % | -0.13 R |
| ≥58 % | 2 | 50,0 % | -0.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 141 | 56,7 % | +0.04 R |
| GBP/JPY | 134 | 50,7 % | -0.24 R |
| USD/CHF | 134 | 52,2 % | -0.13 R |
| Oro (XAU/USD) | 125 | 51,2 % | -0.00 R |
| ETH/USDT | 105 | 44,8 % | -0.33 R |
| EUR/GBP | 44 | 47,7 % | -0.56 R |
| AUD/USD | 37 | 48,6 % | +0.17 R |
| GBP/USD | 32 | 34,4 % | +0.13 R |
| USD/CAD | 27 | 44,4 % | -0.29 R |
| EUR/JPY | 2 | 50,0 % | -1.07 R |
| BTC/USDT | 1 | 0,0 % | -1.02 R |
| XRP/USDT | 1 | 100,0 % | -1.18 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 403 | 50,4 % | -0.13 R |
| 1h | 193 | 49,2 % | -0.27 R |
| 1d | 142 | 51,4 % | +0.06 R |
| 15m | 45 | 48,9 % | -0.17 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 290 | 48,6 % | -0.19 R |
| 2-5 días | 263 | 52,1 % | -0.08 R |
| 12-24 h | 137 | 46,7 % | -0.35 R |
| 1-2 días | 93 | 54,8 % | +0.22 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 360 | 48,9 % | -0.21 R |
| bollinger | 243 | 51,0 % | -0.05 R |
| estocastico | 83 | 62,7 % | +0.06 R |
| fibonacci | 31 | 45,2 % | -0.55 R |
| barrida | 26 | 38,5 % | +0.05 R |
| velas | 25 | 44,0 % | -0.34 R |
| supertrend | 11 | 27,3 % | +0.17 R |
| rsi | 9 | 55,6 % | +0.05 R |
| order_block | 5 | 60,0 % | +0.18 R |
| divergencia | 2 | 50,0 % | -1.16 R |
| ruptura | 2 | 50,0 % | -1.02 R |
| choch | 1 | 100,0 % | -1.09 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 218 | 50,5 % | -0.06 R |
| 00-04 h | 137 | 48,9 % | -0.06 R |
| 20-24 h | 115 | 48,7 % | -0.22 R |
| 08-12 h | 107 | 45,8 % | -0.27 R |
| 16-20 h | 104 | 55,8 % | -0.09 R |
| 12-16 h | 102 | 52,0 % | -0.18 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 328 | 50,3 % | -0.19 R |
| lateral (<20) | 279 | 55,2 % | -0.17 R |
| débil (20-25) | 176 | 42,0 % | +0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 425 | 48,5 % | -0.17 R |
| baja | 188 | 54,8 % | -0.02 R |
| alta | 170 | 49,4 % | -0.16 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 324 | 49,4 % | -0.17 R |
| sin tendencia | 249 | 48,2 % | -0.14 R |
| en contra | 210 | 53,8 % | -0.08 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 555 | 50,8 % | -0.11 R |
| en contra | 225 | 48,9 % | -0.20 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 514 | 50,4 % | -0.11 R |
| a favor | 269 | 49,8 % | -0.17 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 18/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -17.18 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |
| 04/02 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -7.83 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**136 señales** del 28/10/2026 al 05/12/2026. Acierto (precio a favor al vencer): **53,7 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 90 | 52,2 % | -0.48 R |
| 52-55 % | 38 | 55,3 % | +0.06 R |
| 55-58 % | 8 | 62,5 % | -0.03 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 32 | 43,8 % | -0.55 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 24 | 45,8 % | -0.37 R |
| USD/CHF | 14 | 50,0 % | -0.02 R |
| EUR/GBP | 7 | 57,1 % | -0.29 R |
| XRP/USDT | 7 | 42,9 % | -0.74 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| GBP/JPY | 5 | 40,0 % | -1.17 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 75 | 61,3 % | -0.24 R |
| 15m | 46 | 50,0 % | -0.28 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 103 | 54,4 % | -0.22 R |
| 30-59 min | 21 | 52,4 % | -0.74 R |
| 2-4 h | 12 | 50,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 38 | 34,2 % | -0.54 R |
| soportes | 38 | 65,8 % | -0.22 R |
| estocastico | 20 | 60,0 % | -0.28 R |
| barrida | 16 | 43,8 % | -0.16 R |
| rsi | 11 | 54,5 % | -0.53 R |
| fibonacci | 9 | 66,7 % | -0.12 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 00-04 h | 36 | 66,7 % | -0.31 R |
| 08-12 h | 36 | 55,6 % | -0.12 R |
| 20-24 h | 20 | 45,0 % | -0.22 R |
| 04-08 h | 19 | 42,1 % | -0.37 R |
| 12-16 h | 13 | 53,8 % | -0.94 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 61 | 47,5 % | -0.15 R |
| lateral (<20) | 43 | 62,8 % | -0.37 R |
| débil (20-25) | 32 | 53,1 % | -0.52 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 78 | 51,3 % | -0.40 R |
| alta | 34 | 52,9 % | -0.40 R |
| baja | 24 | 62,5 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 49 | 55,1 % | -0.33 R |
| sin tendencia | 48 | 58,3 % | -0.23 R |
| en contra | 39 | 46,2 % | -0.37 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 96 | 50,0 % | -0.38 R |
| en contra | 40 | 62,5 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 94 | 50,0 % | -0.36 R |
| a favor | 42 | 61,9 % | -0.19 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 14/11 18:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi+bollinger | -0.51 % |
| 16/11 22:50 | XRP/USDT | 5m | VENDER | 50 min | estocastico | -0.43 % |
| 09/11 09:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi | -0.38 % |
| 25/11 22:00 | BTC/USDT | 1h | VENDER | 120 min | bollinger | -0.37 % |
| 24/11 05:10 | BTC/USDT | 5m | VENDER | 100 min | estocastico | -0.36 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**58 señales** del 28/10/2026 al 04/12/2026. Acierto (precio a favor al vencer): **43,1 %** · resultado medio con SL/TP tras costes: **-0.19 R** · no se distingue del azar todavía (z = -1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 31 | 45,2 % | -0.12 R |
| 52-55 % | 27 | 40,7 % | -0.26 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 19 | 47,4 % | -0.07 R |
| USD/CHF | 18 | 44,4 % | +0.17 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| EUR/GBP | 7 | 57,1 % | -0.75 R |
| GBP/JPY | 4 | 25,0 % | -0.56 R |
| GBP/USD | 2 | 100,0 % | +1.40 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 41 | 41,5 % | -0.20 R |
| 1h | 11 | 54,5 % | -0.34 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 29 | 37,9 % | -0.26 R |
| 4-12 h | 18 | 44,4 % | -0.39 R |
| 1-2 días | 6 | 66,7 % | +0.76 R |
| 12-24 h | 5 | 40,0 % | -0.09 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 29 | 44,8 % | -0.26 R |
| estocastico | 22 | 45,5 % | -0.12 R |
| soportes | 7 | 28,6 % | -0.23 R |
| barrida | 4 | 75,0 % | +0.19 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 12 | 33,3 % | -0.53 R |
| 08-12 h | 11 | 63,6 % | +0.34 R |
| 20-24 h | 10 | 50,0 % | +0.22 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 16-20 h | 9 | 44,4 % | -0.06 R |
| 04-08 h | 7 | 42,9 % | +0.26 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 39 | 41,0 % | -0.23 R |
| lateral (<20) | 10 | 70,0 % | +0.28 R |
| débil (20-25) | 9 | 22,2 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 42 | 38,1 % | -0.09 R |
| alta | 12 | 41,7 % | -0.79 R |
| baja | 4 | 100,0 % | +0.56 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| en contra | 13 | 69,2 % | +0.32 R |
| a favor | 12 | 66,7 % | +0.76 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 51 | 37,3 % | -0.39 R |
| en contra | 4 | 75,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 48 | 39,6 % | -0.30 R |
| a favor | 10 | 60,0 % | +0.39 R |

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
