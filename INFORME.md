# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**547 señales** del 17/09/2025 al 09/12/2026. Acierto (precio a favor al vencer): **49,4 %** · resultado medio con SL/TP tras costes: **-0.21 R** · no se distingue del azar todavía (z = -0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 349 | 49,0 % | -0.26 R |
| 52-55 % | 168 | 50,0 % | -0.04 R |
| 55-58 % | 27 | 51,9 % | -0.66 R |
| ≥58 % | 3 | 33,3 % | -0.50 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 91 | 46,2 % | -0.19 R |
| USD/JPY | 84 | 57,1 % | -0.10 R |
| EUR/GBP | 60 | 40,0 % | -0.40 R |
| EUR/JPY | 59 | 49,2 % | -0.20 R |
| Oro (XAU/USD) | 54 | 53,7 % | -0.55 R |
| BTC/USDT | 49 | 55,1 % | -0.35 R |
| GBP/JPY | 46 | 52,2 % | -0.03 R |
| ETH/USDT | 36 | 36,1 % | -0.35 R |
| USD/CHF | 28 | 50,0 % | +0.13 R |
| XRP/USDT | 21 | 57,1 % | +0.44 R |
| GBP/USD | 10 | 50,0 % | -0.36 R |
| EUR/USD | 5 | 20,0 % | -0.37 R |
| USD/CAD | 3 | 66,7 % | -0.20 R |
| AUD/USD | 1 | 0,0 % | -1.11 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 191 | 50,8 % | -0.20 R |
| 1h | 167 | 44,9 % | -0.21 R |
| 15m | 102 | 49,0 % | -0.11 R |
| 4h | 87 | 55,2 % | -0.38 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 260 | 47,7 % | -0.28 R |
| 1-2 h | 257 | 50,2 % | -0.16 R |
| 30-59 min | 30 | 56,7 % | -0.02 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 155 | 43,9 % | -0.25 R |
| estocastico | 148 | 45,9 % | -0.34 R |
| soportes | 75 | 52,0 % | -0.47 R |
| velas | 52 | 59,6 % | -0.09 R |
| barrida | 47 | 61,7 % | +0.24 R |
| fibonacci | 36 | 52,8 % | -0.07 R |
| bos | 17 | 58,8 % | +0.10 R |
| rsi | 10 | 40,0 % | -0.06 R |
| divergencia | 6 | 33,3 % | +0.22 R |
| fvg | 4 | 50,0 % | +0.65 R |
| ruptura | 3 | 0,0 % | -1.19 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 116 | 55,2 % | -0.15 R |
| 12-16 h | 107 | 41,1 % | -0.35 R |
| 08-12 h | 86 | 52,3 % | -0.11 R |
| 00-04 h | 81 | 55,6 % | -0.35 R |
| 04-08 h | 81 | 44,4 % | -0.02 R |
| 20-24 h | 76 | 47,4 % | -0.30 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 231 | 50,2 % | -0.22 R |
| lateral (<20) | 203 | 48,8 % | -0.23 R |
| débil (20-25) | 113 | 48,7 % | -0.16 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 270 | 47,0 % | -0.18 R |
| alta | 140 | 45,7 % | -0.20 R |
| baja | 137 | 57,7 % | -0.29 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 239 | 51,0 % | -0.24 R |
| sin tendencia | 188 | 48,9 % | -0.21 R |
| en contra | 120 | 46,7 % | -0.16 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 402 | 47,5 % | -0.24 R |
| en contra | 141 | 54,6 % | -0.14 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 380 | 49,7 % | -0.27 R |
| a favor | 167 | 48,5 % | -0.08 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 05:25 | BTC/USDT | 5m | COMPRAR | 100 min | estocastico | -4.64 % |
| 03/12 14:20 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -4.04 % |
| 03/12 14:55 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -3.25 % |
| 03/12 06:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -3.19 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 06/12 13:15 | XRP/USDT | 5m | VENDER | 75 min | barrida | -2.61 % |
| 03/12 05:50 | ETH/USDT | 5m | COMPRAR | 100 min | estocastico | -2.59 % |
| 03/12 10:25 | ETH/USDT | 5m | COMPRAR | 75 min | rsi | -2.20 % |
| 03/12 12:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -2.13 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**787 señales** del 01/02/2021 al 08/12/2026. Acierto (precio a favor al vencer): **50,7 %** · resultado medio con SL/TP tras costes: **-0.07 R** · no se distingue del azar todavía (z = 0.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 487 | 51,3 % | -0.11 R |
| 52-55 % | 254 | 49,6 % | -0.00 R |
| 55-58 % | 42 | 47,6 % | -0.06 R |
| ≥58 % | 4 | 75,0 % | -0.56 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 167 | 53,3 % | -0.08 R |
| SOL/USDT | 142 | 56,3 % | +0.04 R |
| Oro (XAU/USD) | 120 | 54,2 % | +0.00 R |
| ETH/USDT | 106 | 45,3 % | -0.21 R |
| GBP/JPY | 70 | 44,3 % | -0.23 R |
| EUR/GBP | 64 | 54,7 % | -0.18 R |
| GBP/USD | 55 | 41,8 % | +0.09 R |
| AUD/USD | 35 | 54,3 % | +0.25 R |
| USD/CAD | 14 | 42,9 % | -0.03 R |
| EUR/JPY | 10 | 20,0 % | -1.07 R |
| EUR/USD | 3 | 33,3 % | -1.03 R |
| USD/JPY | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 500 | 50,6 % | -0.10 R |
| 1d | 142 | 53,5 % | +0.05 R |
| 1h | 128 | 48,4 % | -0.09 R |
| 15m | 17 | 47,1 % | -0.18 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 287 | 55,1 % | -0.04 R |
| 4-12 h | 265 | 47,2 % | -0.16 R |
| 12-24 h | 146 | 47,9 % | -0.12 R |
| 1-2 días | 89 | 51,7 % | +0.14 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 411 | 51,1 % | -0.13 R |
| bollinger | 182 | 48,9 % | -0.01 R |
| estocastico | 88 | 62,5 % | -0.02 R |
| barrida | 37 | 45,9 % | -0.03 R |
| fibonacci | 35 | 45,7 % | -0.32 R |
| supertrend | 21 | 33,3 % | +0.30 R |
| velas | 12 | 41,7 % | -0.18 R |
| ruptura | 6 | 66,7 % | +0.30 R |
| choch | 5 | 20,0 % | -1.07 R |
| order_block | 3 | 66,7 % | +0.31 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 222 | 50,0 % | -0.05 R |
| 00-04 h | 140 | 52,9 % | +0.00 R |
| 12-16 h | 122 | 50,0 % | -0.12 R |
| 08-12 h | 116 | 52,6 % | -0.15 R |
| 20-24 h | 101 | 45,5 % | -0.10 R |
| 16-20 h | 86 | 53,5 % | -0.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 317 | 51,1 % | -0.10 R |
| lateral (<20) | 294 | 55,1 % | -0.04 R |
| débil (20-25) | 176 | 42,6 % | -0.08 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 417 | 49,9 % | -0.15 R |
| baja | 214 | 52,8 % | +0.07 R |
| alta | 156 | 50,0 % | -0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 319 | 49,8 % | -0.08 R |
| sin tendencia | 245 | 47,8 % | -0.12 R |
| en contra | 223 | 55,2 % | -0.02 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 527 | 52,0 % | -0.06 R |
| en contra | 258 | 48,1 % | -0.11 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 500 | 52,0 % | -0.05 R |
| a favor | 287 | 48,4 % | -0.12 R |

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
**151 señales** del 28/10/2026 al 10/12/2026. Acierto (precio a favor al vencer): **52,3 %** · resultado medio con SL/TP tras costes: **-0.29 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 99 | 51,5 % | -0.41 R |
| 52-55 % | 42 | 54,8 % | -0.00 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 16 | 50,0 % | -0.16 R |
| XRP/USDT | 11 | 27,3 % | -0.72 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| GBP/JPY | 7 | 57,1 % | -0.67 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 81 | 58,0 % | -0.23 R |
| 15m | 52 | 53,8 % | -0.25 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 112 | 54,5 % | -0.22 R |
| 30-59 min | 24 | 50,0 % | -0.63 R |
| 2-4 h | 15 | 40,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| barrida | 20 | 40,0 % | -0.37 R |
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
| 08-12 h | 40 | 57,5 % | -0.13 R |
| 00-04 h | 39 | 66,7 % | -0.26 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 20 | 40,0 % | -0.37 R |
| 12-16 h | 14 | 50,0 % | -0.84 R |
| 16-20 h | 13 | 38,5 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 63 | 49,2 % | -0.11 R |
| lateral (<20) | 53 | 58,5 % | -0.39 R |
| débil (20-25) | 35 | 48,6 % | -0.45 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 85 | 50,6 % | -0.39 R |
| alta | 39 | 51,3 % | -0.31 R |
| baja | 27 | 59,3 % | +0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 58 | 50,0 % | -0.38 R |
| sin tendencia | 52 | 57,7 % | -0.18 R |
| en contra | 41 | 48,8 % | -0.29 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 105 | 47,6 % | -0.36 R |
| en contra | 46 | 63,0 % | -0.12 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 103 | 47,6 % | -0.34 R |
| a favor | 48 | 62,5 % | -0.18 R |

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
**67 señales** del 28/10/2026 al 09/12/2026. Acierto (precio a favor al vencer): **43,3 %** · resultado medio con SL/TP tras costes: **-0.13 R** · no se distingue del azar todavía (z = -1.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 16,7 % en 30 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 37 | 45,9 % | -0.06 R |
| 52-55 % | 30 | 40,0 % | -0.23 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 20 | 50,0 % | -0.12 R |
| USD/CHF | 20 | 40,0 % | +0.31 R |
| GBP/JPY | 9 | 44,4 % | -0.55 R |
| EUR/GBP | 7 | 57,1 % | -0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +1.40 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 45 | 42,2 % | -0.14 R |
| 1h | 16 | 50,0 % | -0.22 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 32 | 37,5 % | -0.23 R |
| 4-12 h | 19 | 47,4 % | -0.26 R |
| 12-24 h | 10 | 40,0 % | -0.25 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 30 | 46,7 % | -0.19 R |
| estocastico | 25 | 44,0 % | -0.09 R |
| soportes | 11 | 36,4 % | -0.15 R |
| barrida | 5 | 60,0 % | +0.19 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 20-24 h | 13 | 53,8 % | +0.08 R |
| 08-12 h | 13 | 53,8 % | +0.35 R |
| 12-16 h | 12 | 33,3 % | -0.53 R |
| 16-20 h | 11 | 45,5 % | +0.11 R |
| 04-08 h | 9 | 44,4 % | +0.26 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 43 | 39,5 % | -0.14 R |
| lateral (<20) | 14 | 71,4 % | +0.03 R |
| débil (20-25) | 10 | 20,0 % | -0.32 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 47 | 40,4 % | -0.08 R |
| alta | 15 | 40,0 % | -0.41 R |
| baja | 5 | 80,0 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| a favor | 18 | 61,1 % | +0.60 R |
| en contra | 16 | 62,5 % | +0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 59 | 39,0 % | -0.32 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 56 | 41,1 % | -0.23 R |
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
