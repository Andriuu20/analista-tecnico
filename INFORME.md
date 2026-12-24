# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**520 señales** del 22/06/2025 al 23/12/2026. Acierto (precio a favor al vencer): **51,3 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 265 | 52,5 % | -0.04 R |
| 52-55 % | 204 | 50,5 % | -0.08 R |
| 55-58 % | 40 | 45,0 % | -0.03 R |
| ≥58 % | 11 | 63,6 % | -0.09 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 139 | 55,4 % | -0.13 R |
| EUR/GBP | 128 | 48,4 % | +0.04 R |
| SOL/USDT | 57 | 50,9 % | -0.12 R |
| EUR/JPY | 52 | 44,2 % | -0.12 R |
| USD/CHF | 52 | 55,8 % | +0.05 R |
| ETH/USDT | 37 | 48,6 % | +0.33 R |
| USD/JPY | 15 | 66,7 % | +0.47 R |
| GBP/USD | 12 | 41,7 % | -0.18 R |
| AUD/USD | 9 | 33,3 % | -1.20 R |
| BTC/USDT | 7 | 71,4 % | -0.62 R |
| EUR/USD | 5 | 40,0 % | -1.14 R |
| Oro (XAU/USD) | 4 | 100,0 % | +0.87 R |
| XRP/USDT | 3 | 0,0 % | -1.16 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 287 | 49,1 % | -0.05 R |
| 15m | 154 | 53,2 % | +0.07 R |
| 5m | 62 | 51,6 % | -0.27 R |
| 4h | 17 | 70,6 % | -0.49 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 256 | 50,0 % | -0.08 R |
| 1-2 h | 231 | 53,2 % | +0.02 R |
| 30-59 min | 33 | 48,5 % | -0.34 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 270 | 51,1 % | -0.09 R |
| fibonacci | 111 | 50,5 % | +0.09 R |
| estocastico | 41 | 39,0 % | -0.42 R |
| fvg | 38 | 44,7 % | -0.40 R |
| barrida | 27 | 55,6 % | +0.48 R |
| soportes | 24 | 70,8 % | +0.18 R |
| ruptura | 7 | 71,4 % | -0.62 R |
| velas | 6 | 66,7 % | -0.36 R |
| divergencia | 4 | 25,0 % | +0.41 R |
| rsi | 1 | 100,0 % | -1.13 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 123 | 44,7 % | -0.22 R |
| 16-20 h | 118 | 55,1 % | -0.01 R |
| 08-12 h | 94 | 42,6 % | +0.02 R |
| 00-04 h | 65 | 52,3 % | -0.09 R |
| 20-24 h | 61 | 68,9 % | -0.09 R |
| 04-08 h | 59 | 52,5 % | +0.15 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 240 | 50,4 % | -0.19 R |
| lateral (<20) | 176 | 54,0 % | -0.01 R |
| débil (20-25) | 104 | 49,0 % | +0.18 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 303 | 50,8 % | -0.06 R |
| alta | 134 | 47,8 % | -0.19 R |
| baja | 83 | 59,0 % | +0.18 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 238 | 52,9 % | -0.06 R |
| sin tendencia | 198 | 53,0 % | -0.01 R |
| en contra | 84 | 42,9 % | -0.12 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 372 | 51,6 % | -0.02 R |
| en contra | 146 | 50,7 % | -0.16 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 343 | 51,0 % | +0.00 R |
| a favor | 177 | 52,0 % | -0.16 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 16/12 14:45 | XRP/USDT | 15m | COMPRAR | 225 min | estocastico | -1.83 % |
| 21/11 12:15 | ETH/USDT | 15m | VENDER | 75 min | fibonacci | -1.61 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 09/07 02:00 | ETH/USDT | 4h | VENDER | 240 min | bollinger | -1.28 % |
| 09/07 10:00 | ETH/USDT | 4h | VENDER | 240 min | bollinger | -1.16 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**682 señales** del 08/01/2021 al 22/12/2026. Acierto (precio a favor al vencer): **50,7 %** · resultado medio con SL/TP tras costes: **+0.02 R** · no se distingue del azar todavía (z = 0.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| franja = **08-12 h** | acierta | 69,2 % en 39 | después 55,1 % en 49 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 417 | 51,1 % | +0.02 R |
| 52-55 % | 234 | 50,4 % | -0.02 R |
| 55-58 % | 31 | 48,4 % | +0.32 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| Oro (XAU/USD) | 128 | 55,5 % | +0.02 R |
| USD/CHF | 116 | 54,3 % | +0.12 R |
| SOL/USDT | 108 | 57,4 % | +0.14 R |
| GBP/JPY | 108 | 47,2 % | -0.17 R |
| ETH/USDT | 64 | 50,0 % | -0.02 R |
| USD/JPY | 45 | 42,2 % | -0.07 R |
| GBP/USD | 34 | 35,3 % | -0.06 R |
| AUD/USD | 31 | 35,5 % | -0.06 R |
| EUR/JPY | 16 | 43,8 % | -0.31 R |
| EUR/GBP | 12 | 33,3 % | -0.07 R |
| BTC/USDT | 10 | 70,0 % | +0.56 R |
| USD/CAD | 9 | 66,7 % | +1.16 R |
| EUR/USD | 1 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 386 | 50,8 % | +0.07 R |
| 1d | 146 | 52,7 % | +0.00 R |
| 1h | 137 | 48,9 % | -0.07 R |
| 15m | 13 | 46,2 % | -0.29 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 291 | 55,0 % | +0.06 R |
| 4-12 h | 186 | 47,8 % | +0.07 R |
| 12-24 h | 166 | 47,6 % | -0.08 R |
| 1-2 días | 39 | 46,2 % | -0.02 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 325 | 52,3 % | +0.03 R |
| bollinger | 142 | 53,5 % | +0.07 R |
| estocastico | 78 | 60,3 % | +0.12 R |
| barrida | 38 | 47,4 % | +0.15 R |
| velas | 35 | 37,1 % | +0.01 R |
| fibonacci | 26 | 42,3 % | -0.43 R |
| ruptura | 21 | 38,1 % | -0.20 R |
| rsi | 9 | 33,3 % | -0.76 R |
| medias | 6 | 66,7 % | +0.12 R |
| supertrend | 5 | 0,0 % | +0.57 R |
| fvg | 2 | 50,0 % | +0.48 R |
| choch | 1 | 0,0 % | -1.01 R |
| bos | 1 | 0,0 % | -1.03 R |
| macd | 1 | 0,0 % | -1.04 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 213 | 51,6 % | +0.02 R |
| 00-04 h | 105 | 42,9 % | -0.10 R |
| 20-24 h | 98 | 44,9 % | -0.02 R |
| 12-16 h | 93 | 55,9 % | +0.23 R |
| 08-12 h | 88 | 61,4 % | +0.11 R |
| 16-20 h | 85 | 48,2 % | -0.09 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 297 | 49,2 % | -0.06 R |
| lateral (<20) | 249 | 55,4 % | +0.11 R |
| débil (20-25) | 136 | 45,6 % | +0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 356 | 50,3 % | +0.01 R |
| baja | 173 | 56,1 % | +0.24 R |
| alta | 153 | 45,8 % | -0.20 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 264 | 49,6 % | +0.09 R |
| sin tendencia | 248 | 52,0 % | -0.01 R |
| en contra | 170 | 50,6 % | -0.04 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 449 | 52,6 % | +0.00 R |
| en contra | 227 | 47,6 % | +0.06 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 404 | 52,5 % | +0.03 R |
| a favor | 278 | 48,2 % | +0.01 R |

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
**180 señales** del 28/10/2026 al 24/12/2026. Acierto (precio a favor al vencer): **52,8 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 121 | 50,4 % | -0.38 R |
| 52-55 % | 47 | 57,4 % | +0.02 R |
| 55-58 % | 12 | 58,3 % | +0.08 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| BTC/USDT | 30 | 50,0 % | -0.07 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| XRP/USDT | 20 | 30,0 % | -0.47 R |
| USD/CHF | 19 | 47,4 % | -0.15 R |
| GBP/JPY | 14 | 50,0 % | -0.48 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| Oro (XAU/USD) | 7 | 57,1 % | -0.12 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 92 | 60,9 % | -0.11 R |
| 15m | 68 | 48,5 % | -0.30 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 127 | 54,3 % | -0.15 R |
| 30-59 min | 28 | 57,1 % | -0.51 R |
| 2-4 h | 25 | 40,0 % | -0.45 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 44 | 36,4 % | -0.41 R |
| soportes | 43 | 62,8 % | -0.28 R |
| barrida | 28 | 50,0 % | -0.26 R |
| estocastico | 28 | 50,0 % | -0.18 R |
| fibonacci | 20 | 65,0 % | +0.03 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| ruptura | 4 | 50,0 % | -0.15 R |
| velas | 2 | 100,0 % | +1.23 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 51 | 58,8 % | -0.12 R |
| 00-04 h | 42 | 66,7 % | -0.21 R |
| 20-24 h | 25 | 40,0 % | -0.25 R |
| 04-08 h | 23 | 43,5 % | -0.28 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 18 | 44,4 % | -0.27 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 77 | 48,1 % | -0.12 R |
| lateral (<20) | 66 | 59,1 % | -0.28 R |
| débil (20-25) | 37 | 51,4 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 106 | 50,0 % | -0.37 R |
| alta | 42 | 52,4 % | -0.31 R |
| baja | 32 | 62,5 % | +0.26 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 72 | 54,2 % | -0.30 R |
| sin tendencia | 62 | 53,2 % | -0.11 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 123 | 49,6 % | -0.32 R |
| en contra | 55 | 61,8 % | -0.14 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 121 | 47,1 % | -0.34 R |
| a favor | 59 | 64,4 % | -0.06 R |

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
**83 señales** del 28/10/2026 al 19/12/2026. Acierto (precio a favor al vencer): **44,6 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = -1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| temporalidad = **4h** | falla | 28,1 % en 32 | pocos casos en la segunda mitad | ⏳ faltan datos |
| fuerza_adx = **fuerte (≥25)** | falla | 29,0 % en 31 | pocos casos en la segunda mitad | ⏳ faltan datos |
| volatilidad = **normal** | falla | 23,3 % en 30 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 17,1 % en 35 | después 64,1 % en 39 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 22,9 % en 35 | después 64,7 % en 34 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 49 | 46,9 % | -0.20 R |
| 52-55 % | 34 | 41,2 % | -0.33 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 23 | 39,1 % | +0.12 R |
| SOL/USDT | 23 | 52,2 % | -0.16 R |
| GBP/JPY | 14 | 35,7 % | -0.53 R |
| EUR/GBP | 8 | 62,5 % | -0.16 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| XRP/USDT | 2 | 50,0 % | -1.06 R |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 52 | 44,2 % | -0.19 R |
| 1h | 22 | 45,5 % | -0.36 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 37 | 37,8 % | -0.32 R |
| 4-12 h | 23 | 52,2 % | -0.27 R |
| 12-24 h | 16 | 37,5 % | -0.51 R |
| 1-2 días | 7 | 71,4 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 32 | 50,0 % | -0.12 R |
| estocastico | 31 | 45,2 % | -0.23 R |
| soportes | 16 | 31,2 % | -0.38 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 19 | 47,4 % | -0.49 R |
| 08-12 h | 16 | 43,8 % | +0.07 R |
| 16-20 h | 15 | 53,3 % | -0.02 R |
| 20-24 h | 14 | 50,0 % | -0.01 R |
| 00-04 h | 10 | 20,0 % | -1.08 R |
| 04-08 h | 9 | 44,4 % | -0.03 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 53 | 41,5 % | -0.32 R |
| lateral (<20) | 16 | 68,8 % | +0.08 R |
| débil (20-25) | 14 | 28,6 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.12 R |
| alta | 24 | 45,8 % | -0.52 R |
| baja | 10 | 70,0 % | -0.28 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 38 | 26,3 % | -0.66 R |
| a favor | 26 | 61,5 % | +0.40 R |
| en contra | 19 | 57,9 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 74 | 41,9 % | -0.40 R |
| en contra | 6 | 50,0 % | +0.56 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 69 | 43,5 % | -0.35 R |
| a favor | 14 | 50,0 % | +0.23 R |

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
