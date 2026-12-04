# Informe de aciertos y errores
Generado automáticamente. Un patrón solo cuenta si aparece en la primera mitad de los datos y se repite en la segunda; los fallos sueltos son normales y no se corrigen uno a uno.

## Simulación sobre el pasado — corto plazo (30 min a 4 h)
**647 señales** del 11/09/2025 al 04/12/2026. Acierto (precio a favor al vencer): **50,2 %** · resultado medio con SL/TP tras costes: **-0.18 R** · no se distingue del azar todavía (z = 0.1).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 448 | 50,7 % | -0.25 R |
| 52-55 % | 176 | 47,7 % | -0.01 R |
| ≥58 % | 12 | 58,3 % | -0.26 R |
| 55-58 % | 11 | 63,6 % | +0.24 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 151 | 49,7 % | -0.33 R |
| EUR/GBP | 96 | 51,0 % | -0.19 R |
| SOL/USDT | 87 | 50,6 % | -0.16 R |
| Oro (XAU/USD) | 71 | 49,3 % | -0.46 R |
| GBP/JPY | 65 | 50,8 % | -0.07 R |
| USD/JPY | 56 | 58,9 % | +0.02 R |
| BTC/USDT | 39 | 43,6 % | -0.14 R |
| ETH/USDT | 30 | 33,3 % | -0.04 R |
| USD/CHF | 15 | 60,0 % | +0.07 R |
| XRP/USDT | 13 | 53,8 % | +0.50 R |
| GBP/USD | 12 | 41,7 % | -0.46 R |
| AUD/USD | 10 | 60,0 % | +0.62 R |
| EUR/USD | 2 | 100,0 % | +0.94 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1h | 249 | 49,0 % | -0.18 R |
| 15m | 200 | 52,0 % | -0.16 R |
| 5m | 123 | 45,5 % | -0.12 R |
| 4h | 75 | 57,3 % | -0.29 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 2-4 h | 331 | 52,3 % | -0.22 R |
| 1-2 h | 170 | 45,9 % | -0.12 R |
| 30-59 min | 146 | 50,7 % | -0.15 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 195 | 50,3 % | -0.24 R |
| estocastico | 188 | 46,3 % | -0.22 R |
| fibonacci | 66 | 56,1 % | -0.01 R |
| soportes | 60 | 50,0 % | -0.49 R |
| velas | 52 | 59,6 % | +0.04 R |
| barrida | 39 | 48,7 % | +0.13 R |
| bos | 32 | 50,0 % | -0.02 R |
| divergencia | 9 | 44,4 % | -0.22 R |
| rsi | 6 | 66,7 % | -0.42 R |
| macd | 3 | 0,0 % | -0.89 R |
| order_block | 2 | 0,0 % | -0.08 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 12-16 h | 143 | 48,3 % | -0.20 R |
| 16-20 h | 135 | 51,9 % | +0.02 R |
| 08-12 h | 103 | 47,6 % | -0.23 R |
| 04-08 h | 91 | 49,5 % | -0.19 R |
| 00-04 h | 89 | 59,6 % | -0.22 R |
| 20-24 h | 86 | 45,3 % | -0.32 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 312 | 47,8 % | -0.22 R |
| lateral (<20) | 210 | 51,0 % | -0.18 R |
| débil (20-25) | 125 | 55,2 % | -0.06 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 318 | 49,1 % | -0.14 R |
| alta | 174 | 43,7 % | -0.18 R |
| baja | 155 | 60,0 % | -0.25 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 278 | 52,9 % | -0.15 R |
| sin tendencia | 244 | 50,0 % | -0.17 R |
| en contra | 125 | 44,8 % | -0.24 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 479 | 50,5 % | -0.17 R |
| en contra | 162 | 50,0 % | -0.19 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 443 | 50,8 % | -0.19 R |
| a favor | 204 | 49,0 % | -0.14 R |

