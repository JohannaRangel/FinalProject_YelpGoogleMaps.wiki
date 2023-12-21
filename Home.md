# Welcome to the wiki!

> [!IMPORTANT]
> _This activity (purely educational) corresponds to the final project of Bootcamp Henry - Data Science. It is part of our portfolio of practices that has allowed us to improve Data Science skills with real-world problems and data sets._

![portada](https://github.com/JohannaRangel/ProyectoFinal_YelpGoogleMaps/raw/main/assets/portada.png)


# Final Project - Yelp_GoogleMaps

## Guidelines<br />

## Executive Summary<br />
* Metodology
---
## Technical Report<br />

## Conclusions and Acknowledgments<br />

## Contributors<br />

| <img src="https://avatars.githubusercontent.com/u/137807368?v=4" width=115><br>Francisco Rombini | <img src="https://avatars.githubusercontent.com/u/135461711?v=4" width=115><br>Gabriel Verón | <img src="https://avatars.githubusercontent.com/u/120042696?v=4" width=115><br>Gretel Sanchez | <img src="https://avatars.githubusercontent.com/JohannaRangel" width=115><br>Johanna Rangel | <img src="https://avatars.githubusercontent.com/u/121000341?v=4" width=115><br>Uriel Cerecero
| :---: | :---: | :---: | :---: | :---:
|[![github](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Frombini/) | [![github](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/EGabrielV/) | [![github](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/KGSanchezM/) | [![github](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JohannaRangel/) | [![github](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JUrielCerecero/)
|[![Linkdin](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/franciscorombini/) | [![Linkdin](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eduardo-gabriel-ver%C3%B3n-86897a230/) | [![Linkdin](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karensanchezmijangos/) | [![Linkdin](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rangeljohanna/) | [![Linkdin](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jorge-uriel-cerecero-estrada-609260284/)
|[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:frankrombini@gmail.com) | [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gabrielveron2011@gmail.com) | [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gret2701@gmail.com) | [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:johannarangel14@gmail.com) | [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:urielcerecero1994@gmail.com)



<details>

 **<summary></summary>**  

<div id='id_0' /> 

Generalities

[Go to the top of the guidelines](#id_0)

</details>

---

<details>

 **<summary></summary>**  
<div id='id_00' /> 

**Title**
# Sentiment Analysis in Reviews of Beauty Establishments
<br />

**Indice**
1. [Introducción](#idFP1)
[[my internal link|#idFP2]]
2. [Metodología](#idFP2)
3. [Análisis de Datos](#idFP3)
4. [Resultados y Conclusiones](#idFP4)
5. [Recomendaciones](#idFP5)
6. [Anexos](#idFP6)
<br />

<div id='idFP1' />

### Introducción

<br />
[Go to the top of the Executive Summary](#id_00)
<br />

<div id='idFP2' />
 
### Metodología
El Cross-Industry Standard Process for Data Mining (CRISP-DM) es una metodología estándar ampliamente utilizada para proyectos de minería de datos y análisis predictivo, sin embargo; sus pasos son igualmente aplicables al análisis exploratorio de datos (EDA) en los cuales nos hemos basado.<br />

![Metodología](https://raw.githubusercontent.com/JohannaRangel/DS_SoyHenry/main/M5/asset/metodo.png)<br />

**- Comprensión del negocio.** 
Se llevó a cabo un análisis detallado del mercado de alquileres a corto plazo a través de Airbnb. Se abordaron preguntas clave para identificar oportunidades de inversión: ¿Qué tendencias definen el mercado de alquileres?, ¿Cuál es la estacionalidad del negocio de Airbnb en ubicaciones específicas?, ¿Existe correlación entre la cantidad de reseñas y la tasa de ocupación o tarifas?, ¿En qué lugares y tipos de propiedades se podría considerar una inversión?, ¿Cuál es la mejor forma de invertir en Airbnb y sus alternativas?
 
**- Comprensión de los datos.** 
Se exploraron y recopilaron datos clave sobre el negocio de Airbnb, proporcionados por Henry (incluyendo calendarios de disponibilidad, listado de propiedades y reseñas). Estos datos fueron analizados para comprender la naturaleza de la información disponible.

**- Preparación de los datos.**
Se enfocó en la limpieza y transformación de datos. Esto implicó el tratamiento de valores nulos o faltantes, eliminación de duplicados y outliers, así como la normalización de formatos. Estas acciones se llevaron a cabo mediante Python y el Editor de Query de Power BI.

**- Análisis de datos.**
Se exploraron patrones relevantes, identificando tendencias en precios y disponibilidad en distintos momentos y ubicaciones. Además, se examinaron los diferentes tipos de alojamientos disponibles en Airbnb y sus características, así como las preferencias y satisfacción de los huéspedes.

**- Interpretación de los resultados.**
Se destacaron los patrones y tendencias identificados, resaltando las áreas de oportunidad y anomalías. Se hicieron énfasis en descubrir áreas potenciales de inversión más rentables.

**- Despliegue de los resultados.**
Se generaron informe técnico y ejecutivo, además de visualizaciones atractivas para presentar los hallazgos en Power BI. Las recomendaciones, fundamentadas en los datos analizados, se enfocarán en áreas ideales para invertir, tipos de propiedades más atractivas, zonas con mayor demanda, entre otros aspectos relevantes.<br />

[Ir al índice del Resumen Ejecutivo](#id00)
<br />

<div id='idRE3' />
 
### Análisis de Datos
<br />

[Ir al índice del Resumen Ejecutivo](#id00)
<br />

<div id='idRE4' />
 
### Resultados y Conclusiones

*Es importante considerar que los datos analizados se corresponden con un período que estuvo marcado por una pandemia a nivel global, lo que podría haber generado ciertas anomalías. Por lo tanto, se sugiere ampliar el estudio a diferentes periodos temporales para obtener una comprensión más completa y precisa.* <br />

[Ir al índice del Resumen Ejecutivo](#id00)
<br />

<div id='idRE5' />
 
### Recomendaciones 
<br />

[Ir al índice del Resumen Ejecutivo](#id00)
<br />

<div id='idRE6' />
 
### Anexos
## - Informe Propiedades


<br />

[Ir al índice del Resumen Ejecutivo](#id00)
<br />

</details>

---

<details>
 
  **<summary>Technical Report</summary>**  
<div id='id000' /> 

**Análisis Exploratorio de los datos en Python**

**Modelo Entidad Relación en Power BI**

[Ir al inicio del Informe Técnico](#id000)

</details>

---
<details>

**<summary>Conclusions and Acknowledgments</summary>**  

</details>


