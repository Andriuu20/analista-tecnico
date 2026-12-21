# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**504 señales** del 21/11/2025 al 21/12/2026. Acierto (precio a favor al vencer): **47,2 %** · resultado medio con SL/TP tras costes: **-0.16 R** · no se distingue del azar todavía (z = -1.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 272 | 47,1 % | -0.20 R |
| 52-55 % | 186 | 46,8 % | -0.17 R |
| 55-58 % | 36 | 52,8 % | +0.28 R |
| ≥58 % | 10 | 40,0 % | -0.44 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 152 | 51,3 % | +0.03 R |
| GBP/JPY | 82 | 48,8 % | -0.23 R |
| EUR/JPY | 70 | 41,4 % | -0.35 R |
| SOL/USDT | 64 | 53,1 % | -0.25 R |
| Oro (XAU/USD) | 36 | 41,7 % | -0.46 R |
| XRP/USDT | 32 | 40,6 % | -0.14 R |
| ETH/USDT | 31 | 45,2 % | +0.32 R |
| GBP/USD | 14 | 21,4 % | -0.29 R |
| USD/JPY | 10 | 50,0 % | +0.16 R |
| USD/CHF | 7 | 42,9 % | -1.03 R |
| AUD/USD | 3 | 33,3 % | -1.24 R |
| BTC/USDT | 3 | 100,0 % | -1.14 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 280 | 48,6 % | -0.06 R |
| 15m | 158 | 46,2 % | -0.15 R |
| 5m | 56 | 39,3 % | -0.68 R |
| 4h | 10 | 70,0 % | -0.28 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 314 | 48,4 % | -0.10 R |
| 1-2 h | 165 | 46,1 % | -0.19 R |
| 30-59 min | 25 | 40,0 % | -0.71 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 247 | 51,4 % | -0.12 R |
| fibonacci | 92 | 48,9 % | +0.00 R |
| estocastico | 61 | 41,0 % | -0.28 R |
| barrida | 27 | 37,0 % | -0.08 R |
| soportes | 26 | 42,3 % | -0.71 R |
| fvg | 22 | 31,8 % | -0.48 R |
| divergencia | 14 | 35,7 % | +0.19 R |
| bos | 13 | 30,8 % | -0.58 R |
| ruptura | 6 | 66,7 % | -0.92 R |
| velas | 6 | 50,0 % | -0.03 R |
| medias | 1 | 0,0 % | +0.94 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 116 | 44,8 % | -0.22 R |
| 16-20 h | 115 | 50,4 % | -0.11 R |
| 08-12 h | 86 | 43,0 % | -0.17 R |
| 20-24 h | 66 | 56,1 % | +0.10 R |
| 04-08 h | 63 | 46,0 % | -0.03 R |
| 00-04 h | 58 | 43,1 % | -0.55 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 244 | 47,5 % | -0.23 R |
| lateral (<20) | 154 | 48,7 % | -0.12 R |
| débil (20-25) | 106 | 44,3 % | -0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 296 | 44,3 % | -0.18 R |
| alta | 123 | 46,3 % | -0.16 R |
| baja | 85 | 58,8 % | -0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 206 | 48,1 % | -0.16 R |
| sin tendencia | 202 | 45,5 % | -0.15 R |
| en contra | 96 | 49,0 % | -0.16 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 362 | 48,6 % | -0.14 R |
| en contra | 139 | 43,9 % | -0.21 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 333 | 49,5 % | -0.13 R |
| a favor | 171 | 42,7 % | -0.22 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 06/12 12:00 | XRP/USDT | 15m | VENDER | 150 min | barrida | -2.28 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 16/12 14:45 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -1.83 % |
| 21/11 12:15 | ETH/USDT | 15m | VENDER | 75 min | fibonacci | -1.61 % |
| 05/12 05:30 | XRP/USDT | 15m | VENDER | 150 min | barrida | -1.61 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 12/11 13:45 | XRP/USDT | 15m | COMPRAR | 150 min | estocastico | -1.57 % |
| 15/11 21:00 | XRP/USDT | 15m | VENDER | 150 min | estocastico | -1.50 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**705 señales** del 08/01/2021 al 18/12/2026. Acierto (precio a favor al vencer): **50,4 %** · resultado medio con SL/TP tras costes: **-0.04 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| franja = **00-04 h** | falla | 35,0 % en 60 | después 47,2 % en 53 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 433 | 51,0 % | -0.02 R |
| 52-55 % | 235 | 47,7 % | -0.11 R |
| 55-58 % | 37 | 59,5 % | +0.11 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| Oro (XAU/USD) | 127 | 53,5 % | -0.06 R |
| SOL/USDT | 112 | 58,0 % | +0.03 R |
| GBP/JPY | 109 | 49,5 % | -0.19 R |
| USD/CHF | 109 | 56,0 % | +0.10 R |
| ETH/USDT | 66 | 43,9 % | -0.24 R |
| USD/JPY | 56 | 48,2 % | -0.09 R |
| GBP/USD | 41 | 36,6 % | +0.03 R |
| AUD/USD | 30 | 33,3 % | -0.09 R |
| EUR/GBP | 21 | 47,6 % | +0.22 R |
| BTC/USDT | 16 | 62,5 % | +0.39 R |
| EUR/JPY | 16 | 25,0 % | -0.64 R |
| USD/CAD | 2 | 100,0 % | +2.86 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 394 | 51,0 % | +0.01 R |
| 1h | 148 | 47,3 % | -0.12 R |
| 1d | 144 | 50,7 % | -0.06 R |
| 15m | 19 | 57,9 % | -0.32 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 278 | 55,4 % | -0.00 R |
| 4-12 h | 215 | 46,5 % | -0.06 R |
| 12-24 h | 173 | 48,0 % | -0.08 R |
| 1-2 días | 39 | 46,2 % | -0.07 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 333 | 51,4 % | -0.04 R |
| bollinger | 146 | 52,7 % | +0.04 R |
| estocastico | 69 | 62,3 % | -0.01 R |
| fibonacci | 42 | 38,1 % | -0.50 R |
| velas | 36 | 41,7 % | +0.01 R |
| barrida | 35 | 48,6 % | +0.15 R |
| ruptura | 15 | 33,3 % | -0.28 R |
| rsi | 14 | 64,3 % | -0.49 R |
| supertrend | 11 | 18,2 % | +0.42 R |
| bos | 6 | 50,0 % | +0.29 R |
| fvg | 5 | 40,0 % | +0.18 R |
| choch | 1 | 0,0 % | -1.01 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 208 | 49,5 % | -0.06 R |
| 00-04 h | 113 | 40,7 % | -0.18 R |
| 12-16 h | 103 | 49,5 % | -0.06 R |
| 20-24 h | 103 | 50,5 % | +0.03 R |
| 08-12 h | 94 | 60,6 % | +0.11 R |
| 16-20 h | 84 | 54,8 % | -0.02 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 307 | 50,5 % | -0.05 R |
| lateral (<20) | 256 | 53,1 % | -0.02 R |
| débil (20-25) | 142 | 45,1 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 373 | 50,7 % | -0.04 R |
| baja | 179 | 53,6 % | +0.10 R |
| alta | 153 | 45,8 % | -0.21 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 278 | 50,7 % | +0.00 R |
| sin tendencia | 243 | 49,8 % | -0.06 R |
| en contra | 184 | 50,5 % | -0.08 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 453 | 53,6 % | -0.03 R |
| en contra | 244 | 45,1 % | -0.07 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 414 | 52,2 % | +0.00 R |
| a favor | 291 | 47,8 % | -0.10 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 20/08 14:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -7.25 % |
| 17/12 21:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -6.75 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**176 señales** del 28/10/2026 al 21/12/2026. Acierto (precio a favor al vencer): **52,8 %** · resultado medio con SL/TP tras costes: **-0.26 R** · no se distingue del azar todavía (z = 0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 119 | 51,3 % | -0.38 R |
| 52-55 % | 47 | 57,4 % | +0.02 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 27 | 48,1 % | -0.17 R |
| XRP/USDT | 20 | 30,0 % | -0.47 R |
| USD/CHF | 18 | 50,0 % | -0.17 R |
| GBP/JPY | 14 | 50,0 % | -0.48 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| Oro (XAU/USD) | 7 | 57,1 % | +0.10 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 88 | 61,4 % | -0.14 R |
| 15m | 68 | 48,5 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 123 | 54,5 % | -0.18 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 25 | 40,0 % | -0.42 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 43 | 37,2 % | -0.43 R |
| soportes | 43 | 62,8 % | -0.26 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 18 | 61,1 % | -0.17 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| ruptura | 3 | 66,7 % | +0.17 R |
| velas | 2 | 100,0 % | +1.23 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 50 | 60,0 % | -0.12 R |
| 00-04 h | 42 | 66,7 % | -0.21 R |
| 20-24 h | 25 | 40,0 % | -0.25 R |
| 04-08 h | 22 | 40,9 % | -0.43 R |
| 12-16 h | 20 | 45,0 % | -0.54 R |
| 16-20 h | 17 | 41,2 % | -0.28 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 75 | 49,3 % | -0.11 R |
| lateral (<20) | 64 | 57,8 % | -0.34 R |
| débil (20-25) | 37 | 51,4 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 104 | 50,0 % | -0.39 R |
| alta | 41 | 53,7 % | -0.28 R |
| baja | 31 | 61,3 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 71 | 53,5 % | -0.34 R |
| sin tendencia | 59 | 54,2 % | -0.11 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 121 | 49,6 % | -0.34 R |
| en contra | 53 | 62,3 % | -0.14 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 120 | 47,5 % | -0.33 R |
| a favor | 56 | 64,3 % | -0.11 R |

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
**80 señales** del 28/10/2026 al 19/12/2026. Acierto (precio a favor al vencer): **43,8 %** · resultado medio con SL/TP tras costes: **-0.27 R** · no se distingue del azar todavía (z = -1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| temporalidad = **4h** | falla | 28,1 % en 32 | pocos casos en la segunda mitad | ⏳ faltan datos |
| fuerza_adx = **fuerte (≥25)** | falla | 30,0 % en 30 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 17,6 % en 34 | después 62,2 % en 37 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 23,5 % en 34 | después 62,5 % en 32 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 47 | 46,8 % | -0.23 R |
| 52-55 % | 33 | 39,4 % | -0.33 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 22 | 50,0 % | -0.16 R |
| USD/CHF | 21 | 38,1 % | +0.12 R |
| GBP/JPY | 14 | 35,7 % | -0.74 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| XRP/USDT | 2 | 50,0 % | -1.06 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 49 | 42,9 % | -0.21 R |
| 1h | 22 | 45,5 % | -0.38 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 34 | 35,3 % | -0.32 R |
| 4-12 h | 23 | 52,2 % | -0.32 R |
| 12-24 h | 16 | 37,5 % | -0.57 R |
| 1-2 días | 7 | 71,4 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 32 | 50,0 % | -0.15 R |
| estocastico | 28 | 42,9 % | -0.23 R |
| soportes | 16 | 31,2 % | -0.41 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 19 | 47,4 % | -0.54 R |
| 08-12 h | 15 | 46,7 % | +0.07 R |
| 20-24 h | 14 | 50,0 % | -0.01 R |
| 16-20 h | 13 | 46,2 % | -0.10 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |
| 04-08 h | 9 | 44,4 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 52 | 40,4 % | -0.33 R |
| lateral (<20) | 16 | 68,8 % | +0.02 R |
| débil (20-25) | 12 | 25,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.14 R |
| alta | 22 | 45,5 % | -0.56 R |
| baja | 9 | 66,7 % | -0.28 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 38 | 26,3 % | -0.66 R |
| a favor | 24 | 62,5 % | +0.42 R |
| en contra | 18 | 55,6 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 71 | 40,8 % | -0.43 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 66 | 42,4 % | -0.36 R |
| a favor | 14 | 50,0 % | +0.18 R |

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
| 12/11 13:00 | ETH/USDT | 4h | COMPRAR | 720 min | barrida | -3.71 % |
| 29/10 15:00 | XRP/USDT | 1h | COMPRAR | 1200 min | estocastico | -3.36 % |
