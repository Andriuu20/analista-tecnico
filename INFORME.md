# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**545 señales** del 31/10/2025 al 01/12/2026. Acierto (precio a favor al vencer): **51,0 %** · resultado medio con SL/TP tras costes: **-0.25 R** · no se distingue del azar todavía (z = 0.5).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| volatilidad = **baja** | acierta | 65,7 % en 67 | después 46,7 % en 45 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 329 | 51,7 % | -0.30 R |
| 52-55 % | 163 | 50,3 % | -0.12 R |
| 55-58 % | 44 | 50,0 % | -0.33 R |
| ≥58 % | 9 | 44,4 % | -0.33 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 91 | 42,9 % | -0.33 R |
| ETH/USDT | 85 | 52,9 % | -0.06 R |
| GBP/JPY | 74 | 59,5 % | -0.24 R |
| Oro (XAU/USD) | 57 | 54,4 % | -0.58 R |
| SOL/USDT | 53 | 50,9 % | -0.27 R |
| EUR/GBP | 51 | 49,0 % | -0.24 R |
| BTC/USDT | 45 | 46,7 % | -0.30 R |
| XRP/USDT | 39 | 38,5 % | -0.16 R |
| USD/JPY | 25 | 68,0 % | -0.00 R |
| USD/CHF | 22 | 54,5 % | -0.13 R |
| AUD/USD | 1 | 0,0 % | -1.20 R |
| EUR/USD | 1 | 100,0 % | +2.88 R |
| USD/CAD | 1 | 100,0 % | +0.22 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 182 | 49,5 % | -0.26 R |
| 1h | 169 | 46,2 % | -0.21 R |
| 15m | 147 | 55,8 % | -0.17 R |
| 4h | 47 | 59,6 % | -0.52 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 229 | 48,9 % | -0.29 R |
| 1-2 h | 227 | 52,0 % | -0.22 R |
| 30-59 min | 89 | 53,9 % | -0.19 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 191 | 46,1 % | -0.21 R |
| estocastico | 130 | 50,8 % | -0.28 R |
| fibonacci | 84 | 50,0 % | -0.16 R |
| soportes | 49 | 59,2 % | -0.55 R |
| velas | 24 | 66,7 % | -0.04 R |
| macd | 19 | 47,4 % | -0.02 R |
| barrida | 16 | 43,8 % | +0.12 R |
| fvg | 16 | 62,5 % | -0.81 R |
| bos | 10 | 70,0 % | -0.11 R |
| rsi | 5 | 60,0 % | -0.78 R |
| ruptura | 1 | 100,0 % | +0.22 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 121 | 51,2 % | -0.11 R |
| 16-20 h | 119 | 47,1 % | -0.27 R |
| 08-12 h | 85 | 49,4 % | -0.32 R |
| 00-04 h | 77 | 57,1 % | -0.40 R |
| 20-24 h | 76 | 51,3 % | -0.41 R |
| 04-08 h | 67 | 52,2 % | +0.01 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 249 | 50,2 % | -0.24 R |
| lateral (<20) | 184 | 48,4 % | -0.26 R |
| débil (20-25) | 112 | 57,1 % | -0.24 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 305 | 53,8 % | -0.20 R |
| alta | 128 | 38,3 % | -0.35 R |
| baja | 112 | 58,0 % | -0.24 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 259 | 55,2 % | -0.25 R |
| sin tendencia | 206 | 49,5 % | -0.18 R |
| en contra | 80 | 41,2 % | -0.42 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 395 | 50,9 % | -0.22 R |
| en contra | 148 | 51,4 % | -0.29 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 380 | 51,8 % | -0.21 R |
| a favor | 165 | 49,1 % | -0.33 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 23/11 14:30 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -3.60 % |
| 29/11 13:50 | XRP/USDT | 5m | VENDER | 100 min | fibonacci | -2.31 % |
| 27/11 01:50 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -2.08 % |
| 19/11 15:20 | XRP/USDT | 5m | COMPRAR | 100 min | fibonacci | -1.93 % |
| 29/11 20:50 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -1.92 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |
| 12/11 13:00 | BTC/USDT | 1h | COMPRAR | 120 min | bollinger | -1.73 % |
| 29/11 21:25 | ETH/USDT | 5m | COMPRAR | 100 min | estocastico | -1.57 % |
| 29/11 12:40 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -1.46 % |
| 04/08 22:00 | Oro (XAU/USD) | 4h | VENDER | 240 min | soportes | -1.40 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**892 señales** del 08/12/2020 al 27/11/2026. Acierto (precio a favor al vencer): **50,3 %** · resultado medio con SL/TP tras costes: **-0.10 R** · no se distingue del azar todavía (z = 0.2).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| franja = **00-04 h** | falla | 38,8 % en 80 | después 59,7 % en 62 casos | ❔ no se repite |
| fuerza_adx = **débil (20-25)** | falla | 38,8 % en 98 | después 51,5 % en 97 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 538 | 49,8 % | -0.12 R |
| 52-55 % | 299 | 51,2 % | -0.07 R |
| 55-58 % | 54 | 51,9 % | +0.04 R |
| ≥58 % | 1 | 0,0 % | -1.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| USD/CHF | 186 | 48,9 % | -0.08 R |
| Oro (XAU/USD) | 146 | 52,7 % | +0.12 R |
| GBP/JPY | 132 | 49,2 % | -0.30 R |
| SOL/USDT | 112 | 57,1 % | +0.02 R |
| ETH/USDT | 109 | 46,8 % | -0.35 R |
| EUR/GBP | 61 | 50,8 % | -0.14 R |
| USD/CAD | 46 | 52,2 % | +0.06 R |
| AUD/USD | 38 | 55,3 % | +0.18 R |
| GBP/USD | 34 | 47,1 % | -0.11 R |
| USD/JPY | 18 | 33,3 % | -0.06 R |
| EUR/JPY | 7 | 42,9 % | -0.77 R |
| XRP/USDT | 2 | 0,0 % | -1.07 R |
| BTC/USDT | 1 | 0,0 % | -1.02 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 449 | 50,3 % | -0.11 R |
| 1h | 228 | 47,4 % | -0.27 R |
| 1d | 162 | 52,5 % | +0.16 R |
| 15m | 53 | 56,6 % | +0.03 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 387 | 48,8 % | -0.17 R |
| 2-5 días | 305 | 54,8 % | +0.05 R |
| 12-24 h | 130 | 44,6 % | -0.34 R |
| 1-2 días | 70 | 50,0 % | +0.15 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 418 | 47,4 % | -0.09 R |
| bollinger | 269 | 51,3 % | -0.10 R |
| estocastico | 75 | 64,0 % | -0.01 R |
| barrida | 39 | 43,6 % | -0.25 R |
| velas | 39 | 56,4 % | +0.17 R |
| fibonacci | 15 | 40,0 % | -0.63 R |
| rsi | 13 | 61,5 % | -0.31 R |
| bos | 10 | 50,0 % | +0.15 R |
| choch | 7 | 42,9 % | -0.77 R |
| divergencia | 5 | 60,0 % | -0.13 R |
| supertrend | 5 | 40,0 % | -0.03 R |
| ruptura | 3 | 66,7 % | +0.30 R |
| order_block | 2 | 50,0 % | -0.02 R |
| medias | 1 | 100,0 % | +1.72 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 243 | 50,6 % | -0.02 R |
| 00-04 h | 142 | 47,9 % | -0.02 R |
| 08-12 h | 139 | 51,1 % | -0.16 R |
| 12-16 h | 130 | 54,6 % | -0.11 R |
| 16-20 h | 125 | 48,0 % | -0.23 R |
| 20-24 h | 113 | 49,6 % | -0.11 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 371 | 48,0 % | -0.14 R |
| lateral (<20) | 326 | 56,1 % | -0.09 R |
| débil (20-25) | 195 | 45,1 % | -0.02 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 502 | 49,8 % | -0.11 R |
| baja | 209 | 50,2 % | -0.08 R |
| alta | 181 | 51,9 % | -0.08 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 360 | 48,9 % | -0.10 R |
| sin tendencia | 301 | 50,5 % | -0.07 R |
| en contra | 231 | 52,4 % | -0.12 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 613 | 50,6 % | -0.10 R |
| en contra | 277 | 49,5 % | -0.10 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 585 | 50,8 % | -0.12 R |
| a favor | 307 | 49,5 % | -0.06 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 22/08 10:00 | ETH/USDT | 4h | VENDER | 480 min | soportes | -13.06 % |
| 13/11 05:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -11.84 % |
| 19/08 22:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.28 % |
| 25/08 06:00 | SOL/USDT | 4h | VENDER | 3600 min | estocastico | -9.14 % |
| 30/06 02:00 | SOL/USDT | 4h | VENDER | 3600 min | bollinger+estocastico | -8.99 % |
| 21/06 02:00 | SOL/USDT | 4h | COMPRAR | 2400 min | bollinger | -8.31 % |
| 04/02 21:00 | SOL/USDT | 4h | COMPRAR | 3600 min | estocastico | -7.83 % |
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
**56 señales** del 28/10/2026 al 29/11/2026. Acierto (precio a favor al vencer): **41,1 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = -1.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 29 | 41,4 % | -0.31 R |
| 52-55 % | 27 | 40,7 % | -0.28 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| SOL/USDT | 19 | 47,4 % | -0.09 R |
| USD/CHF | 18 | 44,4 % | -0.13 R |
| ETH/USDT | 7 | 14,3 % | -1.02 R |
| EUR/GBP | 5 | 40,0 % | -0.75 R |
| GBP/JPY | 4 | 25,0 % | -0.56 R |
| GBP/USD | 2 | 100,0 % | +1.40 R |
| XRP/USDT | 1 | 0,0 % | -1.06 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 41 | 41,5 % | -0.35 R |
| 1h | 9 | 44,4 % | -0.34 R |
| 15m | 6 | 33,3 % | +0.11 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-5 días | 29 | 37,9 % | -0.35 R |
| 4-12 h | 16 | 37,5 % | -0.39 R |
| 1-2 días | 6 | 66,7 % | +0.31 R |
| 12-24 h | 5 | 40,0 % | -0.09 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 27 | 40,7 % | -0.28 R |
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
| 16-20 h | 9 | 44,4 % | -0.36 R |
| 04-08 h | 7 | 42,9 % | +0.06 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 39 | 41,0 % | -0.40 R |
| lateral (<20) | 9 | 66,7 % | +0.28 R |
| débil (20-25) | 8 | 12,5 % | -0.46 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 40 | 35,0 % | -0.18 R |
| alta | 12 | 41,7 % | -1.04 R |
| baja | 4 | 100,0 % | +0.56 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| sin tendencia | 33 | 24,2 % | -0.60 R |
| en contra | 13 | 69,2 % | +0.10 R |
| a favor | 10 | 60,0 % | +0.74 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 49 | 34,7 % | -0.49 R |
| en contra | 4 | 75,0 % | +0.92 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 46 | 37,0 % | -0.40 R |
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
