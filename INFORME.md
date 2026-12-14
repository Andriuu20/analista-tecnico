# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**643 señales** del 02/10/2025 al 13/12/2026. Acierto (precio a favor al vencer): **53,5 %** · resultado medio con SL/TP tras costes: **-0.11 R** · no se distingue del azar todavía (z = 1.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| dia = **jue** | acierta | 62,9 % en 70 | después 52,6 % en 76 casos | ❔ no se repite |
| fuerza_adx = **lateral (<20)** | acierta | 62,2 % en 119 | después 54,0 % en 124 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 372 | 54,6 % | -0.13 R |
| 52-55 % | 222 | 51,8 % | -0.05 R |
| 55-58 % | 41 | 53,7 % | -0.24 R |
| ≥58 % | 8 | 50,0 % | -0.41 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 180 | 53,3 % | -0.06 R |
| EUR/JPY | 116 | 52,6 % | -0.20 R |
| GBP/JPY | 106 | 52,8 % | -0.17 R |
| SOL/USDT | 79 | 55,7 % | -0.06 R |
| USD/JPY | 72 | 58,3 % | +0.06 R |
| USD/CHF | 43 | 48,8 % | -0.22 R |
| XRP/USDT | 25 | 48,0 % | +0.12 R |
| Oro (XAU/USD) | 15 | 53,3 % | -0.29 R |
| GBP/USD | 6 | 66,7 % | -1.21 R |
| USD/CAD | 1 | 0,0 % | -1.10 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 280 | 51,8 % | -0.07 R |
| 15m | 153 | 53,6 % | -0.20 R |
| 5m | 139 | 54,0 % | -0.18 R |
| 4h | 71 | 59,2 % | +0.05 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 359 | 53,8 % | -0.05 R |
| 1-2 h | 181 | 51,4 % | -0.19 R |
| 30-59 min | 103 | 56,3 % | -0.18 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 242 | 52,1 % | -0.10 R |
| barrida | 91 | 56,0 % | -0.11 R |
| estocastico | 83 | 53,0 % | -0.06 R |
| soportes | 81 | 54,3 % | -0.30 R |
| fibonacci | 69 | 49,3 % | -0.18 R |
| velas | 69 | 59,4 % | +0.08 R |
| bos | 12 | 50,0 % | -0.26 R |
| fvg | 5 | 60,0 % | +0.15 R |
| divergencia | 4 | 25,0 % | -0.58 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 157 | 56,1 % | -0.09 R |
| 16-20 h | 150 | 52,7 % | +0.07 R |
| 08-12 h | 89 | 53,9 % | -0.24 R |
| 00-04 h | 87 | 51,7 % | -0.30 R |
| 04-08 h | 84 | 54,8 % | -0.09 R |
| 20-24 h | 76 | 50,0 % | -0.17 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 265 | 51,3 % | -0.14 R |
| lateral (<20) | 243 | 58,0 % | -0.11 R |
| débil (20-25) | 135 | 49,6 % | -0.07 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 334 | 52,1 % | -0.16 R |
| alta | 176 | 52,8 % | -0.04 R |
| baja | 133 | 57,9 % | -0.07 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 278 | 50,7 % | -0.06 R |
| a favor | 268 | 55,6 % | -0.16 R |
| en contra | 97 | 55,7 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 445 | 53,0 % | -0.08 R |
| en contra | 189 | 55,0 % | -0.18 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 407 | 53,3 % | -0.11 R |
| a favor | 236 | 53,8 % | -0.11 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 08/12 18:10 | SOL/USDT | 5m | VENDER | 50 min | barrida | -2.16 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 10/12 01:25 | SOL/USDT | 5m | COMPRAR | 50 min | barrida | -1.36 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 08/08 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.29 % |
| 30/11 00:20 | XRP/USDT | 5m | VENDER | 75 min | soportes | -1.25 % |
| 15/09 17:00 | SOL/USDT | 1h | COMPRAR | 180 min | bollinger | -1.17 % |
| 25/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -1.11 % |
| 24/08 15:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.10 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**696 señales** del 22/01/2021 al 11/12/2026. Acierto (precio a favor al vencer): **50,1 %** · resultado medio con SL/TP tras costes: **-0.04 R** · no se distingue del azar todavía (z = 0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 416 | 51,4 % | -0.07 R |
| 52-55 % | 235 | 47,2 % | -0.01 R |
| 55-58 % | 42 | 54,8 % | +0.13 R |
| ≥58 % | 3 | 33,3 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 136 | 54,4 % | -0.12 R |
| SOL/USDT | 123 | 54,5 % | +0.07 R |
| Oro (XAU/USD) | 119 | 54,6 % | +0.08 R |
| GBP/JPY | 74 | 44,6 % | -0.25 R |
| ETH/USDT | 72 | 45,8 % | -0.12 R |
| EUR/GBP | 57 | 54,4 % | +0.07 R |
| GBP/USD | 47 | 40,4 % | +0.03 R |
| AUD/USD | 34 | 47,1 % | +0.16 R |
| EUR/JPY | 14 | 21,4 % | -0.81 R |
| BTC/USDT | 10 | 40,0 % | -0.53 R |
| USD/CAD | 10 | 40,0 % | +0.14 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 422 | 51,4 % | -0.05 R |
| 1d | 141 | 53,2 % | +0.08 R |
| 1h | 125 | 44,0 % | -0.11 R |
| 15m | 8 | 25,0 % | -0.63 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 287 | 55,1 % | +0.01 R |
| 4-12 h | 229 | 45,9 % | -0.18 R |
| 12-24 h | 119 | 46,2 % | -0.05 R |
| 1-2 días | 61 | 50,8 % | +0.28 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 338 | 52,7 % | -0.02 R |
| bollinger | 180 | 49,4 % | -0.01 R |
| estocastico | 73 | 61,6 % | +0.03 R |
| fibonacci | 38 | 39,5 % | -0.42 R |
| barrida | 34 | 47,1 % | +0.20 R |
| supertrend | 19 | 31,6 % | +0.02 R |
| ruptura | 14 | 35,7 % | -0.22 R |
| choch | 6 | 16,7 % | -1.08 R |
| velas | 3 | 0,0 % | -1.07 R |
| order_block | 1 | 100,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 202 | 50,5 % | -0.02 R |
| 00-04 h | 115 | 52,2 % | -0.00 R |
| 12-16 h | 108 | 50,0 % | -0.08 R |
| 20-24 h | 96 | 45,8 % | -0.02 R |
| 08-12 h | 93 | 52,7 % | -0.03 R |
| 16-20 h | 82 | 48,8 % | -0.13 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 276 | 50,4 % | +0.01 R |
| lateral (<20) | 272 | 54,0 % | -0.09 R |
| débil (20-25) | 148 | 42,6 % | -0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 377 | 48,3 % | -0.13 R |
| baja | 175 | 55,4 % | +0.11 R |
| alta | 144 | 48,6 % | +0.02 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 285 | 48,1 % | -0.10 R |
| sin tendencia | 219 | 48,9 % | -0.02 R |
| en contra | 192 | 54,7 % | +0.02 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 460 | 52,2 % | +0.01 R |
| en contra | 234 | 46,2 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 426 | 51,6 % | +0.01 R |
| a favor | 270 | 47,8 % | -0.13 R |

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
**156 señales** del 28/10/2026 al 14/12/2026. Acierto (precio a favor al vencer): **52,6 %** · resultado medio con SL/TP tras costes: **-0.28 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 101 | 51,5 % | -0.43 R |
| 52-55 % | 45 | 55,6 % | +0.06 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 17 | 47,1 % | -0.16 R |
| XRP/USDT | 14 | 35,7 % | -0.54 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| GBP/JPY | 7 | 57,1 % | -0.67 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| SOL/USDT | 5 | 60,0 % | -0.54 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 83 | 59,0 % | -0.19 R |
| 15m | 55 | 52,7 % | -0.29 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 114 | 54,4 % | -0.19 R |
| 30-59 min | 25 | 52,0 % | -0.63 R |
| 2-4 h | 17 | 41,2 % | -0.39 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| barrida | 25 | 44,0 % | -0.30 R |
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
| 08-12 h | 44 | 59,1 % | -0.08 R |
| 00-04 h | 39 | 66,7 % | -0.26 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 20 | 40,0 % | -0.37 R |
| 12-16 h | 14 | 50,0 % | -0.84 R |
| 16-20 h | 14 | 35,7 % | -0.32 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 64 | 50,0 % | -0.11 R |
| lateral (<20) | 56 | 57,1 % | -0.34 R |
| débil (20-25) | 36 | 50,0 % | -0.47 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 86 | 50,0 % | -0.40 R |
| alta | 40 | 52,5 % | -0.31 R |
| baja | 30 | 60,0 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 60 | 51,7 % | -0.34 R |
| sin tendencia | 53 | 56,6 % | -0.20 R |
| en contra | 43 | 48,8 % | -0.29 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 110 | 48,2 % | -0.34 R |
| en contra | 46 | 63,0 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 106 | 48,1 % | -0.34 R |
| a favor | 50 | 62,0 % | -0.14 R |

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
**72 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **41,7 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = -1.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 18,2 % en 33 | después 58,1 % en 31 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 19,4 % en 31 | después 60,0 % en 30 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 41 | 43,9 % | -0.11 R |
| 52-55 % | 31 | 38,7 % | -0.25 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 21 | 38,1 % | +0.31 R |
| SOL/USDT | 20 | 50,0 % | -0.16 R |
| GBP/JPY | 12 | 33,3 % | -0.62 R |
| EUR/GBP | 8 | 62,5 % | -0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 46 | 41,3 % | -0.16 R |
| 1h | 20 | 45,0 % | -0.33 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 33 | 36,4 % | -0.25 R |
| 4-12 h | 20 | 50,0 % | -0.26 R |
| 12-24 h | 13 | 30,8 % | -0.42 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.19 R |
| estocastico | 26 | 42,3 % | -0.13 R |
| soportes | 14 | 28,6 % | -0.24 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 15 | 46,7 % | +0.35 R |
| 12-16 h | 14 | 35,7 % | -0.53 R |
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 16-20 h | 12 | 41,7 % | -0.01 R |
| 04-08 h | 9 | 44,4 % | +0.10 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 46 | 37,0 % | -0.19 R |
| lateral (<20) | 16 | 68,8 % | +0.03 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.11 R |
| alta | 18 | 38,9 % | -0.46 R |
| baja | 5 | 80,0 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 36 | 22,2 % | -0.60 R |
| a favor | 19 | 63,2 % | +0.40 R |
| en contra | 17 | 58,8 % | +0.13 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 64 | 37,5 % | -0.36 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 61 | 39,3 % | -0.28 R |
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
