# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**626 señales** del 18/09/2025 al 06/12/2026. Acierto (precio a favor al vencer): **51,8 %** · resultado medio con SL/TP tras costes: **-0.15 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 398 | 52,0 % | -0.20 R |
| 52-55 % | 194 | 51,0 % | -0.03 R |
| 55-58 % | 30 | 53,3 % | -0.24 R |
| ≥58 % | 4 | 50,0 % | +0.16 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 136 | 49,3 % | -0.25 R |
| EUR/GBP | 110 | 52,7 % | -0.09 R |
| SOL/USDT | 90 | 48,9 % | -0.20 R |
| USD/JPY | 55 | 61,8 % | +0.05 R |
| GBP/JPY | 53 | 54,7 % | +0.02 R |
| BTC/USDT | 45 | 60,0 % | -0.06 R |
| ETH/USDT | 44 | 45,5 % | -0.14 R |
| Oro (XAU/USD) | 40 | 45,0 % | -0.85 R |
| XRP/USDT | 34 | 50,0 % | +0.34 R |
| AUD/USD | 7 | 57,1 % | +0.09 R |
| USD/CHF | 6 | 50,0 % | +0.17 R |
| GBP/USD | 5 | 60,0 % | -0.38 R |
| EUR/USD | 1 | 0,0 % | -1.20 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 212 | 49,1 % | -0.10 R |
| 5m | 177 | 53,1 % | -0.09 R |
| 15m | 162 | 51,9 % | -0.21 R |
| 4h | 75 | 56,0 % | -0.28 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 292 | 51,4 % | -0.16 R |
| 1-2 h | 218 | 51,8 % | -0.10 R |
| 30-59 min | 116 | 52,6 % | -0.19 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| estocastico | 218 | 51,8 % | -0.18 R |
| bollinger | 213 | 48,8 % | -0.16 R |
| soportes | 53 | 54,7 % | -0.45 R |
| velas | 52 | 59,6 % | +0.04 R |
| barrida | 32 | 53,1 % | +0.24 R |
| fibonacci | 30 | 60,0 % | +0.01 R |
| bos | 13 | 46,2 % | -0.63 R |
| fvg | 11 | 45,5 % | +0.15 R |
| macd | 9 | 44,4 % | -0.57 R |
| rsi | 3 | 0,0 % | -1.14 R |
| divergencia | 2 | 50,0 % | +0.90 R |
| ruptura | 1 | 0,0 % | -1.20 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 138 | 47,8 % | -0.14 R |
| 16-20 h | 115 | 54,8 % | +0.04 R |
| 08-12 h | 108 | 52,8 % | -0.16 R |
| 04-08 h | 96 | 51,0 % | -0.19 R |
| 00-04 h | 92 | 58,7 % | -0.32 R |
| 20-24 h | 77 | 45,5 % | -0.15 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 284 | 50,4 % | -0.13 R |
| lateral (<20) | 214 | 50,9 % | -0.22 R |
| débil (20-25) | 128 | 56,2 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 313 | 51,4 % | -0.16 R |
| alta | 186 | 47,3 % | -0.11 R |
| baja | 127 | 59,1 % | -0.18 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 279 | 52,0 % | -0.17 R |
| sin tendencia | 226 | 52,2 % | -0.08 R |
| en contra | 121 | 50,4 % | -0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 489 | 51,7 % | -0.11 R |
| en contra | 132 | 51,5 % | -0.29 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 439 | 52,6 % | -0.11 R |
| a favor | 187 | 49,7 % | -0.24 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 06:05 | SOL/USDT | 5m | COMPRAR | 100 min | rsi | -4.10 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 03/12 14:20 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -3.02 % |
| 06/12 13:15 | XRP/USDT | 5m | VENDER | 75 min | barrida | -2.61 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 29/11 12:40 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -1.93 % |
| 29/11 20:50 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -1.92 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**751 señales** del 01/02/2021 al 04/12/2026. Acierto (precio a favor al vencer): **51,4 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = 0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **débil (20-25)** | falla | 38,0 % en 79 | después 43,5 % en 85 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 434 | 52,1 % | -0.08 R |
| 52-55 % | 266 | 50,0 % | -0.02 R |
| 55-58 % | 49 | 53,1 % | +0.06 R |
| ≥58 % | 2 | 50,0 % | -0.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 140 | 56,4 % | +0.14 R |
| Oro (XAU/USD) | 128 | 51,6 % | +0.01 R |
| GBP/JPY | 117 | 48,7 % | -0.23 R |
| USD/CHF | 109 | 56,0 % | -0.03 R |
| ETH/USDT | 107 | 49,5 % | -0.15 R |
| EUR/GBP | 46 | 47,8 % | -0.54 R |
| AUD/USD | 43 | 55,8 % | +0.40 R |
| GBP/USD | 32 | 34,4 % | +0.13 R |
| USD/CAD | 26 | 46,2 % | -0.22 R |
| EUR/JPY | 2 | 50,0 % | -1.07 R |
| BTC/USDT | 1 | 0,0 % | -1.02 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 405 | 51,9 % | -0.06 R |
| 1h | 156 | 49,4 % | -0.15 R |
| 1d | 145 | 51,7 % | +0.06 R |
| 15m | 45 | 53,3 % | +0.04 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 295 | 50,2 % | -0.12 R |
| 2-5 días | 277 | 52,7 % | -0.04 R |
| 1-2 días | 94 | 55,3 % | +0.24 R |
| 12-24 h | 85 | 47,1 % | -0.14 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 305 | 49,5 % | -0.15 R |
| bollinger | 259 | 52,1 % | +0.02 R |
| estocastico | 88 | 63,6 % | +0.18 R |
| fibonacci | 30 | 43,3 % | -0.40 R |
| barrida | 26 | 38,5 % | +0.09 R |
| velas | 24 | 45,8 % | -0.31 R |
| supertrend | 11 | 27,3 % | +0.17 R |
| rsi | 9 | 55,6 % | +0.05 R |
| ruptura | 6 | 66,7 % | +0.30 R |
| order_block | 4 | 75,0 % | +0.48 R |
| divergencia | 2 | 50,0 % | -1.16 R |
| choch | 1 | 100,0 % | -1.09 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 213 | 51,2 % | -0.02 R |
| 00-04 h | 127 | 52,0 % | +0.02 R |
| 12-16 h | 106 | 52,8 % | -0.09 R |
| 16-20 h | 102 | 52,9 % | -0.07 R |
| 20-24 h | 102 | 50,0 % | -0.01 R |
| 08-12 h | 101 | 49,5 % | -0.17 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 314 | 52,9 % | -0.11 R |
| lateral (<20) | 273 | 56,0 % | -0.06 R |
| débil (20-25) | 164 | 40,9 % | +0.08 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 409 | 51,6 % | -0.05 R |
| baja | 185 | 51,9 % | +0.06 R |
| alta | 157 | 50,3 % | -0.16 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 307 | 49,8 % | -0.07 R |
| sin tendencia | 239 | 50,2 % | -0.04 R |
| en contra | 205 | 55,1 % | -0.03 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 524 | 52,5 % | -0.03 R |
| en contra | 223 | 48,9 % | -0.10 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 498 | 52,0 % | -0.03 R |
| a favor | 253 | 50,2 % | -0.09 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 18/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -17.18 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |
| 04/02 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -7.83 % |
| 19/01 09:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -7.50 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**141 señales** del 28/10/2026 al 07/12/2026. Acierto (precio a favor al vencer): **53,9 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 93 | 52,7 % | -0.46 R |
| 52-55 % | 40 | 55,0 % | +0.04 R |
| 55-58 % | 8 | 62,5 % | -0.03 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.55 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 25 | 44,0 % | -0.30 R |
| USD/CHF | 15 | 53,3 % | -0.02 R |
| XRP/USDT | 8 | 37,5 % | -0.78 R |
| EUR/GBP | 7 | 57,1 % | -0.29 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| GBP/JPY | 6 | 50,0 % | -0.79 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 77 | 59,7 % | -0.23 R |
| 15m | 49 | 53,1 % | -0.26 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 106 | 54,7 % | -0.20 R |
| 30-59 min | 23 | 52,2 % | -0.75 R |
| 2-4 h | 12 | 50,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 40 | 35,0 % | -0.55 R |
| soportes | 38 | 65,8 % | -0.22 R |
| estocastico | 21 | 57,1 % | -0.20 R |
| barrida | 17 | 47,1 % | -0.16 R |
| rsi | 11 | 54,5 % | -0.53 R |
| fibonacci | 10 | 70,0 % | -0.03 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 00-04 h | 38 | 65,8 % | -0.26 R |
| 08-12 h | 38 | 57,9 % | -0.12 R |
| 20-24 h | 21 | 42,9 % | -0.27 R |
| 04-08 h | 19 | 42,1 % | -0.37 R |
| 12-16 h | 13 | 53,8 % | -0.81 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 61 | 47,5 % | -0.15 R |
| lateral (<20) | 47 | 63,8 % | -0.39 R |
| débil (20-25) | 33 | 51,5 % | -0.43 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 80 | 52,5 % | -0.40 R |
| alta | 34 | 52,9 % | -0.37 R |
| baja | 27 | 59,3 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 51 | 54,9 % | -0.35 R |
| sin tendencia | 51 | 58,8 % | -0.20 R |
| en contra | 39 | 46,2 % | -0.34 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 98 | 49,0 % | -0.37 R |
| en contra | 43 | 65,1 % | -0.11 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 95 | 49,5 % | -0.35 R |
| a favor | 46 | 63,0 % | -0.15 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 05/12 22:15 | XRP/USDT | 5m | VENDER | 50 min | bollinger | -0.52 % |
| 14/11 18:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi+bollinger | -0.51 % |
| 16/11 22:50 | XRP/USDT | 5m | VENDER | 50 min | estocastico | -0.43 % |
| 09/11 09:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi | -0.38 % |
| 25/11 22:00 | BTC/USDT | 1h | VENDER | 120 min | bollinger | -0.37 % |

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
