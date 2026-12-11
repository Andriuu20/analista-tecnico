# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**512 señales** del 15/12/2025 al 10/12/2026. Acierto (precio a favor al vencer): **48,6 %** · resultado medio con SL/TP tras costes: **-0.12 R** · no se distingue del azar todavía (z = -0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **baja** | acierta | 64,1 % en 64 | después 51,6 % en 31 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 335 | 48,7 % | -0.13 R |
| 52-55 % | 159 | 49,1 % | -0.05 R |
| 55-58 % | 18 | 44,4 % | -0.61 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 121 | 51,2 % | -0.03 R |
| EUR/JPY | 90 | 44,4 % | -0.13 R |
| GBP/JPY | 83 | 54,2 % | -0.12 R |
| USD/JPY | 64 | 57,8 % | -0.00 R |
| SOL/USDT | 63 | 47,6 % | -0.13 R |
| Oro (XAU/USD) | 32 | 37,5 % | -0.32 R |
| AUD/USD | 22 | 31,8 % | -0.41 R |
| USD/CHF | 14 | 50,0 % | +0.27 R |
| ETH/USDT | 5 | 0,0 % | -1.10 R |
| BTC/USDT | 5 | 60,0 % | -0.35 R |
| GBP/USD | 5 | 80,0 % | -1.23 R |
| EUR/USD | 4 | 25,0 % | -0.25 R |
| XRP/USDT | 4 | 25,0 % | +0.64 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 220 | 48,2 % | -0.07 R |
| 5m | 132 | 45,5 % | -0.26 R |
| 15m | 108 | 49,1 % | -0.11 R |
| 4h | 52 | 57,7 % | +0.01 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 276 | 49,3 % | -0.08 R |
| 1-2 h | 183 | 48,1 % | -0.16 R |
| 30-59 min | 53 | 47,2 % | -0.18 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 190 | 48,4 % | -0.08 R |
| estocastico | 78 | 44,9 % | -0.15 R |
| soportes | 64 | 53,1 % | -0.27 R |
| velas | 51 | 56,9 % | +0.03 R |
| fibonacci | 50 | 56,0 % | -0.02 R |
| fvg | 34 | 32,4 % | -0.33 R |
| bos | 22 | 36,4 % | -0.34 R |
| barrida | 14 | 71,4 % | +0.19 R |
| rsi | 8 | 37,5 % | -0.43 R |
| ruptura | 4 | 25,0 % | -0.25 R |
| divergencia | 3 | 33,3 % | -0.38 R |
| choch | 2 | 0,0 % | -0.53 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 124 | 50,0 % | -0.16 R |
| 16-20 h | 115 | 51,3 % | +0.12 R |
| 08-12 h | 72 | 44,4 % | -0.27 R |
| 00-04 h | 72 | 48,6 % | -0.37 R |
| 20-24 h | 68 | 47,1 % | -0.23 R |
| 04-08 h | 61 | 47,5 % | +0.10 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 223 | 44,8 % | -0.14 R |
| lateral (<20) | 187 | 51,9 % | -0.18 R |
| débil (20-25) | 102 | 51,0 % | +0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 256 | 46,5 % | -0.09 R |
| alta | 161 | 45,3 % | -0.13 R |
| baja | 95 | 60,0 % | -0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 224 | 50,0 % | -0.10 R |
| sin tendencia | 198 | 46,0 % | -0.15 R |
| en contra | 90 | 51,1 % | -0.11 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 328 | 47,3 % | -0.10 R |
| en contra | 177 | 50,8 % | -0.17 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 328 | 50,0 % | -0.12 R |
| a favor | 184 | 46,2 % | -0.13 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 06:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -3.19 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 03/12 15:00 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -2.34 % |
| 03/12 10:25 | ETH/USDT | 5m | COMPRAR | 75 min | rsi | -2.20 % |
| 27/11 01:50 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -2.08 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 20/11 22:05 | Oro (XAU/USD) | 5m | VENDER | 100 min | fibonacci | -1.74 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 02/12 22:45 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -1.46 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**760 señales** del 01/02/2021 al 09/12/2026. Acierto (precio a favor al vencer): **50,8 %** · resultado medio con SL/TP tras costes: **-0.06 R** · no se distingue del azar todavía (z = 0.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| plazo = **2-5 días** | acierta | 58,3 % en 151 | después 52,6 % en 135 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 461 | 51,2 % | -0.09 R |
| 52-55 % | 253 | 50,2 % | +0.00 R |
| 55-58 % | 43 | 48,8 % | +0.05 R |
| ≥58 % | 3 | 66,7 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 140 | 55,0 % | +0.05 R |
| USD/CHF | 133 | 55,6 % | -0.11 R |
| Oro (XAU/USD) | 121 | 54,5 % | +0.03 R |
| ETH/USDT | 104 | 47,1 % | -0.16 R |
| GBP/JPY | 84 | 42,9 % | -0.17 R |
| EUR/GBP | 63 | 57,1 % | -0.10 R |
| GBP/USD | 53 | 39,6 % | +0.08 R |
| AUD/USD | 36 | 47,2 % | +0.18 R |
| USD/CAD | 12 | 50,0 % | +0.18 R |
| EUR/JPY | 9 | 33,3 % | -1.07 R |
| EUR/USD | 4 | 25,0 % | -1.04 R |
| BTC/USDT | 1 | 0,0 % | -1.02 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 472 | 51,1 % | -0.08 R |
| 1d | 142 | 53,5 % | +0.05 R |
| 1h | 136 | 47,1 % | -0.10 R |
| 15m | 10 | 50,0 % | -0.14 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 286 | 55,6 % | -0.04 R |
| 4-12 h | 242 | 47,9 % | -0.11 R |
| 12-24 h | 142 | 45,1 % | -0.18 R |
| 1-2 días | 90 | 52,2 % | +0.20 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 385 | 51,9 % | -0.12 R |
| bollinger | 186 | 49,5 % | +0.08 R |
| estocastico | 84 | 61,9 % | -0.05 R |
| fibonacci | 36 | 44,4 % | -0.35 R |
| barrida | 35 | 45,7 % | +0.09 R |
| supertrend | 21 | 33,3 % | +0.30 R |
| ruptura | 11 | 36,4 % | -0.32 R |
| velas | 7 | 42,9 % | -0.13 R |
| choch | 5 | 20,0 % | -1.07 R |
| order_block | 3 | 66,7 % | +0.31 R |
| rsi | 1 | 100,0 % | +1.80 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 219 | 50,2 % | -0.07 R |
| 00-04 h | 128 | 51,6 % | -0.01 R |
| 12-16 h | 115 | 49,6 % | -0.05 R |
| 08-12 h | 113 | 51,3 % | -0.11 R |
| 20-24 h | 104 | 46,2 % | -0.07 R |
| 16-20 h | 81 | 58,0 % | -0.02 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 322 | 50,3 % | -0.10 R |
| lateral (<20) | 275 | 56,0 % | -0.07 R |
| débil (20-25) | 163 | 42,9 % | +0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 411 | 50,1 % | -0.12 R |
| baja | 191 | 52,9 % | +0.06 R |
| alta | 158 | 50,0 % | -0.05 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 306 | 50,3 % | -0.04 R |
| sin tendencia | 236 | 48,3 % | -0.07 R |
| en contra | 218 | 54,1 % | -0.07 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 513 | 52,6 % | -0.04 R |
| en contra | 245 | 46,9 % | -0.09 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 476 | 51,9 % | -0.01 R |
| a favor | 284 | 48,9 % | -0.14 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 18/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -17.18 % |
| 03/06 06:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -15.72 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**152 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **52,6 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 99 | 51,5 % | -0.41 R |
| 52-55 % | 43 | 55,8 % | -0.00 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 16 | 50,0 % | -0.16 R |
| XRP/USDT | 12 | 33,3 % | -0.72 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| GBP/JPY | 7 | 57,1 % | -0.67 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 82 | 58,5 % | -0.23 R |
| 15m | 52 | 53,8 % | -0.25 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 113 | 54,9 % | -0.22 R |
| 30-59 min | 24 | 50,0 % | -0.63 R |
| 2-4 h | 15 | 40,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| barrida | 21 | 42,9 % | -0.37 R |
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
| 08-12 h | 41 | 58,5 % | -0.13 R |
| 00-04 h | 39 | 66,7 % | -0.26 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 20 | 40,0 % | -0.37 R |
| 12-16 h | 14 | 50,0 % | -0.84 R |
| 16-20 h | 13 | 38,5 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 63 | 49,2 % | -0.11 R |
| lateral (<20) | 54 | 59,3 % | -0.39 R |
| débil (20-25) | 35 | 48,6 % | -0.45 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 85 | 50,6 % | -0.39 R |
| alta | 39 | 51,3 % | -0.31 R |
| baja | 28 | 60,7 % | +0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 59 | 50,8 % | -0.38 R |
| sin tendencia | 52 | 57,7 % | -0.18 R |
| en contra | 41 | 48,8 % | -0.29 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 106 | 48,1 % | -0.36 R |
| en contra | 46 | 63,0 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 103 | 47,6 % | -0.34 R |
| a favor | 49 | 63,3 % | -0.18 R |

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
**67 señales** del 28/10/2026 al 09/12/2026. Acierto (precio a favor al vencer): **43,3 %** · resultado medio con SL/TP tras costes: **-0.16 R** · no se distingue del azar todavía (z = -1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 16,7 % en 30 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 37 | 45,9 % | -0.11 R |
| 52-55 % | 30 | 40,0 % | -0.23 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 20 | 50,0 % | -0.12 R |
| USD/CHF | 20 | 40,0 % | +0.31 R |
| GBP/JPY | 9 | 44,4 % | -0.62 R |
| EUR/GBP | 7 | 57,1 % | -0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 45 | 42,2 % | -0.14 R |
| 1h | 16 | 50,0 % | -0.33 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 32 | 37,5 % | -0.23 R |
| 4-12 h | 19 | 47,4 % | -0.26 R |
| 12-24 h | 10 | 40,0 % | -0.42 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 30 | 46,7 % | -0.19 R |
| estocastico | 25 | 44,0 % | -0.09 R |
| soportes | 11 | 36,4 % | -0.24 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 08-12 h | 13 | 53,8 % | +0.35 R |
| 12-16 h | 12 | 33,3 % | -0.53 R |
| 16-20 h | 11 | 45,5 % | -0.01 R |
| 04-08 h | 9 | 44,4 % | +0.26 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 43 | 39,5 % | -0.17 R |
| lateral (<20) | 14 | 71,4 % | +0.03 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 47 | 40,4 % | -0.11 R |
| alta | 15 | 40,0 % | -0.41 R |
| baja | 5 | 80,0 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| a favor | 18 | 61,1 % | +0.40 R |
| en contra | 16 | 62,5 % | +0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 59 | 39,0 % | -0.35 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 56 | 41,1 % | -0.26 R |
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
