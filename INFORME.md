# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**655 señales** del 05/08/2025 al 28/11/2026. Acierto (precio a favor al vencer): **54,5 %** · resultado medio con SL/TP tras costes: **-0.13 R** · claramente mejor que el azar (z = 2.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **USD/JPY** | acierta | 63,2 % en 87 | pocos casos en la segunda mitad | ⏳ faltan datos |
| mercado = **SOL/USDT** | acierta | 63,2 % en 68 | pocos casos en la segunda mitad | ⏳ faltan datos |
| temporalidad = **4h** | acierta | 63,2 % en 87 | pocos casos en la segunda mitad | ⏳ faltan datos |
| dia = **jue** | acierta | 66,7 % en 72 | después 55,8 % en 77 casos | ✅ confirmado |
| fuerza_adx = **débil (20-25)** | acierta | 66,1 % en 59 | después 57,5 % en 80 casos | ✅ confirmado |
| volatilidad = **baja** | acierta | 62,4 % en 85 | después 52,5 % en 40 casos | ❔ no se repite |
| estrategia = **velas** | acierta | 63,2 % en 87 | pocos casos en la segunda mitad | ⏳ faltan datos |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 429 | 54,5 % | -0.14 R |
| 52-55 % | 192 | 55,2 % | -0.10 R |
| 55-58 % | 21 | 42,9 % | -0.11 R |
| ≥58 % | 13 | 61,5 % | -0.36 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 174 | 47,7 % | -0.22 R |
| USD/JPY | 87 | 63,2 % | -0.05 R |
| SOL/USDT | 68 | 63,2 % | -0.05 R |
| USD/CHF | 65 | 53,8 % | -0.09 R |
| GBP/JPY | 58 | 60,3 % | -0.20 R |
| Oro (XAU/USD) | 58 | 50,0 % | -0.07 R |
| BTC/USDT | 55 | 50,9 % | -0.34 R |
| EUR/GBP | 45 | 60,0 % | -0.03 R |
| XRP/USDT | 24 | 33,3 % | -0.00 R |
| AUD/USD | 9 | 55,6 % | -0.28 R |
| EUR/USD | 7 | 71,4 % | +0.10 R |
| ETH/USDT | 3 | 66,7 % | +0.48 R |
| USD/CAD | 2 | 100,0 % | -0.01 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 299 | 50,5 % | -0.18 R |
| 15m | 167 | 59,3 % | -0.08 R |
| 5m | 102 | 51,0 % | -0.15 R |
| 4h | 87 | 63,2 % | -0.05 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 397 | 54,7 % | -0.17 R |
| 30-59 min | 130 | 49,2 % | -0.06 R |
| 1-2 h | 128 | 59,4 % | -0.11 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 318 | 54,1 % | -0.15 R |
| velas | 87 | 63,2 % | -0.05 R |
| fibonacci | 85 | 49,4 % | -0.18 R |
| estocastico | 50 | 62,0 % | +0.24 R |
| bos | 34 | 41,2 % | -0.30 R |
| barrida | 28 | 53,6 % | -0.02 R |
| soportes | 28 | 50,0 % | -0.50 R |
| rsi | 22 | 63,6 % | -0.04 R |
| ruptura | 3 | 66,7 % | -0.40 R |
| order_block | 2 | 0,0 % | -0.08 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 144 | 55,6 % | -0.26 R |
| 16-20 h | 129 | 49,6 % | -0.16 R |
| 08-12 h | 105 | 53,3 % | -0.13 R |
| 00-04 h | 103 | 60,2 % | -0.27 R |
| 20-24 h | 92 | 55,4 % | -0.03 R |
| 04-08 h | 82 | 53,7 % | +0.17 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 286 | 51,4 % | -0.26 R |
| lateral (<20) | 230 | 54,3 % | -0.08 R |
| débil (20-25) | 139 | 61,2 % | +0.03 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 361 | 53,5 % | -0.18 R |
| alta | 169 | 53,3 % | -0.05 R |
| baja | 125 | 59,2 % | -0.10 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 304 | 53,0 % | -0.22 R |
| sin tendencia | 273 | 55,7 % | -0.11 R |
| en contra | 78 | 56,4 % | +0.14 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 461 | 54,0 % | -0.12 R |
| en contra | 188 | 55,3 % | -0.18 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 431 | 55,9 % | -0.09 R |
| a favor | 224 | 51,8 % | -0.22 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 08/10 16:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.12 % |
| 10/11 15:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -2.04 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 17/07 14:00 | Oro (XAU/USD) | 1h | VENDER | 180 min | bos | -1.36 % |
| 20/07 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.32 % |
| 08/08 14:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -1.29 % |
| 27/06 22:00 | SOL/USDT | 1h | COMPRAR | 180 min | bollinger | -1.12 % |
| 25/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -1.11 % |
| 18/08 02:00 | Oro (XAU/USD) | 1h | COMPRAR | 180 min | bos | -0.96 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**843 señales** del 16/12/2020 al 27/11/2026. Acierto (precio a favor al vencer): **52,4 %** · resultado medio con SL/TP tras costes: **-0.13 R** · no se distingue del azar todavía (z = 1.4).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| mercado = **Oro (XAU/USD)** | acierta | 59,3 % en 118 | pocos casos en la segunda mitad | ⏳ faltan datos |
| plazo = **2-5 días** | acierta | 59,5 % en 168 | después 49,2 % en 122 casos | ❔ no se repite |
| dia = **mar** | acierta | 62,2 % en 98 | después 35,8 % en 67 casos | ❔ no se repite |
| fuerza_adx = **lateral (<20)** | acierta | 59,7 % en 181 | después 60,9 % en 138 casos | ✅ confirmado |
| tendencia_txt = **en contra** | acierta | 59,8 % en 127 | después 54,2 % en 83 casos | ❔ no se repite |
| confianza_tramo = **<52 %** | acierta | 56,7 % en 254 | después 49,6 % en 266 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 520 | 53,1 % | -0.15 R |
| 52-55 % | 280 | 49,6 % | -0.09 R |
| 55-58 % | 41 | 63,4 % | -0.04 R |
| ≥58 % | 2 | 50,0 % | -0.48 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 168 | 56,5 % | -0.07 R |
| Oro (XAU/USD) | 142 | 53,5 % | +0.06 R |
| GBP/JPY | 128 | 46,1 % | -0.31 R |
| ETH/USDT | 100 | 47,0 % | -0.37 R |
| SOL/USDT | 89 | 52,8 % | -0.14 R |
| EUR/GBP | 66 | 62,1 % | -0.18 R |
| USD/CAD | 49 | 61,2 % | +0.11 R |
| AUD/USD | 35 | 48,6 % | -0.01 R |
| GBP/USD | 28 | 42,9 % | -0.17 R |
| USD/JPY | 20 | 50,0 % | +0.44 R |
| EUR/JPY | 15 | 46,7 % | -0.63 R |
| XRP/USDT | 3 | 33,3 % | -1.03 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 379 | 52,0 % | -0.19 R |
| 1h | 242 | 50,8 % | -0.25 R |
| 1d | 162 | 53,1 % | +0.13 R |
| 15m | 60 | 60,0 % | +0.10 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 338 | 51,2 % | -0.17 R |
| 2-5 días | 290 | 55,2 % | -0.01 R |
| 12-24 h | 160 | 50,6 % | -0.34 R |
| 1-2 días | 55 | 50,9 % | +0.13 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 387 | 52,5 % | -0.14 R |
| bollinger | 268 | 51,1 % | -0.11 R |
| estocastico | 50 | 64,0 % | +0.11 R |
| velas | 44 | 63,6 % | +0.16 R |
| barrida | 33 | 42,4 % | -0.25 R |
| choch | 13 | 46,2 % | -0.56 R |
| fibonacci | 13 | 38,5 % | -0.56 R |
| bos | 10 | 50,0 % | +0.15 R |
| ruptura | 7 | 42,9 % | -0.47 R |
| rsi | 7 | 42,9 % | -1.16 R |
| divergencia | 5 | 60,0 % | -0.13 R |
| order_block | 5 | 40,0 % | -0.63 R |
| supertrend | 4 | 50,0 % | -0.03 R |
| medias | 1 | 100,0 % | +1.72 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 240 | 50,8 % | -0.03 R |
| 08-12 h | 132 | 50,8 % | -0.26 R |
| 12-16 h | 132 | 53,8 % | -0.13 R |
| 00-04 h | 117 | 55,6 % | -0.04 R |
| 16-20 h | 114 | 46,5 % | -0.29 R |
| 20-24 h | 108 | 59,3 % | -0.11 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 343 | 48,4 % | -0.15 R |
| lateral (<20) | 319 | 60,2 % | -0.11 R |
| débil (20-25) | 181 | 46,4 % | -0.11 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 490 | 50,4 % | -0.16 R |
| baja | 189 | 59,3 % | +0.04 R |
| alta | 164 | 50,6 % | -0.22 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 335 | 49,6 % | -0.18 R |
| sin tendencia | 298 | 52,0 % | -0.06 R |
| en contra | 210 | 57,6 % | -0.13 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 543 | 52,5 % | -0.15 R |
| en contra | 296 | 52,0 % | -0.09 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 529 | 52,2 % | -0.14 R |
| a favor | 314 | 52,9 % | -0.11 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 04/02 01:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -14.77 % |
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 25/08 10:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -10.69 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 3600 min | bollinger | -10.06 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -8.99 % |
| 19/01 09:00 | ETH/USDT | 4h | COMPRAR | 3600 min | bollinger | -7.50 % |
| 12/01 05:00 | ETH/USDT | 4h | VENDER | 3600 min | bollinger | -7.40 % |
| 20/08 14:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger | -7.25 % |
| 26/03 05:00 | Oro (XAU/USD) | 1d | VENDER | 4320 min | soportes | -6.20 % |
| 07/08 14:00 | SOL/USDT | 4h | VENDER | 2400 min | bollinger | -5.94 % |

