# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**552 señales** del 21/06/2025 al 01/01/2027. Acierto (precio a favor al vencer): **49,8 %** · resultado medio con SL/TP tras costes: **-0.17 R** · no se distingue del azar todavía (z = -0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **EUR/GBP** | falla | 34,7 % en 72 | pocos casos en la segunda mitad | ⏳ faltan datos |
| volatilidad = **baja** | acierta | 64,7 % en 51 | después 65,1 % en 43 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 306 | 51,0 % | -0.14 R |
| 52-55 % | 208 | 50,5 % | -0.26 R |
| 55-58 % | 31 | 38,7 % | +0.20 R |
| ≥58 % | 7 | 28,6 % | -0.59 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 218 | 52,3 % | -0.22 R |
| GBP/JPY | 98 | 46,9 % | -0.04 R |
| EUR/GBP | 74 | 35,1 % | -0.22 R |
| XRP/USDT | 41 | 56,1 % | +0.20 R |
| EUR/JPY | 27 | 48,1 % | -0.11 R |
| USD/JPY | 25 | 64,0 % | -0.11 R |
| SOL/USDT | 25 | 44,0 % | -0.44 R |
| USD/CAD | 22 | 63,6 % | -0.18 R |
| ETH/USDT | 9 | 66,7 % | -0.58 R |
| Oro (XAU/USD) | 9 | 33,3 % | -0.98 R |
| GBP/USD | 2 | 100,0 % | +0.12 R |
| AUD/USD | 1 | 0,0 % | -1.07 R |
| USD/CHF | 1 | 100,0 % | — |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 326 | 46,6 % | -0.22 R |
| 5m | 141 | 52,5 % | -0.10 R |
| 15m | 68 | 54,4 % | -0.01 R |
| 4h | 17 | 70,6 % | -0.44 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 347 | 49,3 % | -0.24 R |
| 1-2 h | 110 | 48,2 % | -0.05 R |
| 30-59 min | 95 | 53,7 % | -0.07 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 301 | 49,8 % | -0.24 R |
| fibonacci | 145 | 51,7 % | +0.02 R |
| fvg | 42 | 42,9 % | -0.24 R |
| estocastico | 28 | 32,1 % | -0.35 R |
| barrida | 17 | 76,5 % | -0.11 R |
| rsi | 10 | 60,0 % | -0.13 R |
| velas | 10 | 50,0 % | -0.20 R |
| soportes | 8 | 62,5 % | +0.69 R |
| medias | 2 | 0,0 % | -1.19 R |
| ruptura | 1 | 0,0 % | -1.11 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 120 | 46,7 % | -0.33 R |
| 16-20 h | 118 | 49,2 % | -0.19 R |
| 08-12 h | 96 | 47,9 % | -0.13 R |
| 00-04 h | 80 | 53,8 % | +0.01 R |
| 04-08 h | 73 | 47,9 % | +0.01 R |
| 20-24 h | 65 | 56,9 % | -0.31 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 265 | 49,1 % | -0.12 R |
| lateral (<20) | 188 | 52,1 % | -0.27 R |
| débil (20-25) | 99 | 47,5 % | -0.13 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 320 | 47,8 % | -0.17 R |
| alta | 138 | 44,2 % | -0.26 R |
| baja | 94 | 64,9 % | -0.05 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 225 | 48,9 % | -0.16 R |
| a favor | 211 | 52,6 % | -0.09 R |
| en contra | 116 | 46,6 % | -0.33 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 392 | 51,0 % | -0.24 R |
| en contra | 153 | 46,4 % | -0.01 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 359 | 51,5 % | -0.22 R |
| a favor | 193 | 46,6 % | -0.08 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 21/08 08:00 | BTC/USDT | 1h | VENDER | 120 min | bollinger | -4.77 % |
| 22/06 10:00 | ETH/USDT | 4h | COMPRAR | 240 min | bollinger | -4.32 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 08/10 16:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.12 % |
| 23/09 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.09 % |
| 10/11 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.04 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 22/12 08:10 | BTC/USDT | 5m | VENDER | 100 min | fibonacci | -1.65 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**827 señales** del 08/01/2021 al 31/12/2026. Acierto (precio a favor al vencer): **50,4 %** · resultado medio con SL/TP tras costes: **-0.09 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 490 | 51,4 % | -0.09 R |
| 52-55 % | 308 | 49,7 % | -0.09 R |
| 55-58 % | 29 | 41,4 % | +0.04 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 193 | 49,7 % | -0.20 R |
| USD/CHF | 165 | 52,7 % | -0.10 R |
| Oro (XAU/USD) | 132 | 55,3 % | +0.03 R |
| SOL/USDT | 113 | 52,2 % | -0.01 R |
| EUR/JPY | 59 | 44,1 % | -0.13 R |
| USD/JPY | 56 | 46,4 % | -0.23 R |
| ETH/USDT | 46 | 47,8 % | -0.20 R |
| EUR/GBP | 20 | 50,0 % | -0.13 R |
| AUD/USD | 20 | 35,0 % | +0.09 R |
| BTC/USDT | 15 | 53,3 % | +0.48 R |
| GBP/USD | 4 | 50,0 % | -0.23 R |
| EUR/USD | 2 | 50,0 % | +0.99 R |
| USD/CAD | 1 | 0,0 % | +2.92 R |
| XRP/USDT | 1 | 0,0 % | — |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 433 | 49,9 % | -0.08 R |
| 1h | 219 | 51,6 % | -0.17 R |
| 1d | 151 | 52,3 % | +0.02 R |
| 15m | 24 | 37,5 % | -0.13 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 288 | 52,1 % | +0.03 R |
| 12-24 h | 260 | 51,9 % | -0.15 R |
| 4-12 h | 226 | 48,2 % | -0.16 R |
| 1-2 días | 53 | 43,4 % | -0.10 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 444 | 52,7 % | -0.09 R |
| bollinger | 145 | 47,6 % | -0.03 R |
| estocastico | 92 | 56,5 % | +0.04 R |
| velas | 35 | 40,0 % | -0.26 R |
| choch | 29 | 55,2 % | -0.01 R |
| ruptura | 24 | 33,3 % | -0.25 R |
| fibonacci | 23 | 34,8 % | -0.43 R |
| barrida | 20 | 50,0 % | -0.18 R |
| medias | 14 | 57,1 % | -0.17 R |
| rsi | 6 | 0,0 % | -0.83 R |
| bos | 3 | 33,3 % | -1.05 R |
| supertrend | 3 | 100,0 % | +0.97 R |
| order_block | 2 | 100,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 229 | 51,1 % | -0.00 R |
| 20-24 h | 126 | 42,1 % | -0.20 R |
| 00-04 h | 125 | 48,8 % | -0.17 R |
| 08-12 h | 118 | 53,4 % | -0.11 R |
| 12-16 h | 116 | 55,2 % | -0.11 R |
| 16-20 h | 113 | 52,2 % | +0.00 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 340 | 52,4 % | -0.03 R |
| lateral (<20) | 309 | 51,1 % | -0.18 R |
| débil (20-25) | 178 | 45,5 % | -0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 464 | 51,7 % | -0.12 R |
| baja | 198 | 49,5 % | -0.06 R |
| alta | 165 | 47,9 % | -0.03 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 342 | 46,8 % | -0.10 R |
| sin tendencia | 288 | 52,8 % | -0.04 R |
| en contra | 197 | 53,3 % | -0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 520 | 52,3 % | -0.07 R |
| en contra | 302 | 47,4 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 496 | 51,2 % | -0.05 R |
| a favor | 331 | 49,2 % | -0.14 R |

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
**194 señales** del 28/10/2026 al 01/01/2027. Acierto (precio a favor al vencer): **54,1 %** · resultado medio con SL/TP tras costes: **-0.21 R** · no se distingue del azar todavía (z = 1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 127 | 51,2 % | -0.35 R |
| 52-55 % | 51 | 56,9 % | +0.01 R |
| 55-58 % | 16 | 68,8 % | +0.13 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 40 | 52,5 % | -0.08 R |
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| XRP/USDT | 23 | 39,1 % | -0.38 R |
| USD/CHF | 20 | 50,0 % | -0.01 R |
| GBP/JPY | 14 | 50,0 % | -0.48 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| SOL/USDT | 8 | 75,0 % | -0.16 R |
| Oro (XAU/USD) | 7 | 57,1 % | -0.12 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 104 | 63,5 % | -0.05 R |
| 15m | 70 | 47,1 % | -0.32 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 5 | 40,0 % | -1.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 135 | 55,6 % | -0.13 R |
| 30-59 min | 32 | 62,5 % | -0.37 R |
| 2-4 h | 27 | 37,0 % | -0.50 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 45 | 37,8 % | -0.34 R |
| soportes | 43 | 62,8 % | -0.28 R |
| estocastico | 30 | 46,7 % | -0.24 R |
| fibonacci | 30 | 70,0 % | +0.13 R |
| barrida | 28 | 50,0 % | -0.26 R |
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
| 00-04 h | 51 | 68,6 % | -0.05 R |
| 20-24 h | 27 | 40,7 % | -0.25 R |
| 04-08 h | 24 | 45,8 % | -0.32 R |
| 12-16 h | 21 | 42,9 % | -0.56 R |
| 16-20 h | 19 | 42,1 % | -0.31 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 85 | 50,6 % | -0.09 R |
| lateral (<20) | 70 | 58,6 % | -0.29 R |
| débil (20-25) | 39 | 53,8 % | -0.36 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 112 | 51,8 % | -0.36 R |
| alta | 48 | 54,2 % | -0.19 R |
| baja | 34 | 61,8 % | +0.21 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 80 | 55,0 % | -0.30 R |
| sin tendencia | 68 | 55,9 % | -0.03 R |
| en contra | 46 | 50,0 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 131 | 49,6 % | -0.31 R |
| en contra | 61 | 65,6 % | -0.06 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 126 | 47,6 % | -0.29 R |
| a favor | 68 | 66,2 % | -0.07 R |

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
**121 señales** del 28/10/2026 al 31/12/2026. Acierto (precio a favor al vencer): **45,5 %** · resultado medio con SL/TP tras costes: **-0.22 R** · no se distingue del azar todavía (z = -1.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| tendencia_txt = **sin tendencia** | falla | 24,2 % en 33 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 35,8 % en 53 | después 51,1 % en 47 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 78 | 46,2 % | -0.15 R |
| 52-55 % | 43 | 44,2 % | -0.36 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 37 | 37,8 % | -0.18 R |
| SOL/USDT | 28 | 53,6 % | -0.24 R |
| USD/CHF | 25 | 40,0 % | +0.13 R |
| EUR/GBP | 10 | 60,0 % | -0.27 R |
| ETH/USDT | 9 | 11,1 % | -1.02 R |
| XRP/USDT | 4 | 75,0 % | -1.04 R |
| GBP/USD | 4 | 75,0 % | +0.16 R |
| USD/JPY | 2 | 100,0 % | -1.04 R |
| BTC/USDT | 1 | 100,0 % | — |
| EUR/JPY | 1 | 0,0 % | -1.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 66 | 47,0 % | -0.22 R |
| 1h | 46 | 43,5 % | -0.20 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 46 | 43,5 % | -0.31 R |
| 12-24 h | 39 | 41,0 % | -0.23 R |
| 4-12 h | 28 | 50,0 % | -0.31 R |
| 1-2 días | 8 | 62,5 % | +0.61 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| estocastico | 40 | 52,5 % | -0.25 R |
| bollinger | 38 | 47,4 % | -0.18 R |
| soportes | 37 | 35,1 % | -0.12 R |
| barrida | 7 | 57,1 % | -0.23 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 26 | 46,2 % | -0.42 R |
| 16-20 h | 25 | 56,0 % | -0.12 R |
| 08-12 h | 23 | 47,8 % | +0.11 R |
| 00-04 h | 17 | 23,5 % | -0.81 R |
| 20-24 h | 16 | 50,0 % | +0.02 R |
| 04-08 h | 14 | 42,9 % | -0.14 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 72 | 47,2 % | -0.20 R |
| lateral (<20) | 25 | 56,0 % | -0.01 R |
| débil (20-25) | 24 | 29,2 % | -0.53 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 74 | 43,2 % | -0.08 R |
| alta | 28 | 39,3 % | -0.41 R |
| baja | 19 | 63,2 % | -0.53 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 50 | 30,0 % | -0.47 R |
| a favor | 46 | 52,2 % | +0.04 R |
| en contra | 25 | 64,0 % | -0.07 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 100 | 43,0 % | -0.44 R |
| en contra | 18 | 50,0 % | +0.76 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 88 | 42,0 % | -0.34 R |
| a favor | 33 | 54,5 % | +0.13 R |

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
