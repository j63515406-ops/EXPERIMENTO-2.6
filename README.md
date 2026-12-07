# Bot de tendencia/momentum 12h para BingX + Telegram + Railway (papel por defecto)

## Versión 5 · qué cambia y qué NO (leer primero)
**La estrategia, el stop, el trailing y los parámetros NO se tocan.** Con 177 operaciones en papel (R neto −0.076, t −0.53, error de ±0.29 R)
no hay base para cambiarlos: cualquier ajuste sería ajustar ruido. Lo que sí se corrige es lo que podía engañarte o costarte dinero real:

| Cambio | Por qué |
|---|---|
| `learn.py`: error **conjunto** por bloques + t de Student (G−1 gl) | El test anterior sumaba los errores de LONG y SHORT como si fueran independientes, pero comparten mercado (y en sentido contrario). En una simulación **sin ventaja alguna** (semanas independientes) daba falsos positivos del ~15 % al nivel 5 % y ~6 % en el umbral de Holm; ahora ~5 % y <1 %. Si el régimen de mercado persiste varias semanas, LONG/SHORT pasaba de falsos positivos de ~34 % / 17 % a ~14 % / 3 % usando bloques de 28 días, que es lo que se aplica a LONG/SHORT y BTC; se exigen ≥ 6 bloques |
| `learn.py`: «Últimas 20» avisa si vienen de 1-4 semanas | +1.05 R/op en 20 operaciones de una o dos rachas de mercado no es evidencia de mejora |
| `learn.py`: línea «Tiempo» | Semanas de papel necesarias para confirmar +0.09 R y +0.05 R con el error actual |
| `learn.py`: hipótesis «mismo sentido» ahora por mediana | Con ~35 abiertas en papel, «3+ en el mismo sentido» se cumplía siempre y nunca se podía medir |
| Etiqueta nueva `btc_with` + hipótesis nº 8 | Anota si cada operación fue a favor del régimen de BTC (cierre sobre/bajo su EMA200 en el TF del bot). Solo mide; no filtra en papel. `BTC_FILTER=true` (solo real) se adopta si learn.py lo marca como HALLAZGO |
| `analiza_csv.py --state` | Ahora usa la fuerza de la señal del papel: la cuenta simulada «elegida por fuerza, como el bot» antes se omitía con datos de papel |
| `trader.py` real: tamaño con la distancia real al stop | Antes se dimensionaba con el precio de la señal; con deslizamiento el riesgo en USDT superaba el fijado |
| `trader.py` real: al cerrar cancela **solo** las órdenes de esa operación | `cancel_all(símbolo)` borraba también los stops de otros bots en la misma cuenta. Un stop viejo que BingX no dejó cancelar al mover el trailing se recuerda y se limpia al cerrar |
| `trader.py`: guardado de estado a prueba de hilos | El aviso de stop (monitor) y el escáner podían tocar el mismo dict durante `json.dump` |

Una cuenta/subcuenta de BingX por bot: las posiciones se agregan por símbolo y sentido, así que dos bots sobre la misma moneda se pisarían.

Versión 4: el mismo motor que el bot de 4h (momentum, stop y trailing por ATR, avisos de cierre, lecciones), **reconfigurado
con lo que mostró el barrido de temporalidades**. Arranca en papel (`DRY_RUN=true`) y no envía ninguna orden a BingX.

## Qué mostró el backtest (73 monedas, 730 días, TEST = último 40 %, momentum 48 velas > 3 ATR, trailing 3 ATR)
| TF | n test | R neto | t | IC95 % | costes ×2 | sin «open» | cuenta (5 abiertas, 0.5 %) | criterios |
|---|---|---|---|---|---|---|---|---|
| 30m | 23 214 | −0.073 | −3.09 | [−0.114, −0.023] | −0.144 | — | −65.6 % | 1/8 |
| 1h | 13 842 | −0.026 | −0.72 | [−0.091, +0.049] | −0.077 | — | −26.2 % | 2/8 |
| 2h | 7 080 | −0.051 | −1.04 | [−0.132, +0.058] | −0.087 | — | −15.0 % | 2/8 |
| 4h | 3 582 | +0.026 | +0.48 | [−0.074, +0.135] | +0.001 | +0.025 | −9.6 % | 4/8 |
| 6h | 2 315 | +0.007 | +0.12 | [−0.103, +0.135] | −0.012 | +0.005 | +3.3 % | 4/8 |
| 8h | 1 642 | +0.076 | +1.09 | [−0.055, +0.216] | +0.059 | +0.072 | +5.3 % | 6/8 |
| **12h** | **1 071** | **+0.089** | **+1.36** | **[−0.038, +0.215]** | **+0.076** | **+0.072** | **+12.6 %** (dd −6.9 %) | **6/8** |
| 1d | 534 | +0.078 | +0.87 | [−0.093, +0.260] | +0.069 | **−0.022** | +5.2 % | 6/8 |