### Los 10 fallos más grandes (para revisar a mano en el gráfico)
| Fecha (España) | Mercado | Velas | Acción | Plazo | Estrategias | Movimiento |
|---|---|---|---|---|---|---|
| 19/08 20:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -5.31 % |
| 03/12 14:20 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -4.04 % |
| 03/12 06:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -3.19 % |
| 03/12 14:20 | ETH/USDT | 5m | VENDER | 100 min | estocastico | -3.02 % |
| 03/12 22:05 | SOL/USDT | 5m | VENDER | 100 min | estocastico | -3.00 % |
| 03/12 15:00 | BTC/USDT | 5m | VENDER | 100 min | estocastico | -2.97 % |
| 03/12 05:50 | ETH/USDT | 5m | COMPRAR | 100 min | estocastico | -2.59 % |
| 03/12 12:15 | SOL/USDT | 5m | COMPRAR | 100 min | estocastico | -2.13 % |
| 22/08 01:00 | SOL/USDT | 1h | VENDER | 180 min | bollinger | -2.04 % |
| 15/11 03:00 | XRP/USDT | 15m | VENDER | 45 min | barrida | -1.91 % |

## Simulación sobre el pasado — medio plazo (más de 4 h a 5 días)
**819 señales** del 01/02/2021 al 03/12/2026. Acierto (precio a favor al vencer): **50,5 %** · resultado medio con SL/TP tras costes: **-0.12 R** · no se distingue del azar todavía (z = 0.3).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
| Grupo | Qué hace | Primera mitad | Segunda mitad | Estado |
|---|---|---|---|---|
| fuerza_adx = **débil (20-25)** | falla | 34,8 % en 89 | después 49,5 % en 93 casos | ❔ no se repite |

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 484 | 50,0 % | -0.14 R |
| 52-55 % | 277 | 51,3 % | -0.06 R |
| 55-58 % | 57 | 52,6 % | -0.17 R |
| ≥58 % | 1 | 0,0 % | -1.10 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| GBP/JPY | 149 | 47,7 % | -0.27 R |
| SOL/USDT | 136 | 58,1 % | +0.04 R |
| USD/CHF | 136 | 50,7 % | -0.08 R |
| Oro (XAU/USD) | 125 | 51,2 % | -0.00 R |
| ETH/USDT | 114 | 46,5 % | -0.25 R |
| EUR/GBP | 47 | 48,9 % | -0.57 R |
| GBP/USD | 37 | 40,5 % | +0.03 R |
| AUD/USD | 34 | 52,9 % | +0.22 R |
| USD/CAD | 30 | 60,0 % | -0.01 R |
| EUR/JPY | 5 | 40,0 % | -0.64 R |
| XRP/USDT | 4 | 25,0 % | -0.15 R |
| BTC/USDT | 2 | 50,0 % | +0.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4h | 408 | 51,2 % | -0.12 R |
| 1h | 222 | 47,7 % | -0.23 R |
| 1d | 142 | 51,4 % | +0.06 R |
| 15m | 47 | 55,3 % | -0.06 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 4-12 h | 311 | 49,5 % | -0.17 R |
| 2-5 días | 278 | 54,0 % | -0.05 R |
| 12-24 h | 148 | 44,6 % | -0.26 R |
| 1-2 días | 82 | 53,7 % | +0.12 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| soportes | 364 | 46,7 % | -0.18 R |
| bollinger | 267 | 53,2 % | -0.05 R |
| estocastico | 80 | 62,5 % | +0.01 R |
| barrida | 32 | 46,9 % | +0.03 R |
| fibonacci | 31 | 48,4 % | -0.34 R |
| velas | 27 | 59,3 % | -0.15 R |
| supertrend | 11 | 27,3 % | +0.17 R |
| rsi | 8 | 50,0 % | -0.29 R |
| choch | 5 | 40,0 % | -0.64 R |
| order_block | 3 | 66,7 % | -0.35 R |
| ruptura | 3 | 66,7 % | +0.30 R |
| divergencia | 2 | 50,0 % | -1.16 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 04-08 h | 219 | 50,7 % | -0.04 R |
| 00-04 h | 135 | 48,1 % | -0.02 R |
| 20-24 h | 121 | 52,1 % | -0.20 R |
| 16-20 h | 117 | 53,0 % | -0.17 R |
| 12-16 h | 116 | 53,4 % | -0.14 R |
| 08-12 h | 111 | 45,9 % | -0.21 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 339 | 49,0 % | -0.16 R |
| lateral (<20) | 298 | 57,4 % | -0.15 R |
| débil (20-25) | 182 | 42,3 % | +0.01 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 448 | 50,4 % | -0.13 R |
| baja | 197 | 51,8 % | -0.06 R |
| alta | 174 | 49,4 % | -0.14 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 329 | 49,5 % | -0.14 R |
| sin tendencia | 275 | 50,2 % | -0.10 R |
| en contra | 215 | 52,6 % | -0.11 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 582 | 51,5 % | -0.11 R |
| en contra | 234 | 48,3 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 533 | 50,7 % | -0.11 R |
| a favor | 286 | 50,3 % | -0.13 R |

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
**135 señales** del 28/10/2026 al 04/12/2026. Acierto (precio a favor al vencer): **54,1 %** · resultado medio con SL/TP tras costes: **-0.30 R** · no se distingue del azar todavía (z = 0.9).

