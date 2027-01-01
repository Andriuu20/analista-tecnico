# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**574 señales** del 21/06/2025 al 31/12/2026. Acierto (precio a favor al vencer): **49,1 %** · resultado medio con SL/TP tras costes: **-0.13 R** · no se distingue del azar todavía (z = -0.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **BTC/USDT** | acierta | 60,2 % en 108 | después 43,8 % en 128 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 346 | 50,0 % | -0.10 R |
| 52-55 % | 197 | 48,2 % | -0.17 R |
| 55-58 % | 26 | 50,0 % | +0.02 R |
| ≥58 % | 5 | 20,0 % | -1.14 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| BTC/USDT | 236 | 51,3 % | -0.21 R |
| EUR/GBP | 85 | 45,9 % | -0.09 R |
| GBP/JPY | 67 | 44,8 % | -0.00 R |
| USD/CHF | 37 | 56,8 % | +0.20 R |
| XRP/USDT | 30 | 53,3 % | -0.02 R |
| EUR/JPY | 30 | 50,0 % | -0.11 R |
| SOL/USDT | 26 | 42,3 % | -0.46 R |
| ETH/USDT | 19 | 47,4 % | +0.02 R |
| AUD/USD | 17 | 41,2 % | -0.17 R |
| USD/JPY | 17 | 52,9 % | -0.23 R |
| Oro (XAU/USD) | 7 | 42,9 % | -0.90 R |
| GBP/USD | 3 | 33,3 % | +0.21 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 330 | 49,1 % | -0.18 R |
| 5m | 156 | 51,3 % | -0.04 R |
| 15m | 72 | 40,3 % | -0.05 R |
| 4h | 16 | 68,8 % | -0.40 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 381 | 48,8 % | -0.23 R |
| 1-2 h | 112 | 47,3 % | +0.04 R |
| 30-59 min | 81 | 53,1 % | +0.09 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 299 | 50,5 % | -0.20 R |
| fibonacci | 139 | 48,2 % | -0.02 R |
| estocastico | 44 | 40,9 % | -0.26 R |
| soportes | 40 | 57,5 % | +0.19 R |
| ruptura | 23 | 39,1 % | -0.09 R |
| velas | 17 | 52,9 % | -0.23 R |
| fvg | 14 | 35,7 % | -0.32 R |
| rsi | 5 | 40,0 % | -0.50 R |
| barrida | 1 | 100,0 % | -1.20 R |
| divergencia | 1 | 0,0 % | +2.86 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 126 | 50,0 % | -0.14 R |
| 12-16 h | 117 | 48,7 % | -0.27 R |
| 08-12 h | 97 | 45,4 % | -0.05 R |
| 04-08 h | 80 | 40,0 % | -0.11 R |
| 00-04 h | 78 | 56,4 % | -0.08 R |
| 20-24 h | 76 | 55,3 % | -0.08 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 289 | 48,1 % | -0.09 R |
| lateral (<20) | 175 | 51,4 % | -0.24 R |
| débil (20-25) | 110 | 48,2 % | -0.07 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 325 | 45,8 % | -0.17 R |
| alta | 147 | 52,4 % | -0.16 R |
| baja | 102 | 54,9 % | +0.03 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 226 | 49,6 % | -0.12 R |
| a favor | 219 | 52,1 % | -0.01 R |
| en contra | 129 | 43,4 % | -0.35 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 393 | 50,6 % | -0.16 R |
| en contra | 176 | 44,9 % | -0.09 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 381 | 50,9 % | -0.18 R |
| a favor | 193 | 45,6 % | -0.04 R |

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
**863 señales** del 08/01/2021 al 30/12/2026. Acierto (precio a favor al vencer): **49,9 %** · resultado medio con SL/TP tras costes: **-0.09 R** · no se distingue del azar todavía (z = -0.0).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| dia = **lun** | falla | 38,5 % en 78 | después 50,0 % en 82 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 518 | 48,5 % | -0.12 R |
| 52-55 % | 314 | 52,9 % | -0.08 R |
| 55-58 % | 31 | 45,2 % | +0.24 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 196 | 49,0 % | -0.23 R |
| USD/CHF | 147 | 51,7 % | -0.08 R |
| Oro (XAU/USD) | 132 | 55,3 % | +0.03 R |
| SOL/USDT | 124 | 54,8 % | -0.01 R |
| ETH/USDT | 68 | 45,6 % | -0.20 R |
| EUR/JPY | 50 | 44,0 % | -0.10 R |
| USD/JPY | 50 | 44,0 % | -0.06 R |
| AUD/USD | 30 | 36,7 % | -0.03 R |
| GBP/USD | 26 | 46,2 % | -0.12 R |
| EUR/GBP | 17 | 47,1 % | -0.56 R |
| BTC/USDT | 14 | 57,1 % | +0.61 R |
| XRP/USDT | 5 | 40,0 % | -1.02 R |
| EUR/USD | 2 | 50,0 % | +0.99 R |
| USD/CAD | 2 | 50,0 % | +0.86 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 452 | 49,8 % | -0.08 R |
| 1h | 235 | 49,8 % | -0.19 R |
| 1d | 151 | 52,3 % | +0.02 R |
| 15m | 25 | 40,0 % | -0.07 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 293 | 52,6 % | +0.00 R |
| 12-24 h | 262 | 50,0 % | -0.22 R |
| 4-12 h | 247 | 47,4 % | -0.09 R |
| 1-2 días | 61 | 47,5 % | -0.02 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 447 | 51,7 % | -0.11 R |
| bollinger | 155 | 50,3 % | -0.02 R |
| estocastico | 96 | 55,2 % | +0.03 R |
| barrida | 42 | 47,6 % | -0.14 R |
| velas | 40 | 42,5 % | -0.10 R |
| ruptura | 35 | 40,0 % | -0.12 R |
| fibonacci | 24 | 37,5 % | -0.42 R |
| choch | 18 | 50,0 % | -0.15 R |
| rsi | 7 | 14,3 % | -0.68 R |
| bos | 5 | 40,0 % | +0.55 R |
| medias | 5 | 60,0 % | -0.39 R |
| order_block | 2 | 100,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 241 | 51,5 % | -0.05 R |
| 12-16 h | 131 | 51,9 % | +0.04 R |
| 20-24 h | 130 | 40,0 % | -0.29 R |
| 08-12 h | 127 | 54,3 % | -0.20 R |
| 00-04 h | 126 | 47,6 % | -0.14 R |
| 16-20 h | 108 | 53,7 % | +0.05 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 354 | 49,4 % | -0.07 R |
| lateral (<20) | 316 | 52,8 % | -0.13 R |
| débil (20-25) | 193 | 46,1 % | -0.08 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 480 | 50,2 % | -0.12 R |
| baja | 218 | 50,0 % | -0.09 R |
| alta | 165 | 49,1 % | -0.03 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 374 | 47,1 % | -0.09 R |
| sin tendencia | 288 | 52,1 % | -0.03 R |
| en contra | 201 | 52,2 % | -0.19 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 539 | 51,6 % | -0.10 R |
| en contra | 319 | 47,3 % | -0.08 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 508 | 51,2 % | -0.07 R |
| a favor | 355 | 48,2 % | -0.13 R |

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
**118 señales** del 28/10/2026 al 30/12/2026. Acierto (precio a favor al vencer): **44,1 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = -1.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| tendencia_txt = **sin tendencia** | falla | 24,2 % en 33 | pocos casos en la segunda mitad | ⏳ faltan datos |
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 34,6 % en 52 | después 48,9 % en 45 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 75 | 44,0 % | -0.25 R |
| 52-55 % | 43 | 44,2 % | -0.36 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 34 | 32,4 % | -0.47 R |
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
| 1h | 43 | 39,5 % | -0.41 R |
| 15m | 9 | 44,4 % | -0.30 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 46 | 43,5 % | -0.31 R |
| 12-24 h | 36 | 36,1 % | -0.51 R |
| 4-12 h | 28 | 50,0 % | -0.31 R |
| 1-2 días | 8 | 62,5 % | +0.61 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| estocastico | 40 | 52,5 % | -0.25 R |
| bollinger | 38 | 47,4 % | -0.18 R |
| soportes | 34 | 29,4 % | -0.37 R |
| barrida | 7 | 57,1 % | -0.23 R |
| rsi | 3 | 66,7 % | -1.07 R |
| ruptura | 1 | 0,0 % | -1.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 25 | 44,0 % | -0.55 R |
| 08-12 h | 23 | 47,8 % | -0.07 R |
| 16-20 h | 23 | 52,2 % | -0.05 R |
| 00-04 h | 17 | 23,5 % | -0.81 R |
| 20-24 h | 16 | 50,0 % | +0.02 R |
| 04-08 h | 14 | 42,9 % | -0.24 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 69 | 44,9 % | -0.32 R |
| lateral (<20) | 25 | 56,0 % | -0.01 R |
| débil (20-25) | 24 | 29,2 % | -0.53 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 71 | 40,8 % | -0.18 R |
| alta | 28 | 39,3 % | -0.41 R |
| baja | 19 | 63,2 % | -0.53 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 50 | 30,0 % | -0.69 R |
| a favor | 43 | 48,8 % | +0.04 R |
| en contra | 25 | 64,0 % | -0.07 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 97 | 41,2 % | -0.45 R |
| en contra | 18 | 50,0 % | +0.65 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 88 | 42,0 % | -0.34 R |
| a favor | 30 | 50,0 % | -0.11 R |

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
