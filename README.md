# tfm-clasificacion-reclamos-nlp

Notebook: `TFM_Solari_Experimentos_Colab.ipynb` (Google Colab, GPU T4).
Resultados: carpeta `resultados/`.

| Control | Archivos |
|---|---|
| Casi duplicados | `main_casi_dup_*.csv`, `duplicados_exactos_por_clase.csv` |
| Bootstrap emparejado y McNemar | `main_ic95_f1.csv`, `main_diferencias_f1.csv`, `tabla11_mcnemar.csv` |
| Sensibilidad de RoBERTa-base | `sensibilidad_roberta.csv` |
| Partición temporal | `temporal_*.csv` |
| Partición agrupada | `agrupada_*.csv` |
| Latencia texto a categoría | `latencia.csv` |
| Tablas del documento | `tabla7_*.csv` a `tabla12_*.csv` |
| Análisis de errores (LIME) | `errores_lime.csv`, `errores_confusiones.csv` |

Semillas: 42, 43 y 44. Entorno: ver `resultados/entorno.json`.
Los datos provienen de la CFPB Consumer Complaint Database. El notebook descarga
y vuelve a generar la muestra de 60 000 reclamos.