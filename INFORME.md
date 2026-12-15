# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**607 señales** del 19/12/2025 al 14/12/2026. Acierto (precio a favor al vencer): **49,4 %** · resultado medio con SL/TP tras costes: **-0.21 R** · no se distingue del azar todavía (z = -0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| dia = **mar** | falla | 33,3 % en 51 | después 38,5 % en 65 casos | ✅ confirmado |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 341 | 47,8 % | -0.24 R |
| 52-55 % | 213 | 49,8 % | -0.20 R |
| 55-58 % | 44 | 59,1 % | -0.06 R |
| ≥58 % | 9 | 55,6 % | -0.48 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 117 | 53,0 % | -0.22 R |
| EUR/JPY | 113 | 48,7 % | -0.17 R |
| SOL/USDT | 105 | 55,2 % | -0.17 R |
| XRP/USDT | 66 | 48,5 % | -0.04 R |
| Oro (XAU/USD) | 57 | 40,4 % | -0.49 R |
| USD/CHF | 55 | 41,8 % | -0.36 R |
| EUR/GBP | 55 | 45,5 % | -0.22 R |
| USD/JPY | 30 | 53,3 % | -0.16 R |
| GBP/USD | 6 | 66,7 % | -1.21 R |
| USD/CAD | 2 | 50,0 % | +0.87 R |
| BTC/USDT | 1 | 100,0 % | +2.82 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 206 | 54,4 % | -0.17 R |
| 1h | 169 | 44,4 % | -0.15 R |
| 15m | 167 | 49,1 % | -0.24 R |
| 4h | 65 | 47,7 % | -0.51 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 254 | 45,7 % | -0.22 R |
| 1-2 h | 203 | 50,2 % | -0.19 R |
| 30-59 min | 150 | 54,7 % | -0.24 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 195 | 48,7 % | -0.20 R |
| barrida | 128 | 53,1 % | -0.21 R |
| soportes | 118 | 50,0 % | -0.36 R |
| fibonacci | 84 | 45,2 % | -0.21 R |
| estocastico | 35 | 51,4 % | -0.10 R |
| velas | 28 | 57,1 % | -0.17 R |
| bos | 20 | 40,0 % | -0.01 R |
| divergencia | 4 | 25,0 % | +0.40 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 16-20 h | 128 | 50,8 % | -0.01 R |
| 12-16 h | 119 | 48,7 % | -0.37 R |
| 00-04 h | 111 | 45,9 % | -0.23 R |
| 08-12 h | 90 | 50,0 % | -0.21 R |
| 20-24 h | 82 | 52,4 % | -0.39 R |
| 04-08 h | 77 | 49,4 % | -0.11 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 249 | 51,0 % | -0.27 R |
| lateral (<20) | 230 | 44,8 % | -0.19 R |
| débil (20-25) | 128 | 54,7 % | -0.14 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 292 | 47,3 % | -0.22 R |
| alta | 176 | 47,7 % | -0.26 R |
| baja | 139 | 56,1 % | -0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 256 | 51,2 % | -0.25 R |
| sin tendencia | 242 | 47,5 % | -0.21 R |
| en contra | 109 | 49,5 % | -0.15 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 425 | 49,6 % | -0.24 R |
| en contra | 179 | 48,6 % | -0.16 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 361 | 49,0 % | -0.31 R |
| a favor | 246 | 50,0 % | -0.08 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 25/08 00:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -3.12 % |
| 08/12 18:10 | SOL/USDT | 5m | VENDER | 50 min | barrida | -2.16 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 21/08 08:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.60 % |
| 10/12 09:00 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.56 % |
| 11/12 01:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -1.48 % |
| 04/08 22:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -1.40 % |
| 07/12 12:45 | XRP/USDT | 5m | COMPRAR | 75 min | barrida | -1.40 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**722 señales** del 21/12/2020 al 14/12/2026. Acierto (precio a favor al vencer): **50,6 %** · resultado medio con SL/TP tras costes: **-0.10 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **fuerte (≥25)** | acierta | 60,0 % en 120 | después 45,1 % en 173 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 432 | 52,3 % | -0.16 R |
| 52-55 % | 248 | 48,0 % | -0.02 R |
| 55-58 % | 39 | 48,7 % | +0.11 R |
| ≥58 % | 3 | 33,3 % | -1.07 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 131 | 55,7 % | -0.18 R |
| SOL/USDT | 128 | 55,5 % | +0.07 R |
| Oro (XAU/USD) | 125 | 53,6 % | -0.02 R |
| GBP/JPY | 81 | 46,9 % | -0.23 R |
| ETH/USDT | 76 | 48,7 % | -0.17 R |
| EUR/GBP | 60 | 51,7 % | -0.10 R |
| GBP/USD | 50 | 36,0 % | -0.12 R |
| AUD/USD | 33 | 39,4 % | -0.16 R |
| BTC/USDT | 18 | 55,6 % | +0.49 R |
| EUR/JPY | 14 | 35,7 % | -0.82 R |
| USD/CAD | 5 | 40,0 % | -0.32 R |
| USD/JPY | 1 | 0,0 % | -1.02 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 429 | 52,2 % | -0.06 R |
| 1d | 144 | 52,1 % | -0.05 R |
| 1h | 139 | 45,3 % | -0.23 R |
| 15m | 10 | 30,0 % | -0.74 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 294 | 55,4 % | -0.03 R |
| 4-12 h | 216 | 47,2 % | -0.14 R |
| 12-24 h | 153 | 46,4 % | -0.30 R |
| 1-2 días | 59 | 49,2 % | +0.24 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 366 | 53,6 % | -0.12 R |
| bollinger | 170 | 48,8 % | +0.02 R |
| estocastico | 73 | 63,0 % | +0.02 R |
| fibonacci | 46 | 43,5 % | -0.28 R |
| barrida | 33 | 39,4 % | -0.16 R |
| supertrend | 19 | 31,6 % | +0.05 R |
| ruptura | 15 | 33,3 % | -0.55 R |
| choch | 4 | 25,0 % | -1.06 R |
| rsi | 2 | 0,0 % | -1.11 R |
| fvg | 1 | 0,0 % | -1.05 R |
| order_block | 1 | 100,0 % | -1.02 R |
| velas | 1 | 0,0 % | -1.02 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 213 | 52,6 % | -0.07 R |
| 00-04 h | 117 | 51,3 % | -0.13 R |
| 12-16 h | 111 | 49,5 % | -0.08 R |
| 20-24 h | 104 | 43,3 % | -0.18 R |
| 08-12 h | 93 | 53,8 % | -0.05 R |
| 16-20 h | 84 | 51,2 % | -0.13 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 293 | 51,2 % | +0.01 R |
| lateral (<20) | 276 | 55,4 % | -0.19 R |
| débil (20-25) | 153 | 40,5 % | -0.14 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 406 | 47,8 % | -0.18 R |
| baja | 176 | 58,5 % | +0.05 R |
| alta | 140 | 48,6 % | -0.06 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 288 | 49,0 % | -0.13 R |
| sin tendencia | 226 | 48,7 % | -0.12 R |
| en contra | 208 | 54,8 % | -0.04 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 478 | 52,3 % | -0.05 R |
| en contra | 243 | 46,9 % | -0.19 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 444 | 52,7 % | -0.05 R |
| a favor | 278 | 47,1 % | -0.18 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 01/06 18:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.84 % |
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 03/12 13:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -13.13 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 30/01 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -11.95 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 20/07 18:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -9.85 % |
| 09/06 14:00 | ETH/USDT | 4h | VENDER | 1200 min | soportes | -9.45 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**158 señales** del 28/10/2026 al 14/12/2026. Acierto (precio a favor al vencer): **53,2 %** · resultado medio con SL/TP tras costes: **-0.28 R** · no se distingue del azar todavía (z = 0.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 102 | 52,0 % | -0.40 R |
| 52-55 % | 46 | 56,5 % | -0.02 R |
| 55-58 % | 10 | 50,0 % | -0.27 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 33 | 45,5 % | -0.51 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 26 | 46,2 % | -0.25 R |
| USD/CHF | 17 | 47,1 % | -0.22 R |
| XRP/USDT | 14 | 35,7 % | -0.54 R |
| GBP/JPY | 8 | 62,5 % | -0.35 R |
| EUR/GBP | 8 | 62,5 % | -0.15 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| SOL/USDT | 6 | 66,7 % | -0.76 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| Oro (XAU/USD) | 5 | 40,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 84 | 59,5 % | -0.22 R |
| 15m | 56 | 53,6 % | -0.27 R |
| 1h | 15 | 26,7 % | -0.70 R |
| 4h | 3 | 0,0 % | — |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 115 | 54,8 % | -0.18 R |
| 30-59 min | 26 | 53,8 % | -0.67 R |
| 2-4 h | 17 | 41,2 % | -0.39 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 42 | 35,7 % | -0.46 R |
| soportes | 41 | 61,0 % | -0.22 R |
| barrida | 26 | 46,2 % | -0.40 R |
| estocastico | 22 | 59,1 % | -0.15 R |
| fibonacci | 12 | 75,0 % | +0.07 R |
| rsi | 11 | 54,5 % | -0.53 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 44 | 59,1 % | -0.13 R |
| 00-04 h | 39 | 66,7 % | -0.26 R |
| 20-24 h | 25 | 40,0 % | -0.22 R |
| 04-08 h | 20 | 40,0 % | -0.37 R |
| 12-16 h | 16 | 56,2 % | -0.70 R |
| 16-20 h | 14 | 35,7 % | -0.32 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 64 | 50,0 % | -0.13 R |
| lateral (<20) | 58 | 58,6 % | -0.34 R |
| débil (20-25) | 36 | 50,0 % | -0.47 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 88 | 51,1 % | -0.39 R |
| alta | 40 | 52,5 % | -0.33 R |
| baja | 30 | 60,0 % | +0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 62 | 53,2 % | -0.32 R |
| sin tendencia | 53 | 56,6 % | -0.20 R |
| en contra | 43 | 48,8 % | -0.33 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 111 | 48,6 % | -0.36 R |
| en contra | 47 | 63,8 % | -0.08 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 107 | 48,6 % | -0.34 R |
| a favor | 51 | 62,7 % | -0.17 R |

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
| 13/12 18:15 | XRP/USDT | 15m | VENDER | 150 min | barrida | -0.52 % |
| 05/12 22:15 | XRP/USDT | 5m | VENDER | 50 min | bollinger | -0.52 % |

## Laboratorio en directo — medio plazo (más de 4 h a 5 días)
**72 señales** del 28/10/2026 al 11/12/2026. Acierto (precio a favor al vencer): **41,7 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = -1.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| zona_txt = **a favor (barato al comprar / caro al vender)** | falla | 18,2 % en 33 | después 58,1 % en 31 casos | ❔ no se repite |
| estructura_txt = **en contra** | falla | 19,4 % en 31 | después 60,0 % en 30 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 41 | 43,9 % | -0.11 R |
| 52-55 % | 31 | 38,7 % | -0.25 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 21 | 38,1 % | +0.31 R |
| SOL/USDT | 20 | 50,0 % | -0.16 R |
| GBP/JPY | 12 | 33,3 % | -0.62 R |
| EUR/GBP | 8 | 62,5 % | -0.31 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| GBP/USD | 3 | 66,7 % | +0.57 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 46 | 41,3 % | -0.16 R |
| 1h | 20 | 45,0 % | -0.33 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 33 | 36,4 % | -0.25 R |
| 4-12 h | 20 | 50,0 % | -0.26 R |
| 12-24 h | 13 | 30,8 % | -0.42 R |
| 1-2 días | 6 | 66,7 % | +0.88 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 31 | 48,4 % | -0.19 R |
| estocastico | 26 | 42,3 % | -0.13 R |
| soportes | 14 | 28,6 % | -0.24 R |
| barrida | 5 | 60,0 % | -0.06 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 08-12 h | 15 | 46,7 % | +0.35 R |
| 12-16 h | 14 | 35,7 % | -0.53 R |
| 20-24 h | 13 | 53,8 % | -0.01 R |
| 16-20 h | 12 | 41,7 % | -0.01 R |
| 04-08 h | 9 | 44,4 % | +0.10 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 46 | 37,0 % | -0.19 R |
| lateral (<20) | 16 | 68,8 % | +0.03 R |
| débil (20-25) | 10 | 20,0 % | -0.40 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 49 | 38,8 % | -0.11 R |
| alta | 18 | 38,9 % | -0.46 R |
| baja | 5 | 80,0 % | -0.09 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 36 | 22,2 % | -0.60 R |
| a favor | 19 | 63,2 % | +0.40 R |
| en contra | 17 | 58,8 % | +0.13 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 64 | 37,5 % | -0.36 R |
| en contra | 5 | 60,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 61 | 39,3 % | -0.28 R |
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