### Patrones (encontrados en la primera mitad y comprobados en la segunda)
Ningún grupo se aparta claramente del 50 % todavía (o faltan casos).

### ¿La confianza sirve? (si funciona, los tramos altos deberían acertar más)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| <52 % | 90 | 52,2 % | -0.48 R |
| 52-55 % | 38 | 55,3 % | +0.06 R |
| 55-58 % | 7 | 71,4 % | +0.13 R |

### Por mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| EUR/JPY | 32 | 43,8 % | -0.55 R |
| USD/JPY | 29 | 69,0 % | -0.04 R |
| BTC/USDT | 24 | 45,8 % | -0.37 R |
| USD/CHF | 14 | 50,0 % | -0.02 R |
| EUR/GBP | 7 | 57,1 % | -0.29 R |
| ETH/USDT | 6 | 66,7 % | -0.31 R |
| USD/CAD | 6 | 66,7 % | +0.00 R |
| XRP/USDT | 6 | 50,0 % | -0.67 R |
| GBP/JPY | 5 | 40,0 % | -1.17 R |
| SOL/USDT | 4 | 50,0 % | -0.54 R |
| Oro (XAU/USD) | 2 | 100,0 % | +1.23 R |

### Por temporalidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 5m | 74 | 62,2 % | -0.23 R |
| 15m | 46 | 50,0 % | -0.28 R |
| 1h | 15 | 26,7 % | -0.70 R |

### Por plazo
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 1-2 h | 102 | 54,9 % | -0.21 R |
| 30-59 min | 21 | 52,4 % | -0.74 R |
| 2-4 h | 12 | 50,0 % | -0.26 R |

### Por estrategia
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| bollinger | 38 | 34,2 % | -0.54 R |
| soportes | 38 | 65,8 % | -0.22 R |
| estocastico | 20 | 60,0 % | -0.28 R |
| barrida | 15 | 46,7 % | -0.09 R |
| rsi | 11 | 54,5 % | -0.53 R |
| fibonacci | 9 | 66,7 % | -0.12 R |
| order_block | 4 | 75,0 % | +0.32 R |
| velas | 2 | 100,0 % | +1.23 R |
| ruptura | 2 | 50,0 % | -0.64 R |
| macd | 1 | 0,0 % | -1.20 R |
| supertrend | 1 | 100,0 % | -1.10 R |

### Por franja horaria (hora de España)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| 00-04 h | 36 | 66,7 % | -0.31 R |
| 08-12 h | 35 | 57,1 % | -0.09 R |
| 20-24 h | 20 | 45,0 % | -0.22 R |
| 04-08 h | 19 | 42,1 % | -0.37 R |
| 12-16 h | 13 | 53,8 % | -0.94 R |
| 16-20 h | 12 | 41,7 % | -0.25 R |

### Por fuerza de la tendencia (ADX)
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| fuerte (≥25) | 61 | 47,5 % | -0.15 R |
| lateral (<20) | 42 | 64,3 % | -0.35 R |
| débil (20-25) | 32 | 53,1 % | -0.52 R |

### Por volatilidad
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| normal | 77 | 51,9 % | -0.39 R |
| alta | 34 | 52,9 % | -0.40 R |
| baja | 24 | 62,5 % | +0.13 R |

### A favor o en contra de la tendencia del plazo mayor
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor | 48 | 56,2 % | -0.31 R |
| sin tendencia | 48 | 58,3 % | -0.23 R |
| en contra | 39 | 46,2 % | -0.37 R |

### Zona premium/discount
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| a favor (barato al comprar / caro al vender) | 95 | 50,5 % | -0.37 R |
| en contra | 40 | 62,5 % | -0.13 R |

### Estructura de mercado
| Grupo | Casos | Acierto | Resultado medio SL/TP |
|---|---|---|---|
| en contra | 93 | 50,5 % | -0.35 R |
| a favor | 42 | 61,9 % | -0.19 R |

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
