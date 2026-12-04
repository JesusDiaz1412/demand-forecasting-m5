# demand-forecasting-m5

# Pronóstico de demanda a 28 días con Deep Learning (M5)

Proyecto final de Deep Learning. Pronóstico de ventas diarias a 28 días para
30,490 series (producto × tienda) del dataset M5 (Walmart), comparando MLP con
embeddings, GRU encoder–decoder y TCN contra baselines simples.

## Resultados principales (prueba, 28 días, 30,490 series)
| Método | WRMSSE |
|---|---|
| Naïve estacional (mejor baseline) | 0.8673 |
| **GRU (ensemble de 3 semillas)** | **0.6525** |

Mejora de ≈ 25 % sobre el mejor baseline. La prueba se evaluó una sola vez,
con el modelo elegido previamente con validación.
> Limitaciones: un solo origen de prueba; M5 es retail, no manufactura;
> las ventas no son demanda (no hay inventario ni quiebres); pronóstico puntual.

## Qué incluye
- Pipeline completo: carga, preprocesamiento, ventanas, partición temporal y pruebas anti-fuga.
- Métrica WRMSSE de 12 niveles, validada con baselines.
- Tres arquitecturas bajo el mismo protocolo (misma pérdida de Poisson, optimizador y partición).
- Variabilidad entre semillas y ensembles.
- Validación multi-origen (4 bloques de 28 días) y análisis de error por horizonte,
  tienda, categoría, rotación y covariables futuras.
- Aplicación a inventarios: stock objetivo con nivel de servicio del 95 %.

## Estructura del repositorio
- `notebooks/`: los cuatro notebooks, en orden. Empieza por `03_final_pipeline_completo.ipynb`.
- `docs/`: presentación y reporte.
- `results/`: tablas y figuras.
- `data/`: instrucciones para descargar M5.

## Cómo reproducirlo
1. Descarga M5 (ver `data/README.md`).
2. Abre el notebook en Google Colab con GPU (T4).
3. Ajusta `DATA_DIR` y `OUT_DIR` en la celda de configuración.
4. Ejecuta primero con `SMOKE = True` para verificar, y luego `SMOKE = False`.
Semillas: 42, 7 y 123. Tiempo aproximado: [...] horas en T4.

## Diseño experimental
- Partición temporal: entrenamiento hasta d_1885, validación d_1886–d_1913, prueba d_1914–d_1941.
- Selección de modelo solo con validación; la prueba se usa una vez.
- Tareas de regresión sobre series de tiempo con pérdida de Poisson y salida no negativa.

## Autor
Jesús Díaz Rodríguez · JesúsDíazRodríguezedu@gmail.com

## Licencia y datos
Código bajo licencia MIT. Los datos pertenecen a Walmart / Kaggle (M5) y no se redistribuyen.
