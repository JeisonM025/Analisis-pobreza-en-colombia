# 📊 Análisis Estadístico – Pobreza Monetaria en Colombia (2022–2024)
## Jeison Malagon | Diseño Estadístico para Datos Estructurados y No Estructurados

---

## Propósito

Análisis estadístico de la pobreza monetaria en Colombia (2022–2024) usando datos oficiales del DANE, con un breve analisis para el sector bancario. Todos los p-valores son resultados reales calculados al ejecutar el notebook — incluyendo resultados no significativos, que son igual de válidos e informativos.

---

## Archivos del proyecto

```
Proyecto
├── pobreza_colombia_dane.csv            ← Dataset 
├── analisis_pobreza_colombia.ipynb      ← Jupyter Notebook 
├── informe_pobreza_finandina_final.docx ← Informe 
└── README.md                            ← Este archivo
```

---

## Dataset: `pobreza_colombia_dane.csv`

| Columna | Descripción | Tipo |
|---------|-------------|------|
| `dominio` | Ciudad, departamento o dominio nacional | Texto |
| `tipo_dominio` | Ciudad / Departamento / Dominio | Categórica |
| `año` | Año de medición (2022, 2023, 2024) | Numérico |
| `pobreza_monetaria_pct` | % de población bajo línea de pobreza | Numérico |
| `pobreza_extrema_pct` | % de población bajo línea de pobreza extrema | Numérico |
| `coeficiente_gini` | Índice de desigualdad del ingreso | Numérico |
| `linea_pobreza_percapita` | Umbral mensual per cápita (COP) | Numérico |
| `region` | Región geográfica | Categórica |
| `zona` | Urbana / Mixta / Rural / Nacional | Categórica |

**Fuente:** DANE – Boletines técnicos de Pobreza Monetaria 2022, 2023 y 2024.

---

## 🔬 Pruebas estadísticas y p-valores reales

| # | Prueba | n | p-valor | Resultado |
|---|--------|---|---------|-----------|
| 1 | Shapiro-Wilk 2022 | 46 | **0,0817** |  NO rechaza H₀ |
| 2 | Shapiro-Wilk 2023 | 46 | **0,0759** |  NO rechaza H₀ |
| 3 | Shapiro-Wilk 2024 | 46 | **0,0247** |  Rechaza H₀ |
| 4 | Kruskal-Wallis (regiones) | 46 | **0,0006** | Rechaza H₀ |
| 5 | Mann-Whitney (Caribe>Andina) | 34 | **<0,0001** |  Rechaza H₀ |
| 6 | Spearman (deptos pob-Gini) | 23 | **<0,0001** | Rechaza H₀ |
| 7 | Spearman (ciudades pob-Gini) | 23 | **0,0912** |  NO rechaza H₀ |
| 8 | Kruskal-Wallis (ciudad vs depto) | 46 | **0,4752** |  NO rechaza H₀ |
| 9 | Spearman (pob vs extrema) | 138 | **<0,0001** | Rechaza H₀ |
| 10 | Regresión OLS (tendencia) | 3 | **0,1789** | NO rechaza H₀ |

---

## Librerías Python requeridas

```bash
pip install pandas numpy matplotlib seaborn scipy
```

##  Ejecución

### Jupyter local
```bash
jupyter notebook analisis_pobreza_colombia.ipynb
```
Colocar `pobreza_colombia_dane.csv` en la misma carpeta.

### Google Colab
1. Subir el `.ipynb` a Colab
2. Subir el CSV: `from google.colab import files; files.upload()`
3. Runtime → Run all

---

##  Fuentes verificadas

- DANE (2023a). Pobreza Monetaria Departamental 2022. https://www.dane.gov.co
- DANE (2024a). Boletín técnico Pobreza Monetaria 2023. https://www.dane.gov.co
- DANE (2025a). Boletín técnico Pobreza Monetaria 2024. https://www.dane.gov.co
- DNP (2025). Pobreza monetaria nivel más bajo 13 años. https://www.dnp.gov.co
- Banca de las Oportunidades y SFC (2024). Reporte de Inclusión Financiera 2023.

---