## Laboratorio en directo — corto plazo (30 min a 4 h)
**130 señales** del 28/10/2026 al 27/11/2026. Acierto (precio a favor al vencer): **53,1 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = 0.7).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 87 | 51,7 % | -0.45 R |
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
| GBP/JPY | 3 | 33,3 % | -1.18 R |
| SOL/USDT | 3 | 33,3 % | -0.31 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 73 | 61,6 % | -0.22 R |
| 15m | 42 | 47,6 % | -0.31 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 99 | 54,5 % | -0.19 R |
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
| fibonacci | 7 | 71,4 % | +0.02 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 00-04 h | 36 | 66,7 % | -0.31 R |
| 08-12 h | 32 | 56,2 % | -0.12 R |
| 20-24 h | 20 | 45,0 % | -0.22 R |
| 04-08 h | 18 | 38,9 % | -0.32 R |
| 12-16 h | 12 | 50,0 % | -0.94 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 59 | 45,8 % | -0.18 R |
| lateral (<20) | 41 | 63,4 % | -0.33 R |
| débil (20-25) | 30 | 53,3 % | -0.50 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 74 | 51,4 % | -0.41 R |
| alta | 32 | 50,0 % | -0.38 R |
| baja | 24 | 62,5 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 47 | 57,4 % | -0.29 R |
| sin tendencia | 47 | 57,4 % | -0.21 R |
| en contra | 36 | 41,7 % | -0.43 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 92 | 48,9 % | -0.38 R |
| en contra | 38 | 63,2 % | -0.10 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 90 | 48,9 % | -0.33 R |
| a favor | 40 | 62,5 % | -0.24 R |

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
**53 señales** del 28/10/2026 al 27/11/2026. Acierto (precio a favor al vencer): **37,7 %** · resultado medio con SL/TP tras costes: **-0.51 R** · no se distingue del azar todavía (z = -1.8).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 28 | 39,3 % | -0.61 R |
| 52-55 % | 25 | 36,0 % | -0.42 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 18 | 44,4 % | -0.28 R |
| USD/CHF | 17 | 41,2 % | -0.42 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| EUR/GBP | 5 | 40,0 % | -0.64 R |
| GBP/JPY | 4 | 25,0 % | -0.56 R |
| GBP/USD | 1 | 100,0 % | — |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 39 | 38,5 % | -0.58 R |
| 1h | 8 | 37,5 % | -0.79 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 27 | 33,3 % | -0.50 R |
| 4-12 h | 16 | 37,5 % | -0.34 R |
| 1-2 días | 6 | 66,7 % | -1.03 R |
| 12-24 h | 4 | 25,0 % | -1.08 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 27 | 40,7 % | -0.38 R |
| estocastico | 20 | 40,0 % | -0.40 R |
| soportes | 7 | 28,6 % | -1.06 R |
| barrida | 3 | 66,7 % | -1.02 R |
| rsi | 1 | 0,0 % | -1.12 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 12 | 33,3 % | -0.67 R |
| 20-24 h | 10 | 50,0 % | +0.07 R |
| 00-04 h | 9 | 22,2 % | -1.06 R |
| 16-20 h | 8 | 37,5 % | -0.36 R |
| 04-08 h | 7 | 42,9 % | -1.03 R |
| 08-12 h | 7 | 42,9 % | -0.01 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 38 | 39,5 % | -0.63 R |
| débil (20-25) | 8 | 12,5 % | -0.36 R |
| lateral (<20) | 7 | 57,1 % | -0.09 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 40 | 35,0 % | -0.41 R |
| alta | 11 | 36,4 % | -1.04 R |
| baja | 2 | 100,0 % | +0.15 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.58 R |
| en contra | 12 | 66,7 % | -1.06 R |
| a favor | 8 | 50,0 % | +0.61 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 46 | 30,4 % | -0.66 R |
| en contra | 4 | 75,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 44 | 34,1 % | -0.63 R |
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
