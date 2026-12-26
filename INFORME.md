# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**688 señales** del 22/06/2025 al 25/12/2026. Acierto (precio a favor al vencer): **50,6 %** · resultado medio con SL/TP tras costes: **-0.15 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 443 | 51,2 % | -0.18 R |
| 52-55 % | 209 | 49,8 % | -0.16 R |
| 55-58 % | 31 | 45,2 % | +0.32 R |
| ≥58 % | 5 | 60,0 % | -0.49 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 148 | 44,6 % | -0.10 R |
| GBP/JPY | 128 | 53,9 % | -0.16 R |
| USD/CHF | 115 | 56,5 % | +0.14 R |
| BTC/USDT | 89 | 51,7 % | -0.22 R |
| Oro (XAU/USD) | 57 | 49,1 % | -0.90 R |
| SOL/USDT | 47 | 48,9 % | -0.23 R |
| EUR/JPY | 40 | 42,5 % | -0.24 R |
| XRP/USDT | 37 | 54,1 % | -0.12 R |
| ETH/USDT | 14 | 50,0 % | -0.19 R |
| USD/JPY | 12 | 58,3 % | -0.04 R |
| GBP/USD | 1 | 0,0 % | +2.86 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 368 | 47,8 % | -0.18 R |
| 15m | 181 | 50,3 % | -0.10 R |
| 5m | 80 | 58,8 % | +0.17 R |
| 4h | 59 | 57,6 % | -0.73 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 412 | 48,3 % | -0.25 R |
| 1-2 h | 215 | 55,3 % | -0.01 R |
| 30-59 min | 61 | 49,2 % | -0.06 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 292 | 49,3 % | -0.15 R |
| soportes | 143 | 55,2 % | -0.16 R |
| estocastico | 98 | 45,9 % | -0.21 R |
| fibonacci | 97 | 51,5 % | -0.11 R |
| fvg | 32 | 53,1 % | -0.26 R |
| bos | 14 | 35,7 % | -0.61 R |
| velas | 9 | 66,7 % | +0.07 R |
| rsi | 9 | 22,2 % | -0.18 R |
| barrida | 4 | 50,0 % | +0.29 R |
| divergencia | 4 | 25,0 % | +0.43 R |
| order_block | 1 | 0,0 % | -1.15 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 148 | 43,2 % | -0.04 R |
| 16-20 h | 143 | 53,8 % | -0.18 R |
| 08-12 h | 120 | 46,7 % | -0.41 R |
| 04-08 h | 95 | 53,7 % | -0.05 R |
| 00-04 h | 94 | 53,2 % | -0.11 R |
| 20-24 h | 88 | 56,8 % | -0.12 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 320 | 48,1 % | -0.18 R |
| lateral (<20) | 243 | 51,0 % | -0.23 R |
| débil (20-25) | 125 | 56,0 % | +0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 376 | 49,5 % | -0.15 R |
| alta | 179 | 50,3 % | -0.14 R |
| baja | 133 | 54,1 % | -0.18 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 320 | 51,6 % | -0.25 R |
| sin tendencia | 261 | 52,9 % | +0.02 R |
| en contra | 107 | 42,1 % | -0.30 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 487 | 51,3 % | -0.14 R |
| en contra | 197 | 48,7 % | -0.21 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 468 | 50,4 % | -0.17 R |
| a favor | 220 | 50,9 % | -0.13 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 08/10 16:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.12 % |
| 23/09 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.09 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 21/11 12:15 | ETH/USDT | 15m | VENDER | 75 min | fibonacci | -1.61 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**769 señales** del 08/01/2021 al 24/12/2026. Acierto (precio a favor al vencer): **49,9 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = -0.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 465 | 48,4 % | -0.08 R |
| 52-55 % | 274 | 53,3 % | -0.01 R |
| 55-58 % | 30 | 43,3 % | -0.06 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 145 | 51,0 % | -0.08 R |
| Oro (XAU/USD) | 128 | 56,2 % | +0.02 R |
| GBP/JPY | 121 | 46,3 % | -0.24 R |
| SOL/USDT | 109 | 57,8 % | -0.00 R |
| EUR/JPY | 76 | 44,7 % | +0.01 R |
| ETH/USDT | 71 | 43,7 % | -0.08 R |
| USD/JPY | 46 | 50,0 % | +0.07 R |
| AUD/USD | 29 | 37,9 % | +0.01 R |
| GBP/USD | 27 | 37,0 % | -0.28 R |
| BTC/USDT | 9 | 77,8 % | +0.74 R |
| EUR/GBP | 8 | 37,5 % | -0.07 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 418 | 50,2 % | -0.02 R |
| 1h | 146 | 45,9 % | -0.24 R |
| 1d | 145 | 53,8 % | +0.01 R |
| 15m | 60 | 48,3 % | +0.03 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 290 | 55,2 % | +0.01 R |
| 4-12 h | 260 | 46,9 % | -0.06 R |
| 12-24 h | 181 | 46,4 % | -0.17 R |
| 1-2 días | 38 | 47,4 % | +0.10 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 368 | 50,0 % | -0.06 R |
| bollinger | 141 | 53,2 % | +0.05 R |
| estocastico | 80 | 58,8 % | -0.08 R |
| ruptura | 65 | 46,2 % | +0.04 R |
| velas | 42 | 47,6 % | +0.10 R |
| fibonacci | 29 | 37,9 % | -0.57 R |
| barrida | 28 | 35,7 % | -0.31 R |
| choch | 13 | 46,2 % | +0.03 R |
| rsi | 6 | 16,7 % | -0.85 R |
| medias | 3 | 100,0 % | -0.06 R |
| bos | 1 | 0,0 % | -1.03 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 221 | 49,8 % | -0.03 R |
| 12-16 h | 122 | 53,3 % | +0.07 R |
| 00-04 h | 121 | 45,5 % | -0.13 R |
| 20-24 h | 112 | 42,0 % | -0.15 R |
| 08-12 h | 99 | 61,6 % | +0.03 R |
| 16-20 h | 94 | 48,9 % | -0.12 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 323 | 48,3 % | -0.05 R |
| lateral (<20) | 280 | 55,7 % | -0.03 R |
| débil (20-25) | 166 | 43,4 % | -0.09 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 420 | 50,2 % | -0.05 R |
| baja | 190 | 53,7 % | +0.05 R |
| alta | 159 | 44,7 % | -0.19 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 310 | 48,7 % | +0.04 R |
| sin tendencia | 261 | 52,1 % | -0.06 R |
| en contra | 198 | 49,0 % | -0.20 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 455 | 51,4 % | -0.06 R |
| en contra | 308 | 48,1 % | -0.05 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 430 | 52,6 % | -0.02 R |
| a favor | 339 | 46,6 % | -0.09 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 25/08 10:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -10.69 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -8.99 % |
| 20/08 14:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -7.25 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 27/08 06:00 | Oro (XAU/USD) | 1d | COMPRAR | 4320 min | soportes | -5.74 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**184 señales** del 28/10/2026 al 26/12/2026. Acierto (precio a favor al vencer): **53,8 %** · resultado medio con SL/TP tras costes: **-0.24 R** · no se distingue del azar todavía (z = 1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 123 | 51,2 % | -0.36 R |
| 52-55 % | 48 | 58,3 % | -0.01 R |
| 55-58 % | 13 | 61,5 % | +0.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 33 | 54,5 % | -0.12 R |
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
| 5m | 96 | 62,5 % | -0.09 R |
| 15m | 68 | 48,5 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 131 | 55,7 % | -0.14 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 25 | 40,0 % | -0.45 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.34 R |
| soportes | 43 | 62,8 % | -0.28 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 22 | 68,2 % | -0.00 R |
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
| 00-04 h | 45 | 68,9 % | -0.15 R |
| 20-24 h | 25 | 40,0 % | -0.25 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 79 | 49,4 % | -0.12 R |
| lateral (<20) | 67 | 59,7 % | -0.29 R |
| débil (20-25) | 38 | 52,6 % | -0.37 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 109 | 51,4 % | -0.38 R |
| alta | 43 | 53,5 % | -0.24 R |
| baja | 32 | 62,5 % | +0.26 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 76 | 56,6 % | -0.27 R |
| sin tendencia | 62 | 53,2 % | -0.11 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 124 | 50,0 % | -0.29 R |
| en contra | 58 | 63,8 % | -0.17 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 122 | 47,5 % | -0.31 R |
| a favor | 62 | 66,1 % | -0.09 R |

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
**88 señales** del 28/10/2026 al 24/12/2026. Acierto (precio a favor al vencer): **44,3 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = -1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **normal** | falla | 30,3 % en 33 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 21,6 % en 37 | después 59,5 % en 42 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 28,9 % en 38 | después 60,6 % en 33 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 52 | 44,2 % | -0.20 R |
| 52-55 % | 36 | 44,4 % | -0.33 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 24 | 54,2 % | -0.16 R |
| USD/CHF | 23 | 39,1 % | +0.12 R |
| GBP/JPY | 18 | 33,3 % | -0.53 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| XRP/USDT | 2 | 50,0 % | -1.06 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 54 | 46,3 % | -0.19 R |
| 1h | 25 | 40,0 % | -0.36 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 38 | 39,5 % | -0.32 R |
| 4-12 h | 24 | 54,2 % | -0.27 R |
| 12-24 h | 19 | 31,6 % | -0.51 R |
| 1-2 días | 7 | 71,4 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 33 | 51,5 % | -0.12 R |
| estocastico | 32 | 46,9 % | -0.23 R |
| soportes | 19 | 26,3 % | -0.38 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 20 | 45,0 % | -0.49 R |
| 08-12 h | 17 | 41,2 % | +0.07 R |
| 16-20 h | 16 | 56,2 % | -0.02 R |
| 20-24 h | 15 | 53,3 % | -0.01 R |
| 04-08 h | 10 | 40,0 % | -0.03 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 54 | 42,6 % | -0.32 R |
| lateral (<20) | 17 | 64,7 % | +0.08 R |
| débil (20-25) | 17 | 29,4 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 52 | 38,5 % | -0.12 R |
| alta | 24 | 45,8 % | -0.52 R |
| baja | 12 | 66,7 % | -0.28 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 38 | 26,3 % | -0.66 R |
| a favor | 30 | 56,7 % | +0.40 R |
| en contra | 20 | 60,0 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 79 | 41,8 % | -0.40 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 71 | 43,7 % | -0.35 R |
| a favor | 17 | 47,1 % | +0.23 R |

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
