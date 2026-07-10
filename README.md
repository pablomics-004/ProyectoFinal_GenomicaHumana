# Análisis de Variantes Patogénicas y Anotación Funcional (ClinVar & VEP)

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626.svg?&logo=Jupyter&logoColor=white)](https://jupyter.org/)
[![Data: ClinVar & VEP](https://img.shields.io/badge/Data-ClinVar_%7C_VEP-green.svg)]()

> Pipeline de análisis bioinformático para la identificación, anotación de consecuencias y evaluación de enriquecimiento funcional de variantes mendelianas patogénicas en el genoma humano.

## Resumen

Este repositorio contiene un flujo de trabajo computacional enfocado en el análisis de variantes genéticas de importancia clínica. Utilizando la base de datos de ClinVar (ensamblaje GRCh38), el proyecto filtra variantes estrictamente patogénicas y evalúa su impacto utilizando el *Variant Effect Predictor* (VEP). Adicionalmente, se integra un análisis de enriquecimiento funcional para interpretar biológicamente los resultados en el contexto de fenotipos mendelianos reportados en OMIM.

## Flujo de Trabajo y Metodología

El análisis se divide en dos fases principales, documentadas en sus respectivos Jupyter Notebooks:

### 1. Filtrado y Anotación de Variantes (`analisis_VEP.ipynb`)
- **Procesamiento de ClinVar:** Se extraen las variantes del ensamblaje `GRCh38` mediante scripts de `awk`.
- **Filtros de Patogenicidad:** Se retienen exclusivamente las variantes con significancia clínica `Pathogenic` o `Likely_pathogenic`, descartando clasificaciones benignas, inciertas (VUS) o conflictivas.
- **Asociación a Fenotipos:** Se extraen las variantes asociadas a enfermedades mendelianas presentes en la base de datos OMIM.
- **Visualización:** Análisis de la distribución de variantes a lo largo de distintas regiones funcionales del genoma mediante gráficos de pastel.

### 2. Enriquecimiento Funcional (`analisis_ClinVar.ipynb`)
- **Herramienta DAVID:** Las variantes y genes filtrados son sometidos a un análisis de enriquecimiento utilizando la anotación humana como *background*.
- **Análisis Estadístico y Visual:** - Evaluación de la significancia estadística frente al background genómico.
  - Generación de diagramas de burbujas (*bubble charts*) donde el tamaño representa la frecuencia del término funcional y el gradiente de color indica su significancia corregida.

## Estructura del Repositorio

```text
.
├── data
│   ├── pathogenic_omim.vcf.zip
│   └── pathogenic_only.vcf.zip
├── docs
├── results
│   ├── plots
├── src
│   ├── analisis_ClinVar.ipynb
│   └── analisis_VEP.ipynb
└── tmp
```

## Requisitos e Instalación
Para ejecutar los notebooks de este repositorio, asegúrate de contar con un entorno de Python con las siguientes librerías instaladas:

```bash
# Instalación mediante conda
conda activate <nombre_entorno>
conda install pandas numpy matplotlib seaborn jupyterlab
```

>Nota: El filtrado inicial de archivos VCF masivos (.vcf.gz) requiere un entorno basado en Unix/Linux con awk y zcat instalados.

# Uso
Descarga la versión más reciente del VCF de ClinVar para GRCh38 y colócalo en el directorio `data/`.

Ejecuta secuencialmente los notebooks. Es fundamental correr primero `analisis_VEP.ipynb` para generar los sets de datos filtrados que posteriormente consumirá `analisis_ClinVar.ipynb`.

```bash
jupyter lab
```

# Referencias y Fuentes de Datos
* [ClinVar (NCBI)](https://www.ncbi.nlm.nih.gov/clinvar/) - Archivo y base de datos de relaciones clínicas.
* [Ensembl VEP](https://www.ensembl.org/info/docs/tools/vep/index.html) - Predicción de efectos de variantes.
* [OMIM](https://www.omim.org) - Online Mendelian Inheritance in Man.
* [DAVID Bioinformatics Resources](https://davidbioinformatics.nih.gov) - Base de datos para anotación funcional.