- Antes de comisiones el resultado ronda cero en todas las temporalidades; lo que cambia es el **coste en R**: 0.071 (30m) → 0.025 (4h) → 0.014 (12h).
  Al alargar la vela el coste se diluye, y de ahí sale casi toda la mejora.
- **12h** es la elegida: mejor R test, mejor cuenta simulada, aguanta costes ×2, LONG y SHORT positivos y sin las 5 mejores monedas.
  En TRAIN daba +0.081 y en TEST +0.089: no se desinfló fuera de muestra (lo normal es lo contrario).
- **1d se descarta**: su resultado positivo venía de 60 operaciones aún abiertas al final de los datos, marcadas a precio de mercado.
  Solo con las cerradas es −0.022. Desde esta versión `analiza_csv.py` lo comprueba (criterio 9) para todas.
- 8h da un resultado parecido con señales muy correlacionadas con las de 12h: no es una segunda opinión independiente, así que no se ejecutan juntas.

## Lo que NO está demostrado (leer antes de nada)
- **Ninguna temporalidad PASA**: 12h falla t ≥ 2 y el IC95 % incluye 0. El resultado es compatible con «ventaja pequeña» y con «cero».
- **Se eligió la mejor de 8 temporalidades.** Con 8 pruebas, que alguna llegue a t ≈ 1.4 por azar tiene una probabilidad alta (~50 % si fueran
  independientes), y el ganador de una búsqueda suele estar sobreestimado. Si hay ventaja real, probablemente es menor que +0.09 R.
- **Tiempo para validar**: en el test, 12h dio 3.7 señales/día, así que llegas a 300 operaciones en ~3 meses. Pero la incertidumbre
  la manda el calendario (las operaciones de una misma semana van juntas): con el error medido (SE 0.066 en 41 semanas) distinguir de 0 un efecto
  de +0.09 R exige ~90 semanas (~21 meses) de datos nuevos. El papel de unos meses puede **refutar** (si sale negativo), difícilmente **confirmar**.
- Con `MAX_OPEN=5` solo se toman ~12 % de las señales (hay ~35 abiertas a la vez); el resultado depende de **cuáles** se eligen
  (en la simulación entre +4.6 % y +22.6 %). `analiza_csv.py` ahora simula también la elección por fuerza de señal, que es la del bot.
- No se modela el funding; el deslizamiento real en monedas pequeñas suele superar el 0.03 %; el universo son monedas activas hoy.
  No es consejo financiero.

## Estrategias
- **momentum** (defecto): al cierre de una vela, si el precio se movió más de `MOM_THR` ATR en `MOM_LOOKBACK` velas
  (primer cierre que lo cumple), LONG si subió, SHORT si bajó.
- **donchian**: LONG si cierra sobre el máximo de `BREAK_LEN` velas y sobre la EMA`EMA_LEN`; SHORT al revés.
- Salida común: stop inicial `K_STOP` ATR; trailing a `K_TRAIL` ATR del extremo (solo a favor); sin objetivo fijo.
  Una operación por moneda. Costes: comisión + deslizamiento en R.

## Seguridad y cambios respecto a versiones anteriores
- **Papel sin tope** (`PAPER_MAX_OPEN=0`): registra todas las señales para juntar datos rápido; `MAX_OPEN` se simula después.
- **Freno semanal en real** (`WEEKLY_LOSS_R=6`): si las reales de 7 días suman ≤ −6 R no se abren más.
- **No reabre en la misma vela** en que cierra (igual que el backtest).
- **Señales viejas ignoradas** (`SIGNAL_MAX_AGE_SECS=900`): al arrancar no entra con el precio de una vela cerrada hace horas.
- Estado guardado de forma atómica; sin spam de Telegram por señales omitidas.

## Avisos de cierre (v3)
La regla solo sale por stop (trailing). Lo que avisa el bot:
- 🔁 cada vez que el trailing sube/baja el stop (`mueve tu stop a ...`);
- 🚨 **papel**: en cuanto el último precio toca el stop vigente (`WATCH_STOP`, comprobado cada `MONITOR_SECS`), sin esperar al cierre
  de la vela (en 1d eso eran hasta 24 h). La contabilidad sigue haciéndose al cierre de vela con la misma regla que el backtest;
- ⚠️ **señal contraria** sobre una moneda con operación abierta: se avisa y se anota; la regla NO cierra por eso (no hay evidencia);
- ✅/❌ al cerrar: resultado en R, pico y peor punto de la operación. En real el cierre se detecta cada `MONITOR_SECS` y, si no fue
  el stop (cierre manual), ya no se usa el nivel del stop como precio de salida.

