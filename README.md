# Gestión de Operaciones — Grupo 1 (AutoPartes Sur)

## Pronóstico de demanda y planificación agregada de la producción

Proyecto semestral de **Gestión de Operaciones** (Universidad San Sebastián, Sede Bellavista) para el caso **AutoPartes Sur** (filtros de aire automotrices).

### Estructura del repositorio

```text
.
├── Proyecto_AutoPartes_Sur_Sprint1_y_Sprint2.ipynb   # Notebook integrado (Parte I + Parte II en CPLEX)
├── dashboard_resultados.html                         # Dashboard interactivo autocontenido (Panel Parte I y II + sliders CPLEX)
├── Informe_Final_AutoPartes_Sur.docx                 # Informe ejecutivo final
├── datos/
│   └── Proyecto_Filtros_Automotrices.xlsx            # Fuente única de datos (Demanda_Historica y Parametros)
└── resultados/                                       # Tablas CSV, gráficos PNG y modelo .lp generados por el notebook
```

### Resumen de resultados
- **Sprint 1 — Pronóstico (SARIMA `(2,0,2)(0,1,1)₁₂`):** MAE `438,57`, RMSE `502,41`, MAPE `4,63%`, sesgo `−92,80` filtros en validación 2024; proyección 2025 de **115.529 filtros** con intervalos al 95%.
- **Sprint 2 — Planificación agregada (IBM ILOG CPLEX / `docplex`):** óptimo verificado (`código 101`, `gap = 0,0000%`) con costo total mínimo de **\$701.426.409 CLP** (`\$6.071/filtro`), dotación de `12 → 19` trabajadores (`7` contrataciones, `0` despidos), `246,1 h` extra, `0` subcontratación y `0` backlog al cierre de diciembre.
- **Sensibilidad y equilibrio gaussiano:** 6 escenarios operacionales comparados + escenario de equilibrio bajo demanda normal con recargo `+50%` a contrataciones adicionales y margen de literatura (`27,85%` = `\$2.341/filtro` → `\$10.000 c/IVA`), alcanzando equilibrio en $z^* = +0{,}1206\,\sigma$ (`+643` filtros, `\$705.689.360 CLP`).

### Ejecución en Google Colab o local
1. Abrir `Proyecto_AutoPartes_Sur_Sprint1_y_Sprint2.ipynb` en Google Colab o Jupyter.
2. Ejecutar todas las celdas en orden (*Entorno de ejecución → Reiniciar sesión y ejecutar todo*).
3. El notebook detecta `datos/Proyecto_Filtros_Automotrices.xlsx` (o lo descarga automáticamente desde GitHub en Colab), instala `docplex` y `cplex` automáticamente si no están disponibles, guarda todos los CSV/PNG/LP en `resultados/` y regenera `dashboard_resultados.html` en la raíz.
