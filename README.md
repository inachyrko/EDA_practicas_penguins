# Auditoría de mediciones de campo — palmerpenguins

## Objetivo
El objetivo del proyecto es evaluar la calidad de los datos:
¿qué calidad tienen las medidas de los pingüinos en las islas Torgersen, Biscoe y Dream entre los años 2007 y 2009,
y qué ausencias hay?

## Datos
- **Fuente:** conjunto `penguins` del paquete de R `palmerpenguins`, con mediciones de pingüinos del archipiélago Palmer
  (Antártida).
- **Documentación oficial:** https://vincentarelbundock.github.io/Rdatasets/doc/palmerpenguins/penguins.html
- **Versión usada:** copia local `datos/datos.csv` (procedente de plotnine), con 344 filas y 8 columnas.
- **Unidad de observación:** cada fila es un pingüino medido, con su especie, isla, sexo, año y medidas físicas.
- **Unidades:** longitud y profundidad del pico y longitud de la aleta en milímetros (mm); masa corporal en gramos (g); `year`
  es el año de la campaña de medición (2007–2009).


## Cómo ejecutar
1. Clonar el repositorio:
   `git clone https://github.com/<usuario>/EDA_practicas_penguins.git`
2. Instalar las librerías necesarias:
   `pip install pandas numpy matplotlib jupyter`
3. Abrir `notebook_eda.ipynb` en Jupyter o VS Code.
4. Ejecutar todas las celdas en orden (*Run All*).

## Conclusiones principales
**Hallazgo 1 – Completitud de los datos:** Las variables especie, isla y año están completas (344 registros). 
Las cuatro medidas físicas tienen 342 valores: faltan en 2 pingüinos (filas 3 y 271) que no tienen ninguna medida. 
El sexo es la variable menos completa, con 11 ausencias (9 de ellas en pingüinos con medidas). Por tanto, las medidas
físicas se pueden describir con suficiente información; los análisis por sexo deben acompañarse de una advertencia.

**Hallazgo 2 – Medidas físicas:** La masa corporal tiene una mediana de 4050 g y la aleta de 197 mm. 
Ambas distribuciones son ligeramente asimétricas hacia la derecha y muestran varios picos, lo que podría indicar que
se mezclan especies de distinto tamaño. No se detectan valores atípicos según la regla del RIC.

**Limitaciones:**
- Los datos son una muestra de pingüinos observados cerca de la estación Palmer en tres islas entre 2007 y 2009;
   no es un censo y no permite estimar la abundancia de las especies.
- Las medias globales mezclan especies diferentes, por lo que no describen a un "pingüino típico".
- Las ausencias de sexo limitan cualquier comparación entre machos y hembras.
- Este análisis es descriptivo: no permite afirmar causas.

## Autora
Ina Chyrko