## Aprendizaje (learn.py)
El bot **no se reajusta solo**: con unos cientos de operaciones casi toda "lección" es azar (tu screener: mejor t 1.58 frente a ~2.76
esperable por casualidad). En su lugar: **registra** cada operación con su contexto, **mide** 8 hipótesis fijas con error conjunto agrupado por
bloques y corrección de Holm, y solo marca un HALLAZGO si pasa Holm, mantiene el signo en las dos mitades y tiene ≥ 30 por grupo.
Informe por Telegram cada `LEARN_EVERY_HOURS` o a mano: `python learn.py --state state.json`.
Un hallazgo es una candidata: adóptala con `MIN_STRENGTH` / `COOLDOWN_LOSSES` / `MAX_SAME_DIR` / `BTC_FILTER` / `SIDE_FILTER` / `MAX_COST_R`
(`BTC_FILTER` también; solo actúan en REAL; el papel registra todo para seguir midiéndolos) y confírmala con operaciones nuevas.
Lo único que se corrige sin mucho riesgo son los **costes reales**: en real se guarda el precio de entrada ejecutado y learn.py avisa si el
deslizamiento medio supera lo supuesto en `SLIP_PCT`.

## Archivos
| Archivo | Función |
|---|---|
| main.py | Escáner por cierre de vela, señales, estado periódico |
| strategy.py | Señales (momentum, donchian) y regla de gestión única (`advance`) para backtest, papel y real |
| trader.py | Papel o real: apertura, trailing, cierre, estadísticas, freno semanal |
| backtest.py | Backtest con datos reales de BingX (`--strategy momentum|donchian`); guarda la fuerza de cada señal |
| analiza_csv.py | TRAIN/TEST, error agrupado por semana, costes ×2/×3, sin mejores monedas, sin «open», cuenta con MAX_OPEN (al azar y por fuerza), veredicto |
| learn.py | Lecciones de las operaciones cerradas: salidas, hipótesis fijas con Holm, señal contraria, costes reales |
| screener.py · selftest.py | Búsqueda masiva con calibración del azar y prueba del propio método |
| bingx.py · telegram_bot.py · indicators.py · config.py | Soporte |

## Paso 1 · Reproducir el backtest
```
pip install -r requirements.txt
python backtest.py --strategy momentum --tfs 12h,8h --symbols 100 --days 730 --max-bars 3000 --out trades_12h.csv
python analiza_csv.py --file trades_12h.csv --split-frac 0.6
```
Tarda ~1-2 min (pocas velas). Criterios fijos (9): n ≥ 300 en TEST · R > 0 con t ≥ 2 · IC95 % sin 0 · R > 0 con costes ×2 ·
sin las 5 mejores monedas · sin las operaciones «open» · LONG y SHORT > 0 · R train > 0 · cuenta con `MAX_OPEN` > 0. Solo «PASA» si se cumplen todos.

## Paso 2 · Papel (meses, no semanas)
Despliega con `DRY_RUN=true`. Recibirás: la señal con entrada y stop, **un único mensaje por cierre de vela** con todos los stops a mover,
🚨 si el precio toca un stop, ⚠️ si hay señal contraria, el resultado de cada cierre y las lecciones cada 7 días. Después:
```
python analiza_csv.py --state state.json --tf 12h
```
Todo lo del papel cuenta como fuera de muestra. Regla de lectura: si tras ≥ 300 operaciones y ≥ 12 semanas el R neto es ≤ 0 (o ≈ 0 con costes ×2),
**la ventaja del backtest no se confirma: apágalo**. Un PASA completo (t ≥ 2) puede tardar ~1.5-2 años; no bajes el listón para acortarlo.

## Paso 3 · Ejecución (opcional, en paralelo)
Con `DRY_RUN=false` y `BINGX_BASE_URL=https://open-api-vst.bingx.com` (demo, dinero ficticio) compruebas que stops, fills y trailing funcionan en BingX.
Eso valida la **ejecución**, no la ventaja. Dinero real solo con PASA y `RISK_PCT` pequeño. Entrada a mercado + STOP_MARKET; el trailing mueve el stop
en BingX (nuevo antes de cancelar el viejo); si no se puede colocar el stop inicial, la posición se cierra al instante.

## Railway
1. Sube todos los archivos a GitHub y despliega desde el repo. 2. Variables: las de `.env.example`
(mínimo `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`). **Las variables de Railway pisan los valores por defecto:**
borra las de bots anteriores. 3. Crea un Volume en `/data` y pon `STATE_FILE=/data/state.json`.
4. Claves de BingX solo en real: permisos de lectura y trading de futuros, sin retiros.
5. Si ya tienes desplegado el bot de 4h, este es un **servicio aparte** con su propio Volume y su propio `STATE_FILE`: no reutilices el `state.json` de 4h (mezclaría estadísticas y operaciones).

## Límites
- Las pérdidas de tendencia/momentum llegan en rachas; son normales aunque la estrategia fuera buena.
- No se modela el funding de los perpetuos; el deslizamiento real en monedas pequeñas suele superar el 0.03 %.
- El universo de backtest son monedas activas hoy (sesgo de supervivencia). No es consejo financiero.
