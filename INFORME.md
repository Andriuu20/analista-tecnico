# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**783 señales** del 17/09/2025 al 03/12/2026. Acierto (precio a favor al vencer): **50,3 %** · resultado medio con SL/TP tras costes: **-0.19 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **baja** | acierta | 60,6 % en 94 | después 52,1 % en 73 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 492 | 51,2 % | -0.17 R |
| 52-55 % | 235 | 47,7 % | -0.22 R |
| 55-58 % | 45 | 55,6 % | -0.12 R |
| ≥58 % | 11 | 45,5 % | -0.56 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 154 | 44,2 % | -0.30 R |
| EUR/GBP | 133 | 51,1 % | -0.14 R |
| ETH/USDT | 105 | 54,3 % | -0.04 R |
| SOL/USDT | 85 | 52,9 % | -0.37 R |
| BTC/USDT | 74 | 43,2 % | -0.23 R |
| USD/JPY | 56 | 62,5 % | +0.02 R |
| GBP/JPY | 53 | 54,7 % | -0.20 R |
| USD/CHF | 43 | 48,8 % | -0.23 R |
| XRP/USDT | 41 | 41,5 % | -0.28 R |
| Oro (XAU/USD) | 28 | 57,1 % | -0.11 R |
| GBP/USD | 10 | 50,0 % | -0.22 R |
| AUD/USD | 1 | 100,0 % | +2.78 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 284 | 49,6 % | -0.16 R |
| 5m | 222 | 52,7 % | -0.22 R |
| 15m | 221 | 45,7 % | -0.26 R |
| 4h | 56 | 62,5 % | +0.02 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 359 | 51,5 % | -0.16 R |
| 1-2 h | 283 | 52,3 % | -0.19 R |
| 30-59 min | 141 | 43,3 % | -0.27 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 273 | 50,2 % | -0.18 R |
| estocastico | 267 | 50,6 % | -0.20 R |
| fibonacci | 65 | 46,2 % | -0.30 R |
| velas | 58 | 60,3 % | -0.02 R |
| soportes | 46 | 39,1 % | -0.31 R |
| macd | 25 | 40,0 % | -0.23 R |
| barrida | 20 | 65,0 % | +0.17 R |
| bos | 16 | 50,0 % | -0.21 R |
| rsi | 13 | 53,8 % | -0.35 R |
| fvg | 6 | 50,0 % | -1.19 R |
| divergencia | 3 | 33,3 % | +0.21 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 169 | 52,7 % | -0.32 R |
| 16-20 h | 164 | 49,4 % | -0.06 R |
| 08-12 h | 127 | 46,5 % | -0.17 R |
| 04-08 h | 109 | 53,2 % | -0.03 R |
| 20-24 h | 108 | 45,4 % | -0.23 R |
| 00-04 h | 106 | 54,7 % | -0.35 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 351 | 49,6 % | -0.19 R |
| lateral (<20) | 272 | 48,5 % | -0.22 R |
| débil (20-25) | 160 | 55,0 % | -0.13 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 421 | 50,8 % | -0.18 R |
| alta | 195 | 43,6 % | -0.24 R |
| baja | 167 | 56,9 % | -0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 340 | 50,6 % | -0.19 R |
| sin tendencia | 285 | 51,6 % | -0.13 R |
| en contra | 158 | 47,5 % | -0.30 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 583 | 51,3 % | -0.13 R |
| en contra | 192 | 48,4 % | -0.36 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 550 | 51,5 % | -0.15 R |
| a favor | 233 | 47,6 % | -0.29 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 27/11 14:20 | BTC/USDT | 5m | COMPRAR | 100 min | bollinger | -3.80 % |
| 20/11 15:55 | XRP/USDT | 5m | COMPRAR | 100 min | fibonacci | -3.00 % |
| 27/11 01:50 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -2.08 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 29/11 12:40 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -1.93 % |
| 19/11 15:20 | XRP/USDT | 5m | COMPRAR | 100 min | fibonacci | -1.93 % |
| 29/11 20:50 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -1.92 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 22/11 09:00 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -1.66 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**801 señales** del 08/12/2020 al 01/12/2026. Acierto (precio a favor al vencer): **51,6 %** · resultado medio con SL/TP tras costes: **-0.08 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 466 | 51,1 % | -0.09 R |
| 52-55 % | 278 | 52,2 % | -0.05 R |
| 55-58 % | 56 | 53,6 % | -0.12 R |
| ≥58 % | 1 | 0,0 % | -1.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| Oro (XAU/USD) | 143 | 53,8 % | +0.08 R |
| SOL/USDT | 126 | 57,9 % | +0.07 R |
| USD/CHF | 119 | 53,8 % | +0.01 R |
| ETH/USDT | 111 | 46,8 % | -0.30 R |
| GBP/JPY | 108 | 48,1 % | -0.20 R |
| EUR/GBP | 61 | 47,5 % | -0.45 R |
| AUD/USD | 39 | 51,3 % | +0.04 R |
| GBP/USD | 37 | 37,8 % | +0.03 R |
| USD/CAD | 34 | 58,8 % | -0.03 R |
| USD/JPY | 13 | 61,5 % | +0.30 R |
| EUR/JPY | 7 | 42,9 % | -0.77 R |
| BTC/USDT | 2 | 50,0 % | +0.23 R |
| XRP/USDT | 1 | 0,0 % | -1.01 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 422 | 50,9 % | -0.11 R |
| 1h | 172 | 49,4 % | -0.16 R |
| 1d | 161 | 54,0 % | +0.11 R |
| 15m | 46 | 56,5 % | -0.15 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 314 | 55,4 % | -0.01 R |
| 4-12 h | 310 | 49,0 % | -0.15 R |
| 12-24 h | 93 | 46,2 % | -0.26 R |
| 1-2 días | 84 | 52,4 % | +0.15 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 350 | 49,1 % | -0.12 R |
| bollinger | 256 | 52,7 % | -0.02 R |
| estocastico | 76 | 64,5 % | +0.00 R |
| velas | 32 | 59,4 % | -0.05 R |
| barrida | 30 | 43,3 % | -0.02 R |
| fibonacci | 18 | 38,9 % | -0.34 R |
| rsi | 14 | 50,0 % | -0.37 R |
| supertrend | 12 | 25,0 % | +0.06 R |
| bos | 10 | 50,0 % | +0.15 R |
| choch | 7 | 42,9 % | -0.77 R |
| medias | 3 | 100,0 % | +0.83 R |
| divergencia | 2 | 50,0 % | -1.16 R |
| order_block | 2 | 50,0 % | -0.02 R |
| ruptura | 2 | 50,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 239 | 53,6 % | -0.00 R |
| 00-04 h | 126 | 53,2 % | +0.05 R |
| 08-12 h | 111 | 46,8 % | -0.19 R |
| 20-24 h | 111 | 50,5 % | -0.15 R |
| 16-20 h | 109 | 52,3 % | -0.16 R |
| 12-16 h | 105 | 50,5 % | -0.11 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 339 | 49,0 % | -0.11 R |
| lateral (<20) | 290 | 59,3 % | -0.10 R |
| débil (20-25) | 172 | 43,6 % | +0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 458 | 51,1 % | -0.10 R |
| baja | 179 | 53,6 % | -0.02 R |
| alta | 164 | 50,6 % | -0.07 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 325 | 49,5 % | -0.11 R |
| sin tendencia | 264 | 51,9 % | -0.03 R |
| en contra | 212 | 54,2 % | -0.08 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 555 | 52,3 % | -0.06 R |
| en contra | 243 | 50,2 % | -0.10 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 516 | 52,7 % | -0.06 R |
| a favor | 285 | 49,5 % | -0.10 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |
| 04/02 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -7.83 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 07/08 14:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -5.94 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**132 señales** del 28/10/2026 al 02/12/2026. Acierto (precio a favor al vencer): **53,0 %** · resultado medio con SL/TP tras costes: **-0.31 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 89 | 51,7 % | -0.46 R |
| 52-55 % | 36 | 52,8 % | -0.02 R |
| 55-58 % | 7 | 71,4 % | +0.13 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 31 | 41,9 % | -0.53 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 24 | 45,8 % | -0.37 R |
| USD/CHF | 13 | 46,2 % | -0.24 R |
| EUR/GBP | 7 | 57,1 % | -0.29 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| XRP/USDT | 6 | 50,0 % | -0.67 R |
| GBP/JPY | 4 | 25,0 % | -1.17 R |
| SOL/USDT | 4 | 50,0 % | -0.31 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 74 | 62,2 % | -0.22 R |
| 15m | 43 | 46,5 % | -0.33 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 101 | 54,5 % | -0.20 R |
| 30-59 min | 20 | 50,0 % | -0.71 R |
| 2-4 h | 11 | 45,5 % | -0.54 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 38 | 65,8 % | -0.22 R |
| bollinger | 37 | 32,4 % | -0.52 R |
| estocastico | 20 | 60,0 % | -0.23 R |
| barrida | 14 | 42,9 % | -0.31 R |
| rsi | 11 | 54,5 % | -0.53 R |
| fibonacci | 8 | 62,5 % | -0.12 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 00-04 h | 36 | 66,7 % | -0.31 R |
| 08-12 h | 33 | 54,5 % | -0.15 R |
| 20-24 h | 20 | 45,0 % | -0.22 R |
| 04-08 h | 19 | 42,1 % | -0.32 R |
| 12-16 h | 12 | 50,0 % | -0.94 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 59 | 45,8 % | -0.18 R |
| lateral (<20) | 42 | 64,3 % | -0.33 R |
| débil (20-25) | 31 | 51,6 % | -0.52 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 76 | 51,3 % | -0.42 R |
| alta | 32 | 50,0 % | -0.38 R |
| baja | 24 | 62,5 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 48 | 56,2 % | -0.31 R |
| sin tendencia | 48 | 58,3 % | -0.21 R |
| en contra | 36 | 41,7 % | -0.43 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 93 | 49,5 % | -0.38 R |
| en contra | 39 | 61,5 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 91 | 49,5 % | -0.33 R |
| a favor | 41 | 61,0 % | -0.26 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 14/11 18:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi+bollinger | -0.51 % |
| 16/11 22:50 | XRP/USDT | 5m | VENDER | 50 min | estocastico | -0.43 % |
| 09/11 09:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi | -0.38 % |
| 25/11 22:00 | BTC/USDT | 1h | VENDER | 120 min | bollinger | -0.37 % |
| 24/11 05:10 | BTC/USDT | 5m | VENDER | 100 min | estocastico | -0.36 % |
| 19/11 09:35 | BTC/USDT | 5m | VENDER | 100 min | fibonacci | -0.34 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**56 señales** del 28/10/2026 al 29/11/2026. Acierto (precio a favor al vencer): **41,1 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = -1.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 29 | 41,4 % | -0.31 R |
| 52-55 % | 27 | 40,7 % | -0.26 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 19 | 47,4 % | -0.07 R |
| USD/CHF | 18 | 44,4 % | -0.13 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| EUR/GBP | 5 | 40,0 % | -0.75 R |
| GBP/JPY | 4 | 25,0 % | -0.56 R |
| GBP/USD | 2 | 100,0 % | +1.40 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 41 | 41,5 % | -0.34 R |
| 1h | 9 | 44,4 % | -0.34 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 29 | 37,9 % | -0.33 R |
| 4-12 h | 16 | 37,5 % | -0.39 R |
| 1-2 días | 6 | 66,7 % | +0.31 R |
| 12-24 h | 5 | 40,0 % | -0.09 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 27 | 40,7 % | -0.26 R |
| estocastico | 22 | 45,5 % | -0.20 R |
| soportes | 7 | 28,6 % | -1.06 R |
| barrida | 4 | 75,0 % | +0.19 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 12 | 33,3 % | -0.53 R |
| 20-24 h | 10 | 50,0 % | +0.22 R |
| 08-12 h | 9 | 55,6 % | +0.19 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 16-20 h | 9 | 44,4 % | -0.28 R |
| 04-08 h | 7 | 42,9 % | +0.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 39 | 41,0 % | -0.38 R |
| lateral (<20) | 9 | 66,7 % | +0.28 R |
| débil (20-25) | 8 | 12,5 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 40 | 35,0 % | -0.17 R |
| alta | 12 | 41,7 % | -1.04 R |
| baja | 4 | 100,0 % | +0.56 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| en contra | 13 | 69,2 % | +0.10 R |
| a favor | 10 | 60,0 % | +0.66 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 49 | 34,7 % | -0.47 R |
| en contra | 4 | 75,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 46 | 37,0 % | -0.39 R |
| a favor | 10 | 60,0 % | +0.26 R |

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
