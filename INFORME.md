# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**660 señales** del 05/08/2025 al 28/11/2026. Acierto (precio a favor al vencer): **53,5 %** · resultado medio con SL/TP tras costes: **-0.15 R** · no se distingue del azar todavía (z = 1.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **USD/JPY** | acierta | 63,2 % en 87 | pocos casos en la segunda mitad | ⏳ faltan datos |
| temporalidad = **4h** | acierta | 63,2 % en 87 | pocos casos en la segunda mitad | ⏳ faltan datos |
| dia = **jue** | acierta | 62,9 % en 70 | después 57,5 % en 73 casos | ✅ confirmado |
| estrategia = **velas** | acierta | 63,2 % en 87 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 473 | 55,4 % | -0.15 R |
| 52-55 % | 161 | 50,3 % | -0.14 R |
| 55-58 % | 19 | 36,8 % | -0.24 R |
| ≥58 % | 7 | 42,9 % | -0.70 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 174 | 47,7 % | -0.22 R |
| USD/JPY | 87 | 63,2 % | -0.05 R |
| USD/CHF | 83 | 54,2 % | -0.12 R |
| Oro (XAU/USD) | 58 | 50,0 % | -0.07 R |
| EUR/GBP | 54 | 55,6 % | -0.27 R |
| BTC/USDT | 51 | 51,0 % | -0.18 R |
| GBP/JPY | 45 | 55,6 % | -0.15 R |
| SOL/USDT | 33 | 57,6 % | -0.15 R |
| ETH/USDT | 33 | 57,6 % | -0.16 R |
| XRP/USDT | 24 | 41,7 % | -0.08 R |
| AUD/USD | 9 | 55,6 % | -0.28 R |
| EUR/USD | 7 | 71,4 % | +0.10 R |
| USD/CAD | 2 | 100,0 % | -0.01 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 233 | 47,2 % | -0.24 R |
| 15m | 212 | 57,1 % | -0.11 R |
| 5m | 128 | 52,3 % | -0.14 R |
| 4h | 87 | 63,2 % | -0.05 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 345 | 52,5 % | -0.22 R |
| 30-59 min | 182 | 52,2 % | -0.05 R |
| 1-2 h | 133 | 57,9 % | -0.10 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 304 | 52,3 % | -0.17 R |
| fibonacci | 89 | 47,2 % | -0.21 R |
| velas | 87 | 63,2 % | -0.05 R |
| estocastico | 47 | 57,4 % | +0.04 R |
| soportes | 45 | 51,1 % | -0.30 R |
| bos | 34 | 41,2 % | -0.30 R |
| barrida | 30 | 56,7 % | +0.03 R |
| rsi | 22 | 63,6 % | -0.04 R |
| choch | 2 | 100,0 % | -0.19 R |
| ruptura | 2 | 100,0 % | -0.01 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 145 | 51,7 % | -0.25 R |
| 16-20 h | 132 | 50,0 % | -0.17 R |
| 08-12 h | 103 | 58,3 % | -0.11 R |
| 00-04 h | 103 | 53,4 % | -0.34 R |
| 20-24 h | 91 | 53,8 % | -0.15 R |
| 04-08 h | 86 | 55,8 % | +0.20 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 291 | 50,5 % | -0.23 R |
| lateral (<20) | 238 | 52,9 % | -0.11 R |
| débil (20-25) | 131 | 61,1 % | -0.07 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 350 | 52,6 % | -0.20 R |
| alta | 181 | 51,4 % | -0.12 R |
| baja | 129 | 58,9 % | -0.07 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 310 | 55,8 % | -0.17 R |
| sin tendencia | 253 | 50,2 % | -0.15 R |
| en contra | 97 | 54,6 % | -0.10 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 456 | 53,1 % | -0.11 R |
| en contra | 199 | 54,3 % | -0.25 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 421 | 54,4 % | -0.15 R |
| a favor | 239 | 51,9 % | -0.16 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 17/07 14:00 | Oro (XAU/USD) | 1h | VENDER | 180 min | bos | -1.36 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 08/08 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.29 % |
| 25/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -1.11 % |
| 22/11 07:40 | BTC/USDT | 5m | VENDER | 100 min | fibonacci | -1.04 % |
| 09/11 07:45 | ETH/USDT | 15m | COMPRAR | 45 min | bollinger | -1.02 % |
| 18/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -0.96 % |
| 26/10 01:15 | BTC/USDT | 15m | COMPRAR | 75 min | soportes | -0.94 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**844 señales** del 08/12/2020 al 26/11/2026. Acierto (precio a favor al vencer): **52,3 %** · resultado medio con SL/TP tras costes: **-0.10 R** · no se distingue del azar todavía (z = 1.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **lateral (<20)** | acierta | 59,1 % en 181 | después 60,1 % en 143 casos | ✅ confirmado |
| confianza_tramo = **<52 %** | acierta | 57,1 % en 252 | después 48,2 % en 253 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 505 | 52,7 % | -0.12 R |
| 52-55 % | 288 | 49,7 % | -0.09 R |
| 55-58 % | 49 | 63,3 % | +0.01 R |
| ≥58 % | 2 | 50,0 % | -0.48 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 168 | 56,5 % | -0.07 R |
| Oro (XAU/USD) | 141 | 51,8 % | +0.11 R |
| GBP/JPY | 128 | 46,1 % | -0.31 R |
| ETH/USDT | 101 | 50,5 % | -0.33 R |
| SOL/USDT | 93 | 53,8 % | +0.00 R |
| EUR/GBP | 54 | 59,3 % | -0.27 R |
| USD/CAD | 49 | 61,2 % | +0.11 R |
| AUD/USD | 35 | 48,6 % | -0.01 R |
| GBP/USD | 32 | 37,5 % | -0.18 R |
| EUR/JPY | 21 | 57,1 % | -0.45 R |
| USD/JPY | 20 | 50,0 % | +0.44 R |
| XRP/USDT | 2 | 0,0 % | -1.02 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 384 | 53,1 % | -0.15 R |
| 1h | 239 | 49,4 % | -0.27 R |
| 1d | 161 | 51,6 % | +0.17 R |
| 15m | 60 | 60,0 % | +0.10 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 342 | 51,5 % | -0.16 R |
| 2-5 días | 299 | 55,2 % | +0.04 R |
| 12-24 h | 143 | 49,7 % | -0.36 R |
| 1-2 días | 60 | 48,3 % | +0.10 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 375 | 52,8 % | -0.11 R |
| bollinger | 275 | 50,2 % | -0.10 R |
| estocastico | 62 | 64,5 % | +0.11 R |
| velas | 44 | 63,6 % | +0.16 R |
| barrida | 37 | 37,8 % | -0.26 R |
| fibonacci | 13 | 38,5 % | -0.56 R |
| bos | 10 | 50,0 % | +0.15 R |
| choch | 9 | 55,6 % | -0.66 R |
| rsi | 7 | 42,9 % | -1.16 R |
| ruptura | 7 | 42,9 % | -0.47 R |
| order_block | 4 | 25,0 % | -0.52 R |
| supertrend | 4 | 50,0 % | -0.03 R |
| medias | 1 | 100,0 % | +1.72 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 246 | 49,2 % | -0.02 R |
| 08-12 h | 133 | 48,9 % | -0.29 R |
| 12-16 h | 125 | 56,0 % | -0.12 R |
| 00-04 h | 122 | 57,4 % | -0.04 R |
| 20-24 h | 111 | 60,4 % | +0.01 R |
| 16-20 h | 107 | 44,9 % | -0.22 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 345 | 48,7 % | -0.12 R |
| lateral (<20) | 324 | 59,6 % | -0.09 R |
| débil (20-25) | 175 | 45,7 % | -0.10 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 492 | 50,2 % | -0.15 R |
| baja | 190 | 58,4 % | +0.08 R |
| alta | 162 | 51,2 % | -0.19 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 342 | 50,3 % | -0.14 R |
| sin tendencia | 296 | 52,7 % | -0.05 R |
| en contra | 206 | 54,9 % | -0.11 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 560 | 51,6 % | -0.13 R |
| en contra | 280 | 53,2 % | -0.05 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 539 | 51,8 % | -0.14 R |
| a favor | 305 | 53,1 % | -0.04 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 25/08 10:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -10.69 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -8.99 % |
| 19/01 09:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -7.50 % |
| 12/01 05:00 | ETH/USDT | 4h | VENDER | 3600 min | bollinger | -7.40 % |
| 20/08 14:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -7.25 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 07/08 14:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -5.94 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**131 señales** del 28/10/2026 al 30/11/2026. Acierto (precio a favor al vencer): **52,7 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = 0.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 88 | 51,1 % | -0.45 R |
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
| GBP/JPY | 4 | 25,0 % | -1.18 R |
| SOL/USDT | 3 | 33,3 % | -0.31 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 73 | 61,6 % | -0.22 R |
| 15m | 43 | 46,5 % | -0.31 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 100 | 54,0 % | -0.19 R |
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
| fibonacci | 8 | 62,5 % | +0.02 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 00-04 h | 36 | 66,7 % | -0.31 R |
| 08-12 h | 33 | 54,5 % | -0.12 R |
| 20-24 h | 20 | 45,0 % | -0.22 R |
| 04-08 h | 18 | 38,9 % | -0.32 R |
| 12-16 h | 12 | 50,0 % | -0.94 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 59 | 45,8 % | -0.18 R |
| lateral (<20) | 41 | 63,4 % | -0.33 R |
| débil (20-25) | 31 | 51,6 % | -0.50 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 75 | 50,7 % | -0.41 R |
| alta | 32 | 50,0 % | -0.38 R |
| baja | 24 | 62,5 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 48 | 56,2 % | -0.29 R |
| sin tendencia | 47 | 57,4 % | -0.21 R |
| en contra | 36 | 41,7 % | -0.43 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 92 | 48,9 % | -0.38 R |
| en contra | 39 | 61,5 % | -0.10 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 90 | 48,9 % | -0.33 R |
| a favor | 41 | 61,0 % | -0.24 R |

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
**54 señales** del 28/10/2026 al 27/11/2026. Acierto (precio a favor al vencer): **38,9 %** · resultado medio con SL/TP tras costes: **-0.43 R** · no se distingue del azar todavía (z = -1.6).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 29 | 41,4 % | -0.61 R |
| 52-55 % | 25 | 36,0 % | -0.28 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 18 | 44,4 % | -0.09 R |
| USD/CHF | 17 | 41,2 % | -0.42 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| EUR/GBP | 5 | 40,0 % | -0.64 R |
| GBP/JPY | 4 | 25,0 % | -0.56 R |
| GBP/USD | 2 | 100,0 % | — |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 39 | 38,5 % | -0.47 R |
| 1h | 9 | 44,4 % | -0.79 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 27 | 33,3 % | -0.50 R |
| 4-12 h | 16 | 37,5 % | -0.34 R |
| 1-2 días | 6 | 66,7 % | +0.31 R |
| 12-24 h | 5 | 40,0 % | -1.08 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 27 | 40,7 % | -0.24 R |
| estocastico | 20 | 40,0 % | -0.40 R |
| soportes | 7 | 28,6 % | -1.06 R |
| barrida | 4 | 75,0 % | -1.02 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 12 | 33,3 % | -0.67 R |
| 20-24 h | 10 | 50,0 % | +0.07 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 08-12 h | 8 | 50,0 % | -0.01 R |
| 16-20 h | 8 | 37,5 % | -0.36 R |
| 04-08 h | 7 | 42,9 % | -0.22 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 38 | 39,5 % | -0.52 R |
| lateral (<20) | 8 | 62,5 % | -0.09 R |
| débil (20-25) | 8 | 12,5 % | -0.36 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 40 | 35,0 % | -0.30 R |
| alta | 11 | 36,4 % | -1.04 R |
| baja | 3 | 100,0 % | +0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.58 R |
| en contra | 12 | 66,7 % | -0.48 R |
| a favor | 9 | 55,6 % | +0.61 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 47 | 31,9 % | -0.57 R |
| en contra | 4 | 75,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 45 | 35,6 % | -0.53 R |
| a favor | 9 | 55,6 % | +0.09 R |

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
