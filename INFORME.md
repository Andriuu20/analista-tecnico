# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**655 señales** del 21/06/2025 al 29/12/2026. Acierto (precio a favor al vencer): **50,1 %** · resultado medio con SL/TP tras costes: **-0.11 R** · no se distingue del azar todavía (z = 0.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 379 | 51,2 % | -0.08 R |
| 52-55 % | 243 | 50,2 % | -0.12 R |
| 55-58 % | 33 | 36,4 % | -0.39 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 215 | 54,9 % | -0.19 R |
| EUR/GBP | 140 | 48,6 % | -0.06 R |
| GBP/JPY | 99 | 46,5 % | -0.10 R |
| USD/CHF | 70 | 45,7 % | -0.07 R |
| SOL/USDT | 42 | 47,6 % | -0.01 R |
| ETH/USDT | 35 | 45,7 % | -0.13 R |
| EUR/JPY | 31 | 45,2 % | -0.31 R |
| USD/JPY | 14 | 64,3 % | +0.42 R |
| USD/CAD | 5 | 60,0 % | -0.65 R |
| Oro (XAU/USD) | 2 | 100,0 % | — |
| GBP/USD | 2 | 0,0 % | +0.91 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 395 | 48,9 % | -0.16 R |
| 5m | 138 | 51,4 % | +0.01 R |
| 15m | 99 | 48,5 % | -0.10 R |
| 4h | 23 | 69,6 % | -0.15 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 426 | 50,5 % | -0.18 R |
| 1-2 h | 175 | 49,1 % | -0.03 R |
| 30-59 min | 54 | 50,0 % | +0.14 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 348 | 49,7 % | -0.20 R |
| fibonacci | 106 | 52,8 % | +0.07 R |
| estocastico | 104 | 47,1 % | -0.23 R |
| soportes | 42 | 52,4 % | +0.04 R |
| fvg | 37 | 43,2 % | -0.22 R |
| velas | 12 | 66,7 % | +0.16 R |
| medias | 9 | 44,4 % | +0.23 R |
| barrida | 6 | 66,7 % | +0.82 R |
| divergencia | 2 | 0,0 % | +1.97 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 163 | 51,5 % | -0.12 R |
| 12-16 h | 135 | 48,9 % | -0.19 R |
| 08-12 h | 115 | 41,7 % | -0.14 R |
| 04-08 h | 84 | 47,6 % | +0.03 R |
| 20-24 h | 83 | 60,2 % | -0.15 R |
| 00-04 h | 75 | 53,3 % | -0.04 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 307 | 47,9 % | -0.12 R |
| lateral (<20) | 225 | 52,4 % | -0.18 R |
| débil (20-25) | 123 | 51,2 % | +0.02 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 368 | 49,7 % | -0.11 R |
| alta | 164 | 47,6 % | -0.16 R |
| baja | 123 | 54,5 % | -0.04 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 272 | 51,5 % | -0.03 R |
| sin tendencia | 255 | 52,2 % | -0.11 R |
| en contra | 128 | 43,0 % | -0.29 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 487 | 49,1 % | -0.17 R |
| en contra | 162 | 51,9 % | +0.03 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 464 | 51,5 % | -0.14 R |
| a favor | 191 | 46,6 % | -0.04 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 08/10 16:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.12 % |
| 23/09 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.09 % |
| 19/12 17:15 | ETH/USDT | 5m | COMPRAR | 75 min | medias | -2.05 % |
| 10/11 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.04 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 09/12 14:30 | BTC/USDT | 15m | VENDER | 150 min | estocastico | -1.94 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**804 señales** del 08/01/2021 al 28/12/2026. Acierto (precio a favor al vencer): **50,4 %** · resultado medio con SL/TP tras costes: **-0.08 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **débil (20-25)** | falla | 39,6 % en 101 | después 46,2 % en 80 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 466 | 48,5 % | -0.10 R |
| 52-55 % | 303 | 53,5 % | -0.10 R |
| 55-58 % | 34 | 47,1 % | +0.23 R |
| ≥58 % | 1 | 100,0 % | +0.95 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 185 | 48,6 % | -0.24 R |
| USD/CHF | 135 | 50,4 % | -0.03 R |
| Oro (XAU/USD) | 130 | 56,2 % | +0.04 R |
| SOL/USDT | 125 | 57,6 % | -0.00 R |
| ETH/USDT | 52 | 46,2 % | -0.32 R |
| EUR/JPY | 46 | 41,3 % | -0.23 R |
| USD/JPY | 40 | 45,0 % | -0.01 R |
| AUD/USD | 31 | 35,5 % | -0.06 R |
| GBP/USD | 26 | 42,3 % | -0.12 R |
| EUR/GBP | 18 | 61,1 % | -0.01 R |
| BTC/USDT | 12 | 50,0 % | +0.56 R |
| EUR/USD | 2 | 50,0 % | +0.99 R |
| USD/CAD | 1 | 0,0 % | +2.92 R |
| XRP/USDT | 1 | 100,0 % | — |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 401 | 50,4 % | -0.06 R |
| 1h | 211 | 49,3 % | -0.19 R |
| 1d | 150 | 53,3 % | +0.03 R |
| 15m | 42 | 45,2 % | -0.13 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 288 | 53,8 % | +0.02 R |
| 12-24 h | 236 | 50,0 % | -0.22 R |
| 4-12 h | 218 | 46,3 % | -0.11 R |
| 1-2 días | 62 | 50,0 % | +0.08 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 410 | 51,2 % | -0.13 R |
| bollinger | 164 | 53,7 % | +0.02 R |
| estocastico | 99 | 56,6 % | +0.06 R |
| ruptura | 52 | 42,3 % | -0.21 R |
| barrida | 28 | 39,3 % | -0.04 R |
| velas | 28 | 42,9 % | -0.06 R |
| fibonacci | 22 | 40,9 % | -0.46 R |
| bos | 6 | 33,3 % | +0.28 R |
| rsi | 6 | 16,7 % | -0.85 R |
| medias | 6 | 66,7 % | -0.05 R |
| order_block | 2 | 100,0 % | -1.02 R |
| choch | 1 | 0,0 % | -1.01 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 221 | 52,0 % | -0.02 R |
| 20-24 h | 133 | 45,9 % | -0.29 R |
| 00-04 h | 123 | 45,5 % | -0.17 R |
| 12-16 h | 116 | 50,9 % | +0.02 R |
| 08-12 h | 106 | 54,7 % | -0.03 R |
| 16-20 h | 105 | 53,3 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 342 | 50,3 % | -0.11 R |
| lateral (<20) | 281 | 55,5 % | -0.05 R |
| débil (20-25) | 181 | 42,5 % | -0.08 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 445 | 50,8 % | -0.07 R |
| baja | 196 | 51,5 % | -0.06 R |
| alta | 163 | 47,9 % | -0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 340 | 47,6 % | -0.02 R |
| sin tendencia | 273 | 54,6 % | -0.04 R |
| en contra | 191 | 49,2 % | -0.25 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 507 | 53,6 % | -0.04 R |
| en contra | 293 | 44,7 % | -0.16 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 470 | 52,8 % | -0.05 R |
| a favor | 334 | 47,0 % | -0.12 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger+estocastico | -15.17 % |
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 17/11 21:00 | BTC/USDT | 4h | COMPRAR | 4800 min | bollinger | -10.70 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**189 señales** del 28/10/2026 al 28/12/2026. Acierto (precio a favor al vencer): **53,4 %** · resultado medio con SL/TP tras costes: **-0.23 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 125 | 51,2 % | -0.36 R |
| 52-55 % | 51 | 56,9 % | +0.01 R |
| 55-58 % | 13 | 61,5 % | +0.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 38 | 52,6 % | -0.10 R |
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
| 5m | 99 | 62,6 % | -0.06 R |
| 15m | 70 | 47,1 % | -0.32 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 134 | 56,0 % | -0.12 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 27 | 37,0 % | -0.50 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.34 R |
| soportes | 43 | 62,8 % | -0.28 R |
| estocastico | 30 | 46,7 % | -0.24 R |
| barrida | 28 | 50,0 % | -0.26 R |
| fibonacci | 25 | 68,0 % | +0.10 R |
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
| 00-04 h | 48 | 66,7 % | -0.13 R |
| 20-24 h | 27 | 40,7 % | -0.25 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 83 | 49,4 % | -0.10 R |
| lateral (<20) | 68 | 58,8 % | -0.31 R |
| débil (20-25) | 38 | 52,6 % | -0.37 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 111 | 51,4 % | -0.38 R |
| alta | 45 | 53,3 % | -0.19 R |
| baja | 33 | 60,6 % | +0.21 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 78 | 55,1 % | -0.29 R |
| sin tendencia | 65 | 53,8 % | -0.07 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 128 | 49,2 % | -0.30 R |
| en contra | 59 | 64,4 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 124 | 46,8 % | -0.32 R |
| a favor | 65 | 66,2 % | -0.04 R |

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
**100 señales** del 28/10/2026 al 28/12/2026. Acierto (precio a favor al vencer): **42,0 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = -1.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| tendencia_txt = **sin tendencia** | falla | 25,0 % en 32 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 27,9 % en 43 | después 52,2 % en 46 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 33,3 % en 42 | después 48,7 % en 39 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 61 | 41,0 % | -0.22 R |
| 52-55 % | 39 | 43,6 % | -0.39 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 26 | 53,8 % | -0.28 R |
| USD/CHF | 24 | 37,5 % | +0.12 R |
| GBP/JPY | 23 | 26,1 % | -0.41 R |
| EUR/GBP | 9 | 55,6 % | -0.27 R |
| ETH/USDT | 8 | 12,5 % | -1.02 R |
| GBP/USD | 4 | 75,0 % | +0.57 R |
| XRP/USDT | 3 | 66,7 % | -1.04 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 60 | 45,0 % | -0.26 R |
| 1h | 31 | 35,5 % | -0.34 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 42 | 40,5 % | -0.36 R |
| 4-12 h | 26 | 50,0 % | -0.31 R |
| 12-24 h | 24 | 29,2 % | -0.43 R |
| 1-2 días | 8 | 62,5 % | +0.61 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 37 | 45,9 % | -0.18 R |
| estocastico | 35 | 48,6 % | -0.31 R |
| soportes | 23 | 21,7 % | -0.31 R |
| barrida | 6 | 66,7 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 22 | 45,5 % | -0.55 R |
| 16-20 h | 19 | 52,6 % | -0.16 R |
| 08-12 h | 17 | 41,2 % | -0.01 R |
| 00-04 h | 16 | 18,8 % | -0.77 R |
| 20-24 h | 16 | 50,0 % | -0.02 R |
| 04-08 h | 10 | 40,0 % | -0.15 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 57 | 43,9 % | -0.34 R |
| lateral (<20) | 22 | 54,5 % | +0.04 R |
| débil (20-25) | 21 | 23,8 % | -0.53 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 58 | 37,9 % | -0.14 R |
| alta | 28 | 39,3 % | -0.43 R |
| baja | 14 | 64,3 % | -0.63 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 40 | 47,5 % | +0.11 R |
| sin tendencia | 39 | 25,6 % | -0.67 R |
| en contra | 21 | 61,9 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 89 | 40,4 % | -0.45 R |
| en contra | 8 | 37,5 % | +0.65 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 81 | 40,7 % | -0.33 R |
| a favor | 19 | 47,4 % | -0.09 R |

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
