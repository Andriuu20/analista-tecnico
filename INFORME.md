# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**603 señales** del 17/09/2025 al 30/11/2026. Acierto (precio a favor al vencer): **50,7 %** · resultado medio con SL/TP tras costes: **-0.17 R** · no se distingue del azar todavía (z = 0.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| dia = **jue** | acierta | 62,0 % en 71 | después 56,1 % en 66 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 423 | 53,0 % | -0.15 R |
| 52-55 % | 156 | 46,2 % | -0.19 R |
| 55-58 % | 14 | 42,9 % | -0.35 R |
| ≥58 % | 10 | 40,0 % | -0.72 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 164 | 47,0 % | -0.20 R |
| USD/CHF | 65 | 52,3 % | -0.09 R |
| Oro (XAU/USD) | 55 | 45,5 % | -0.26 R |
| GBP/JPY | 54 | 53,7 % | -0.13 R |
| EUR/GBP | 52 | 57,7 % | -0.15 R |
| BTC/USDT | 52 | 51,9 % | -0.24 R |
| USD/JPY | 40 | 55,0 % | -0.25 R |
| SOL/USDT | 37 | 54,1 % | -0.28 R |
| USD/CAD | 30 | 46,7 % | -0.26 R |
| XRP/USDT | 21 | 47,6 % | +0.31 R |
| ETH/USDT | 12 | 33,3 % | -0.57 R |
| AUD/USD | 9 | 55,6 % | -0.28 R |
| EUR/USD | 9 | 77,8 % | +0.28 R |
| GBP/USD | 3 | 66,7 % | +1.57 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 251 | 49,8 % | -0.19 R |
| 15m | 188 | 55,9 % | -0.06 R |
| 5m | 129 | 43,4 % | -0.30 R |
| 4h | 35 | 57,1 % | -0.18 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 305 | 51,1 % | -0.22 R |
| 1-2 h | 165 | 53,3 % | -0.11 R |
| 30-59 min | 133 | 46,6 % | -0.13 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 260 | 52,3 % | -0.15 R |
| fibonacci | 67 | 44,8 % | -0.14 R |
| estocastico | 58 | 53,4 % | -0.15 R |
| soportes | 56 | 42,9 % | -0.43 R |
| velas | 35 | 57,1 % | -0.18 R |
| bos | 34 | 44,1 % | -0.30 R |
| barrida | 32 | 56,2 % | +0.06 R |
| ruptura | 30 | 46,7 % | -0.26 R |
| rsi | 23 | 65,2 % | -0.08 R |
| divergencia | 5 | 60,0 % | +0.50 R |
| macd | 3 | 0,0 % | -0.92 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 133 | 50,4 % | -0.27 R |
| 16-20 h | 120 | 43,3 % | -0.23 R |
| 08-12 h | 103 | 52,4 % | -0.13 R |
| 20-24 h | 89 | 50,6 % | -0.26 R |
| 00-04 h | 84 | 51,2 % | -0.25 R |
| 04-08 h | 74 | 60,8 % | +0.24 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 272 | 50,0 % | -0.22 R |
| lateral (<20) | 209 | 49,3 % | -0.20 R |
| débil (20-25) | 122 | 54,9 % | -0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 330 | 50,6 % | -0.13 R |
| alta | 154 | 44,2 % | -0.33 R |
| baja | 119 | 59,7 % | -0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 273 | 52,7 % | -0.24 R |
| sin tendencia | 241 | 47,7 % | -0.16 R |
| en contra | 89 | 52,8 % | -0.00 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 415 | 52,0 % | -0.17 R |
| en contra | 182 | 47,8 % | -0.19 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 389 | 52,4 % | -0.17 R |
| a favor | 214 | 47,7 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 17/07 14:00 | Oro (XAU/USD) | 1h | VENDER | 180 min | bos | -1.36 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 08/08 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.29 % |
| 15/09 17:00 | SOL/USDT | 1h | COMPRAR | 180 min | bollinger | -1.17 % |
| 25/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -1.11 % |
| 17/11 23:00 | ETH/USDT | 5m | VENDER | 50 min | soportes | -0.98 % |
| 18/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -0.96 % |
| 26/10 01:15 | BTC/USDT | 15m | COMPRAR | 75 min | soportes | -0.94 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**876 señales** del 08/12/2020 al 27/11/2026. Acierto (precio a favor al vencer): **51,5 %** · resultado medio con SL/TP tras costes: **-0.09 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| plazo = **2-5 días** | acierta | 58,1 % en 160 | después 53,0 % en 134 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 524 | 51,1 % | -0.09 R |
| 52-55 % | 293 | 50,5 % | -0.11 R |
| 55-58 % | 57 | 59,6 % | +0.03 R |
| ≥58 % | 2 | 50,0 % | -0.48 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 202 | 52,5 % | -0.01 R |
| Oro (XAU/USD) | 144 | 52,8 % | +0.11 R |
| GBP/JPY | 131 | 46,6 % | -0.24 R |
| SOL/USDT | 108 | 55,6 % | -0.01 R |
| ETH/USDT | 95 | 47,4 % | -0.37 R |
| EUR/GBP | 49 | 57,1 % | -0.32 R |
| USD/CAD | 45 | 60,0 % | +0.11 R |
| AUD/USD | 36 | 50,0 % | +0.07 R |
| GBP/USD | 35 | 42,9 % | -0.19 R |
| USD/JPY | 16 | 50,0 % | +0.05 R |
| EUR/JPY | 14 | 50,0 % | -0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.01 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 417 | 52,3 % | -0.13 R |
| 1h | 239 | 47,7 % | -0.21 R |
| 1d | 162 | 52,5 % | +0.15 R |
| 15m | 58 | 58,6 % | +0.06 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 353 | 50,1 % | -0.13 R |
| 2-5 días | 294 | 55,8 % | +0.03 R |
| 12-24 h | 161 | 46,6 % | -0.28 R |
| 1-2 días | 68 | 51,5 % | +0.09 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 400 | 50,7 % | -0.09 R |
| bollinger | 262 | 50,4 % | -0.08 R |
| estocastico | 79 | 62,0 % | +0.15 R |
| velas | 42 | 61,9 % | +0.10 R |
| barrida | 37 | 40,5 % | -0.25 R |
| choch | 14 | 50,0 % | -0.57 R |
| fibonacci | 13 | 38,5 % | -0.56 R |
| bos | 10 | 50,0 % | +0.15 R |
| ruptura | 8 | 50,0 % | -0.04 R |
| rsi | 7 | 42,9 % | -1.16 R |
| supertrend | 5 | 40,0 % | -0.03 R |
| divergencia | 4 | 50,0 % | -0.50 R |
| medias | 3 | 100,0 % | +0.83 R |
| order_block | 2 | 50,0 % | -0.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 241 | 51,0 % | +0.04 R |
| 00-04 h | 137 | 55,5 % | +0.03 R |
| 08-12 h | 134 | 45,5 % | -0.35 R |
| 12-16 h | 134 | 54,5 % | -0.09 R |
| 16-20 h | 119 | 47,9 % | -0.19 R |
| 20-24 h | 111 | 55,0 % | -0.07 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 351 | 49,6 % | -0.12 R |
| lateral (<20) | 338 | 57,7 % | -0.08 R |
| débil (20-25) | 187 | 43,9 % | -0.05 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 507 | 50,7 % | -0.13 R |
| baja | 196 | 54,6 % | -0.03 R |
| alta | 173 | 50,3 % | -0.02 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 351 | 50,7 % | -0.09 R |
| sin tendencia | 295 | 50,5 % | -0.09 R |
| en contra | 230 | 53,9 % | -0.09 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 573 | 51,3 % | -0.08 R |
| en contra | 299 | 51,5 % | -0.10 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 555 | 51,4 % | -0.09 R |
| a favor | 321 | 51,7 % | -0.08 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/05 02:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -10.51 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 07/08 14:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -5.94 % |
| 25/11 13:00 | Oro (XAU/USD) | 4h | VENDER | 2400 min | supertrend | -5.93 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**131 señales** del 28/10/2026 al 30/11/2026. Acierto (precio a favor al vencer): **52,7 %** · resultado medio con SL/TP tras costes: **-0.31 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 88 | 51,1 % | -0.46 R |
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
| SOL/USDT | 3 | 33,3 % | -0.31 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 73 | 61,6 % | -0.22 R |
| 15m | 43 | 46,5 % | -0.33 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 100 | 54,0 % | -0.20 R |
| 30-59 min | 20 | 50,0 % | -0.71 R |
| 2-4 h | 11 | 45,5 % | -0.54 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 38 | 65,8 % | -0.22 R |
| bollinger | 37 | 32,4 % | -0.52 R |
| estocastico | 19 | 57,9 % | -0.23 R |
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
| 04-08 h | 18 | 38,9 % | -0.32 R |
| 12-16 h | 12 | 50,0 % | -0.94 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 59 | 45,8 % | -0.18 R |
| lateral (<20) | 41 | 63,4 % | -0.33 R |
| débil (20-25) | 31 | 51,6 % | -0.52 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 75 | 50,7 % | -0.42 R |
| alta | 32 | 50,0 % | -0.38 R |
| baja | 24 | 62,5 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 48 | 56,2 % | -0.31 R |
| sin tendencia | 47 | 57,4 % | -0.21 R |
| en contra | 36 | 41,7 % | -0.43 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 92 | 48,9 % | -0.38 R |
| en contra | 39 | 61,5 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 90 | 48,9 % | -0.33 R |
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
**55 señales** del 28/10/2026 al 27/11/2026. Acierto (precio a favor al vencer): **40,0 %** · resultado medio con SL/TP tras costes: **-0.39 R** · no se distingue del azar todavía (z = -1.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 29 | 41,4 % | -0.52 R |
| 52-55 % | 26 | 38,5 % | -0.28 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 18 | 44,4 % | -0.09 R |
| USD/CHF | 18 | 44,4 % | -0.42 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| EUR/GBP | 5 | 40,0 % | -0.64 R |
| GBP/JPY | 4 | 25,0 % | -0.56 R |
| GBP/USD | 2 | 100,0 % | +1.41 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 40 | 40,0 % | -0.47 R |
| 1h | 9 | 44,4 % | -0.48 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 28 | 35,7 % | -0.50 R |
| 4-12 h | 16 | 37,5 % | -0.34 R |
| 1-2 días | 6 | 66,7 % | +0.31 R |
| 12-24 h | 5 | 40,0 % | -0.46 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 27 | 40,7 % | -0.24 R |
| estocastico | 21 | 42,9 % | -0.40 R |
| soportes | 7 | 28,6 % | -1.06 R |
| barrida | 4 | 75,0 % | -0.21 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 12 | 33,3 % | -0.48 R |
| 20-24 h | 10 | 50,0 % | +0.07 R |
| 16-20 h | 9 | 44,4 % | -0.36 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 08-12 h | 8 | 50,0 % | -0.01 R |
| 04-08 h | 7 | 42,9 % | -0.22 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 39 | 41,0 % | -0.52 R |
| lateral (<20) | 8 | 62,5 % | +0.12 R |
| débil (20-25) | 8 | 12,5 % | -0.36 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 40 | 35,0 % | -0.25 R |
| alta | 12 | 41,7 % | -1.04 R |
| baja | 3 | 100,0 % | +0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.58 R |
| en contra | 12 | 66,7 % | -0.24 R |
| a favor | 10 | 60,0 % | +0.61 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 48 | 33,3 % | -0.52 R |
| en contra | 4 | 75,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 46 | 37,0 % | -0.53 R |
| a favor | 9 | 55,6 % | +0.26 R |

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
