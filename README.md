# El impacto de las nuevas tecnologías en la sociedad: visualización del futuro

Proyecto integrador (8 semanas). Repositorio con código en Python, análisis y artefactos de presentación.

## Integrantes
- Mosiah Torres (UIDE) — Fecha: 24/08/2025

## Objetivo del programa
Analizar el impacto de **IA generativa**, **IoT** y **Teletrabajo** en la sociedad (adopción, percepción y productividad) entre 2015–2025, y **visualizar escenarios 2026–2030**. Se emplea programación funcional para el análisis y se generan reportes y gráficos.

## Principales funcionalidades
- Carga de datos (CSV).
- Cálculo de métricas (CAGR, correlaciones, productividad).
- Detección de patrones, diferencias y similitudes.
- Proyección simple 2026–2030.
- Generación de reporte Markdown + gráfico de tendencias.

## Estructura
```
.
├── data/
│   └── impacto_tecnologias_2015_2025.csv
├── output/
│   ├── reporte.md
│   └── tendencias.png
├── src/
│   ├── analysis.py
│   ├── report.py
│   └── cli.py
├── presentacion/
│   └── slides_outline.md
├── video/
│   └── guion_demo.md
├── cronograma.md
├── requirements.txt
└── README.md
```

## Cómo ejecutar
Requiere Python 3.10+ y librerías de `requirements.txt`.

```bash
# 1) Crear entorno (opcional) e instalar:
pip install -r requirements.txt

# 2) Ver análisis en consola
python -m src.cli analyze

# 3) Generar reporte y gráfico
python -m src.cli report
```

## Marco de integración (4 unidades)
- **U1 Programación**: estructuras, funciones puras, CLI.
- **U2 Datos y Software**: uso de `pandas`/`numpy`, diseño modular, métricas.
- **U3 Programación funcional**: `map/filter`, funciones puras, `dataclass`, composición.
- **U4 Visualización y Comunicación**: `matplotlib`, reporte Markdown, presentación y video.

## Limitaciones
Datos **sintéticos**; las correlaciones no implican causalidad. La proyección lineal es un MVP para fines educativos.

---

© 2025 Mosiah Torres — Uso académico
