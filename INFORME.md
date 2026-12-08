# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**652 señales** del 15/09/2025 al 07/12/2026. Acierto (precio a favor al vencer): **49,1 %** · resultado medio con SL/TP tras costes: **-0.22 R** · no se distingue del azar todavía (z = -0.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **baja** | acierta | 62,7 % en 83 | después 53,7 % en 54 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 481 | 47,8 % | -0.24 R |
| 52-55 % | 146 | 50,7 % | -0.07 R |
| 55-58 % | 25 | 64,0 % | -0.70 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 207 | 49,3 % | -0.24 R |
| EUR/GBP | 115 | 47,0 % | -0.12 R |
| GBP/JPY | 60 | 53,3 % | +0.03 R |
| SOL/USDT | 57 | 49,1 % | -0.18 R |
| BTC/USDT | 48 | 41,7 % | -0.47 R |
| Oro (XAU/USD) | 47 | 55,3 % | -0.74 R |
| USD/JPY | 40 | 55,0 % | -0.03 R |
| XRP/USDT | 30 | 50,0 % | -0.11 R |
| ETH/USDT | 22 | 36,4 % | -0.05 R |
| GBP/USD | 13 | 53,8 % | -0.53 R |
| USD/CHF | 8 | 62,5 % | -0.02 R |
| AUD/USD | 2 | 0,0 % | -1.17 R |
| USD/CAD | 2 | 50,0 % | -0.12 R |
| EUR/USD | 1 | 0,0 % | -1.20 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 261 | 47,9 % | -0.16 R |
| 5m | 176 | 45,5 % | -0.24 R |
| 15m | 147 | 53,1 % | -0.22 R |
| 4h | 68 | 54,4 % | -0.45 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 332 | 49,1 % | -0.23 R |
| 1-2 h | 194 | 48,5 % | -0.23 R |
| 30-59 min | 126 | 50,0 % | -0.19 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 249 | 49,0 % | -0.19 R |
| estocastico | 151 | 45,7 % | -0.21 R |
| soportes | 118 | 46,6 % | -0.57 R |
| fibonacci | 40 | 55,0 % | +0.05 R |
| velas | 37 | 56,8 % | -0.00 R |
| barrida | 28 | 64,3 % | +0.09 R |
| bos | 13 | 53,8 % | -0.32 R |
| divergencia | 12 | 41,7 % | -0.26 R |
| fvg | 9 | 44,4 % | +0.22 R |
| ruptura | 3 | 33,3 % | -0.48 R |
| rsi | 2 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 134 | 48,5 % | -0.27 R |
| 16-20 h | 123 | 48,8 % | -0.11 R |
| 08-12 h | 120 | 48,3 % | -0.21 R |
| 00-04 h | 98 | 54,1 % | -0.41 R |
| 04-08 h | 98 | 46,9 % | -0.14 R |
| 20-24 h | 79 | 48,1 % | -0.23 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 300 | 47,7 % | -0.27 R |
| lateral (<20) | 217 | 48,8 % | -0.27 R |
| débil (20-25) | 135 | 52,6 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 341 | 48,1 % | -0.19 R |
| alta | 174 | 43,1 % | -0.27 R |
| baja | 137 | 59,1 % | -0.26 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 276 | 50,7 % | -0.27 R |
| sin tendencia | 248 | 48,8 % | -0.18 R |
| en contra | 128 | 46,1 % | -0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 483 | 48,7 % | -0.21 R |
| en contra | 163 | 51,5 % | -0.27 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 469 | 49,3 % | -0.21 R |
| a favor | 183 | 48,6 % | -0.26 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 27/11 14:45 | BTC/USDT | 5m | COMPRAR | 75 min | soportes | -3.95 % |
| 03/12 06:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -3.19 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 03/12 14:20 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -3.02 % |
| 03/12 05:50 | ETH/USDT | 5m | COMPRAR | 100 min | estocastico | -2.59 % |
| 03/12 15:00 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -2.34 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 03/12 06:30 | BTC/USDT | 5m | COMPRAR | 100 min | estocastico | -1.70 % |
| 07/12 05:35 | BTC/USDT | 5m | VENDER | 100 min | estocastico | -1.70 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**840 señales** del 01/02/2021 al 04/12/2026. Acierto (precio a favor al vencer): **52,1 %** · resultado medio con SL/TP tras costes: **-0.06 R** · no se distingue del azar todavía (z = 1.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| franja = **16-20 h** | acierta | 70,0 % en 40 | después 55,4 % en 74 casos | ❔ no se repite |
| fuerza_adx = **débil (20-25)** | falla | 37,5 % en 88 | después 44,6 % en 92 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 515 | 52,4 % | -0.09 R |
| 52-55 % | 273 | 51,3 % | -0.00 R |
| 55-58 % | 50 | 54,0 % | +0.02 R |
| ≥58 % | 2 | 50,0 % | -0.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 170 | 56,5 % | +0.01 R |
| SOL/USDT | 143 | 58,0 % | +0.12 R |
| GBP/JPY | 124 | 51,6 % | -0.23 R |
| Oro (XAU/USD) | 123 | 51,2 % | +0.01 R |
| ETH/USDT | 114 | 47,4 % | -0.20 R |
| GBP/USD | 47 | 36,2 % | +0.12 R |
| AUD/USD | 44 | 54,5 % | +0.37 R |
| EUR/GBP | 44 | 59,1 % | -0.53 R |
| USD/CAD | 25 | 40,0 % | -0.39 R |
| EUR/JPY | 5 | 20,0 % | -1.11 R |
| XRP/USDT | 1 | 0,0 % | -1.04 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 485 | 52,8 % | -0.06 R |
| 1h | 165 | 51,5 % | -0.17 R |
| 1d | 146 | 51,4 % | +0.07 R |
| 15m | 44 | 50,0 % | -0.03 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 331 | 48,6 % | -0.13 R |
| 2-5 días | 274 | 54,7 % | -0.03 R |
| 12-24 h | 137 | 51,1 % | -0.16 R |
| 1-2 días | 98 | 58,2 % | +0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 406 | 52,2 % | -0.11 R |
| bollinger | 236 | 53,4 % | +0.01 R |
| estocastico | 91 | 62,6 % | +0.11 R |
| fibonacci | 29 | 44,8 % | -0.38 R |
| barrida | 27 | 40,7 % | +0.05 R |
| velas | 23 | 39,1 % | -0.46 R |
| supertrend | 22 | 31,8 % | +0.24 R |
| rsi | 9 | 55,6 % | +0.05 R |
| ruptura | 6 | 66,7 % | +0.30 R |
| order_block | 3 | 66,7 % | -0.36 R |
| choch | 2 | 50,0 % | -1.05 R |
| divergencia | 1 | 100,0 % | -1.22 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 231 | 51,5 % | -0.03 R |
| 00-04 h | 135 | 52,6 % | +0.07 R |
| 08-12 h | 124 | 46,8 % | -0.15 R |
| 20-24 h | 121 | 49,6 % | -0.09 R |
| 12-16 h | 115 | 53,0 % | -0.09 R |
| 16-20 h | 114 | 60,5 % | -0.08 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 338 | 52,4 % | -0.08 R |
| lateral (<20) | 322 | 58,1 % | -0.06 R |
| débil (20-25) | 180 | 41,1 % | -0.02 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 452 | 51,1 % | -0.09 R |
| baja | 219 | 55,3 % | +0.05 R |
| alta | 169 | 50,9 % | -0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 346 | 51,2 % | -0.13 R |
| sin tendencia | 265 | 51,7 % | +0.01 R |
| en contra | 229 | 54,1 % | -0.03 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 574 | 53,3 % | -0.04 R |
| en contra | 262 | 49,6 % | -0.09 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 551 | 52,8 % | -0.05 R |
| a favor | 289 | 50,9 % | -0.08 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 18/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -17.18 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 09/06 14:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -9.45 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |
| 04/02 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -7.83 % |
| 19/01 09:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -7.50 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**143 señales** del 28/10/2026 al 07/12/2026. Acierto (precio a favor al vencer): **53,8 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 94 | 53,2 % | -0.44 R |
| 52-55 % | 40 | 55,0 % | +0.01 R |
| 55-58 % | 9 | 55,6 % | -0.16 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 15 | 53,3 % | -0.10 R |
| XRP/USDT | 9 | 33,3 % | -0.83 R |
| EUR/GBP | 7 | 57,1 % | -0.29 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| GBP/JPY | 6 | 50,0 % | -0.86 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 79 | 59,5 % | -0.23 R |
| 15m | 49 | 53,1 % | -0.27 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 108 | 54,6 % | -0.21 R |
| 30-59 min | 23 | 52,2 % | -0.68 R |
| 2-4 h | 12 | 50,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 40 | 35,0 % | -0.52 R |
| soportes | 38 | 65,8 % | -0.22 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| barrida | 18 | 44,4 % | -0.27 R |
| rsi | 11 | 54,5 % | -0.53 R |
| fibonacci | 10 | 70,0 % | -0.15 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 39 | 59,0 % | -0.10 R |
| 00-04 h | 38 | 65,8 % | -0.28 R |
| 20-24 h | 21 | 42,9 % | -0.27 R |
| 04-08 h | 19 | 42,1 % | -0.37 R |
| 12-16 h | 14 | 50,0 % | -0.84 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 62 | 48,4 % | -0.13 R |
| lateral (<20) | 47 | 63,8 % | -0.40 R |
| débil (20-25) | 34 | 50,0 % | -0.45 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 81 | 53,1 % | -0.37 R |
| alta | 35 | 51,4 % | -0.39 R |
| baja | 27 | 59,3 % | +0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 52 | 53,8 % | -0.38 R |
| sin tendencia | 51 | 58,8 % | -0.20 R |
| en contra | 40 | 47,5 % | -0.31 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 100 | 49,0 % | -0.36 R |
| en contra | 43 | 65,1 % | -0.14 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 97 | 49,5 % | -0.35 R |
| a favor | 46 | 63,0 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 05/12 22:15 | XRP/USDT | 5m | VENDER | 50 min | bollinger | -0.52 % |
| 14/11 18:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi+bollinger | -0.51 % |
| 16/11 22:50 | XRP/USDT | 5m | VENDER | 50 min | estocastico | -0.43 % |
| 09/11 09:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi | -0.38 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**62 señales** del 28/10/2026 al 07/12/2026. Acierto (precio a favor al vencer): **45,2 %** · resultado medio con SL/TP tras costes: **-0.16 R** · no se distingue del azar todavía (z = -0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 34 | 47,1 % | -0.09 R |
| 52-55 % | 28 | 42,9 % | -0.23 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 20 | 50,0 % | -0.12 R |
| USD/CHF | 18 | 44,4 % | +0.24 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/JPY | 7 | 42,9 % | -0.56 R |
| EUR/GBP | 7 | 57,1 % | -0.49 R |
| GBP/USD | 2 | 100,0 % | +1.40 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 42 | 42,9 % | -0.18 R |
| 1h | 14 | 57,1 % | -0.23 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 30 | 40,0 % | -0.23 R |
| 4-12 h | 18 | 44,4 % | -0.32 R |
| 12-24 h | 8 | 50,0 % | -0.09 R |
| 1-2 días | 6 | 66,7 % | +0.76 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 29 | 44,8 % | -0.23 R |
| estocastico | 23 | 47,8 % | -0.09 R |
| soportes | 10 | 40,0 % | -0.23 R |
| barrida | 4 | 75,0 % | +0.19 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 12 | 33,3 % | -0.53 R |
| 08-12 h | 12 | 58,3 % | +0.25 R |
| 20-24 h | 12 | 58,3 % | +0.22 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 16-20 h | 9 | 44,4 % | +0.11 R |
| 04-08 h | 8 | 50,0 % | +0.26 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 40 | 42,5 % | -0.19 R |
| lateral (<20) | 13 | 69,2 % | +0.14 R |
| débil (20-25) | 9 | 22,2 % | -0.32 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 45 | 40,0 % | -0.07 R |
| alta | 13 | 46,2 % | -0.58 R |
| baja | 4 | 100,0 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| a favor | 15 | 66,7 % | +0.83 R |
| en contra | 14 | 71,4 % | +0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 54 | 40,7 % | -0.34 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 51 | 43,1 % | -0.24 R |
| a favor | 11 | 54,5 % | +0.24 R |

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
