# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**472 señales** del 17/09/2025 al 08/12/2026. Acierto (precio a favor al vencer): **50,6 %** · resultado medio con SL/TP tras costes: **-0.20 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 297 | 51,5 % | -0.18 R |
| 52-55 % | 156 | 48,7 % | -0.18 R |
| 55-58 % | 19 | 52,6 % | -0.69 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/GBP | 98 | 51,0 % | -0.08 R |
| EUR/JPY | 91 | 52,7 % | -0.42 R |
| SOL/USDT | 58 | 44,8 % | -0.20 R |
| GBP/JPY | 57 | 57,9 % | -0.13 R |
| USD/JPY | 48 | 56,2 % | -0.06 R |
| BTC/USDT | 32 | 43,8 % | -0.54 R |
| Oro (XAU/USD) | 26 | 46,2 % | -0.38 R |
| XRP/USDT | 18 | 50,0 % | +0.70 R |
| ETH/USDT | 14 | 42,9 % | -0.26 R |
| GBP/USD | 10 | 50,0 % | -0.36 R |
| USD/CHF | 9 | 66,7 % | -0.06 R |
| USD/CAD | 5 | 40,0 % | +0.47 R |
| EUR/USD | 4 | 25,0 % | -1.17 R |
| AUD/USD | 2 | 0,0 % | -1.15 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 201 | 47,8 % | -0.11 R |
| 15m | 122 | 54,9 % | -0.35 R |
| 5m | 112 | 49,1 % | -0.28 R |
| 4h | 37 | 56,8 % | -0.01 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 250 | 48,4 % | -0.15 R |
| 1-2 h | 168 | 51,8 % | -0.20 R |
| 30-59 min | 54 | 57,4 % | -0.47 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 154 | 48,1 % | -0.15 R |
| estocastico | 129 | 51,9 % | -0.29 R |
| fibonacci | 50 | 60,0 % | -0.08 R |
| velas | 37 | 56,8 % | -0.01 R |
| soportes | 36 | 55,6 % | -0.45 R |
| barrida | 23 | 60,9 % | +0.36 R |
| bos | 20 | 40,0 % | -0.47 R |
| ruptura | 9 | 33,3 % | -0.26 R |
| divergencia | 9 | 33,3 % | +0.02 R |
| fvg | 7 | 42,9 % | -0.91 R |
| rsi | 7 | 0,0 % | -1.07 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 107 | 47,7 % | -0.24 R |
| 16-20 h | 90 | 54,4 % | -0.06 R |
| 08-12 h | 81 | 50,6 % | -0.20 R |
| 04-08 h | 70 | 48,6 % | -0.23 R |
| 00-04 h | 62 | 54,8 % | -0.24 R |
| 20-24 h | 62 | 48,4 % | -0.28 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 221 | 49,8 % | -0.28 R |
| lateral (<20) | 159 | 51,6 % | -0.18 R |
| débil (20-25) | 92 | 51,1 % | -0.06 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 255 | 50,2 % | -0.11 R |
| alta | 123 | 46,3 % | -0.31 R |
| baja | 94 | 57,4 % | -0.32 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 187 | 55,1 % | -0.17 R |
| sin tendencia | 176 | 48,3 % | -0.19 R |
| en contra | 109 | 46,8 % | -0.27 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 333 | 49,8 % | -0.18 R |
| en contra | 136 | 53,7 % | -0.24 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 319 | 51,7 % | -0.17 R |
| a favor | 153 | 48,4 % | -0.27 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 05:25 | BTC/USDT | 5m | COMPRAR | 100 min | estocastico | -4.64 % |
| 03/12 06:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -3.19 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 03/12 15:00 | BTC/USDT | 5m | VENDER | 100 min | estocastico | -2.97 % |
| 03/12 06:05 | ETH/USDT | 5m | COMPRAR | 75 min | rsi | -2.83 % |
| 03/12 10:25 | ETH/USDT | 5m | COMPRAR | 75 min | rsi | -2.20 % |
| 03/12 15:20 | ETH/USDT | 5m | VENDER | 75 min | rsi | -2.09 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 20/11 22:05 | Oro (XAU/USD) | 5m | VENDER | 100 min | fibonacci | -1.74 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**799 señales** del 01/02/2021 al 07/12/2026. Acierto (precio a favor al vencer): **50,8 %** · resultado medio con SL/TP tras costes: **-0.05 R** · no se distingue del azar todavía (z = 0.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **débil (20-25)** | falla | 36,9 % en 84 | después 44,0 % en 84 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 487 | 50,5 % | -0.08 R |
| 52-55 % | 263 | 51,7 % | -0.01 R |
| 55-58 % | 47 | 48,9 % | +0.05 R |
| ≥58 % | 2 | 50,0 % | -0.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 159 | 50,3 % | -0.08 R |
| SOL/USDT | 144 | 57,6 % | +0.12 R |
| Oro (XAU/USD) | 121 | 52,9 % | -0.00 R |
| ETH/USDT | 119 | 47,9 % | -0.19 R |
| GBP/JPY | 84 | 47,6 % | -0.23 R |
| AUD/USD | 51 | 49,0 % | +0.15 R |
| EUR/GBP | 49 | 55,1 % | -0.24 R |
| GBP/USD | 46 | 39,1 % | +0.15 R |
| USD/CAD | 18 | 50,0 % | +0.03 R |
| EUR/JPY | 7 | 42,9 % | -0.54 R |
| USD/JPY | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 487 | 50,9 % | -0.06 R |
| 1d | 144 | 52,8 % | +0.06 R |
| 1h | 137 | 47,4 % | -0.16 R |
| 15m | 31 | 54,8 % | +0.10 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 299 | 48,2 % | -0.14 R |
| 2-5 días | 275 | 54,9 % | +0.02 R |
| 12-24 h | 131 | 44,3 % | -0.17 R |
| 1-2 días | 94 | 56,4 % | +0.20 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 393 | 49,9 % | -0.13 R |
| bollinger | 215 | 53,0 % | +0.05 R |
| estocastico | 84 | 58,3 % | +0.01 R |
| barrida | 29 | 41,4 % | -0.00 R |
| fibonacci | 28 | 50,0 % | -0.29 R |
| supertrend | 21 | 33,3 % | +0.30 R |
| velas | 15 | 53,3 % | -0.00 R |
| ruptura | 11 | 36,4 % | -0.32 R |
| rsi | 10 | 60,0 % | +0.33 R |
| choch | 3 | 33,3 % | -1.07 R |
| order_block | 3 | 66,7 % | +0.31 R |
| divergencia | 1 | 100,0 % | -1.22 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 224 | 51,3 % | -0.01 R |
| 00-04 h | 138 | 52,2 % | +0.06 R |
| 20-24 h | 116 | 48,3 % | -0.12 R |
| 08-12 h | 114 | 47,4 % | -0.12 R |
| 12-16 h | 112 | 49,1 % | -0.07 R |
| 16-20 h | 95 | 56,8 % | -0.07 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 324 | 50,3 % | -0.12 R |
| lateral (<20) | 307 | 57,0 % | -0.02 R |
| débil (20-25) | 168 | 40,5 % | +0.04 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 425 | 49,9 % | -0.09 R |
| baja | 215 | 54,0 % | +0.10 R |
| alta | 159 | 49,1 % | -0.12 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 319 | 49,8 % | -0.08 R |
| sin tendencia | 245 | 49,4 % | -0.02 R |
| en contra | 235 | 53,6 % | -0.02 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 543 | 53,0 % | -0.01 R |
| en contra | 254 | 46,1 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 516 | 51,7 % | -0.00 R |
| a favor | 283 | 49,1 % | -0.13 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 18/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -17.18 % |
| 03/06 06:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -15.72 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 09/06 14:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -9.45 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**145 señales** del 28/10/2026 al 08/12/2026. Acierto (precio a favor al vencer): **53,1 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 95 | 52,6 % | -0.44 R |
| 52-55 % | 41 | 53,7 % | -0.02 R |
| 55-58 % | 9 | 55,6 % | -0.16 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 15 | 53,3 % | -0.10 R |
| XRP/USDT | 10 | 30,0 % | -0.87 R |
| EUR/GBP | 7 | 57,1 % | -0.29 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| GBP/JPY | 6 | 50,0 % | -0.86 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |
| Oro (XAU/USD) | 3 | 66,7 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 80 | 58,8 % | -0.24 R |
| 15m | 49 | 53,1 % | -0.27 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 1 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 109 | 54,1 % | -0.22 R |
| 30-59 min | 23 | 52,2 % | -0.68 R |
| 2-4 h | 13 | 46,2 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 40 | 35,0 % | -0.52 R |
| soportes | 39 | 64,1 % | -0.22 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| barrida | 19 | 42,1 % | -0.32 R |
| rsi | 11 | 54,5 % | -0.53 R |
| fibonacci | 10 | 70,0 % | -0.15 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 39 | 59,0 % | -0.10 R |
| 00-04 h | 38 | 65,8 % | -0.28 R |
| 20-24 h | 23 | 39,1 % | -0.31 R |
| 04-08 h | 19 | 42,1 % | -0.37 R |
| 12-16 h | 14 | 50,0 % | -0.84 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 62 | 48,4 % | -0.13 R |
| lateral (<20) | 48 | 62,5 % | -0.41 R |
| débil (20-25) | 35 | 48,6 % | -0.45 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 83 | 51,8 % | -0.38 R |
| alta | 35 | 51,4 % | -0.39 R |
| baja | 27 | 59,3 % | +0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 54 | 51,9 % | -0.39 R |
| sin tendencia | 51 | 58,8 % | -0.20 R |
| en contra | 40 | 47,5 % | -0.31 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 101 | 48,5 % | -0.37 R |
| en contra | 44 | 63,6 % | -0.14 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 99 | 48,5 % | -0.36 R |
| a favor | 46 | 63,0 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 00:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.38 % |
| 05/12 08:20 | XRP/USDT | 5m | VENDER | 75 min | barrida | -1.60 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 30 min | bollinger | -1.17 % |
| 25/11 09:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -0.90 % |
| 08/12 21:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -0.70 % |
| 24/11 05:10 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -0.61 % |
| 05/12 22:15 | XRP/USDT | 5m | VENDER | 50 min | bollinger | -0.52 % |
| 14/11 18:00 | BTC/USDT | 1h | COMPRAR | 60 min | rsi+bollinger | -0.51 % |
| 16/11 22:50 | XRP/USDT | 5m | VENDER | 50 min | estocastico | -0.43 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**63 señales** del 28/10/2026 al 07/12/2026. Acierto (precio a favor al vencer): **44,4 %** · resultado medio con SL/TP tras costes: **-0.15 R** · no se distingue del azar todavía (z = -0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 34 | 47,1 % | -0.09 R |
| 52-55 % | 29 | 41,4 % | -0.23 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 20 | 50,0 % | -0.12 R |
| USD/CHF | 19 | 42,1 % | +0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/JPY | 7 | 42,9 % | -0.79 R |
| EUR/GBP | 7 | 57,1 % | -0.31 R |
| GBP/USD | 2 | 100,0 % | +1.40 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 43 | 41,9 % | -0.14 R |
| 1h | 14 | 57,1 % | -0.31 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 31 | 38,7 % | -0.23 R |
| 4-12 h | 18 | 44,4 % | -0.26 R |
| 12-24 h | 8 | 50,0 % | -0.42 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 29 | 44,8 % | -0.19 R |
| estocastico | 24 | 45,8 % | -0.09 R |
| soportes | 10 | 40,0 % | -0.27 R |
| barrida | 4 | 75,0 % | +0.19 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 13 | 53,8 % | +0.30 R |
| 12-16 h | 12 | 33,3 % | -0.53 R |
| 20-24 h | 12 | 58,3 % | +0.08 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 16-20 h | 9 | 44,4 % | +0.11 R |
| 04-08 h | 8 | 50,0 % | +0.26 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 41 | 41,5 % | -0.14 R |
| lateral (<20) | 13 | 69,2 % | -0.04 R |
| débil (20-25) | 9 | 22,2 % | -0.32 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 45 | 40,0 % | -0.11 R |
| alta | 14 | 42,9 % | -0.41 R |
| baja | 4 | 100,0 % | +0.17 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| a favor | 15 | 66,7 % | +0.58 R |
| en contra | 15 | 66,7 % | +0.22 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 55 | 40,0 % | -0.32 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 52 | 42,3 % | -0.23 R |
| a favor | 11 | 54,5 % | +0.24 R |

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
