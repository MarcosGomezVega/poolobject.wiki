
| Nombre medida 1      | Lenguajes Soportados	  |
|----------------------|--------------------------|
| Propósito            | Identificar qué lenguajes de programación pueden ser analizados por Codacy. |
| **Método de aplicación | Se revisa la documentación oficial de Codacy y el soporte dentro de la herramienta. |
| Medición fórmula     | Lista de lenguajes soportados en Codacy. |
| Interpretación       | A mayor cantidad de lenguajes soportados, más flexible es la herramienta para distintos proyectos. |
| Tipo escala          | Nominal (lista de lenguajes). |
| Tipo medida          | Cualitativa. |
| Fuente de medición   | Documentación oficial de Codacy y opciones dentro de la plataforma. |




| Nombre medida 2      | Integración con repositorios |
|----------------------|-----------------------------|
| Propósito            | Evaluar la capacidad de Codacy para integrarse con plataformas de gestión de código. |
| Método de aplicación | Se revisa la documentación oficial y la configuración dentro de Codacy. |
| Medición fórmula     | Lista de repositorios compatibles (GitHub, GitLab, Bitbucket, etc.). |
| Interpretación       | Cuantas más integraciones tenga, más versátil será para distintos flujos de trabajo. |
| Tipo escala          | Nominal (lista de plataformas soportadas). |
| Tipo medida          | Cualitativa. |
| Fuente de medición   | Documentación oficial de Codacy y panel de configuración de repositorios. |



| Nombre medida 3      | Configuración de reglas  |
|----------------------|--------------------------|
| Propósito            | Evaluar si Codacy permite personalizar reglas de análisis para adaptar la evaluación de código a necesidades específicas. |
| Método de aplicación | Se revisa la documentación oficial y la sección "Quality Settings" dentro de Codacy. |
| Medición fórmula     | Verificación de la posibilidad de modificar, activar o desactivar reglas de análisis. |
| Interpretación       | Si permite configuración, la herramienta es más flexible y adaptable a diferentes proyectos. |
| Tipo escala          | Binaria (Sí/No). |
| Tipo medida          | Cualitativa. |
| Fuente de medición   | Documentación oficial de Codacy y configuración en la plataforma. |




| Nombre medida 4      | Análisis de deuda técnica |
|----------------------|--------------------------|
| Propósito            | Evaluar si Codacy permite identificar y cuantificar la deuda técnica en un proyecto de software. |
| Método de aplicación | Se revisa la documentación oficial y la sección de Issues en Codacy, observando la clasificación de problemas detectados. |
| Medición fórmula     | Presencia de problemas clasificados como "Code Style" y "Error Prone", que indican problemas de mantenibilidad y calidad del código. |
| Interpretación       | Si la herramienta detecta problemas relacionados con deuda técnica, puede ayudar a mejorar la calidad del software a largo plazo. |
| Tipo escala          | Binaria (Sí/No). |
| Tipo medida          | Cualitativa. |
| Fuente de medición   | Documentación oficial de Codacy y resultados del análisis en la plataforma. |



| Nombre medida 5      | Exportación de resultados |
|----------------------|--------------------------|
| Propósito            | Evaluar si Codacy permite exportar los resultados del análisis de código en diferentes formatos para su uso externo. |
| Método de aplicación | Se revisa la documentación oficial y la configuración dentro de Codacy en busca de opciones de exportación. |
| Medición fórmula     | Verificación de la presencia de opciones de exportación en formatos como CSV, HTML o XML. |
| Interpretación       | Si la herramienta permite exportar resultados, facilita la generación de reportes y el análisis fuera de la plataforma. |
| Tipo escala          | Binaria (Sí/No). |
| Tipo medida          | Cualitativa. |
| Fuente de medición   | Documentación oficial de Codacy y configuración en la plataforma. |


| Nombre medida 6      | Número de bugs 	   |
|----------------------|--------------------------|
| Propósito            | Evaluar la cantidad de errores críticos en el código que podrían afectar su funcionalidad. |
| Método de aplicación | Se revisa la sección de Issues en Codacy, filtrando por la categoría "Error Prone". |
| Medición fórmula     | Conteo total de los errores clasificados como "Error Prone" dentro del análisis de Codacy. |
| Interpretación       | Un mayor número de bugs indica una menor calidad del código y posibles fallos en su ejecución. |
| Tipo escala          | Escala de razón (valor numérico). |
| Tipo medida          | Cuantitativa. |
| Fuente de medición   | Análisis de Codacy en la sección Issues → Error Prone. |


| Nombre medida 7      | Número de code smells    |
|----------------------|--------------------------|
| Propósito            | Evaluar la cantidad de malas prácticas en el código que pueden afectar su mantenibilidad y calidad. |
| Método de aplicación | Se revisa la sección de Issues en Codacy, filtrando por la categoría "Code Style". |
| Medición fórmula     | Conteo total de los problemas clasificados como "Code Style" dentro del análisis de Codacy. |
| Interpretación       | Un mayor número de Code Smells indica una menor calidad del código en términos de legibilidad y mantenimiento. |
| Tipo escala          | Escala de razón (valor numérico). |
| Tipo medida          | Cuantitativa. |
| Fuente de medición   | Análisis de Codacy en la sección Issues → Code Style. |


| Nombre medida 8      | Cobertura de código       |
|----------------------|--------------------------|
| Propósito            | Evaluar el porcentaje de código fuente que está cubierto por pruebas unitarias para garantizar su correcto funcionamiento. |
| Método de aplicación | Se revisa la sección de Coverage en Codacy para obtener el porcentaje de cobertura de código. |
| Medición fórmula     | (Líneas de código ejecutadas por pruebas / Total de líneas de código) × 100. |
| Interpretación       | Un mayor porcentaje indica una mejor cobertura de pruebas, lo que reduce el riesgo de errores en producción. |
| Tipo escala          | Escala de razón (porcentaje %). |
| Tipo medida          | Cuantitativa. |
| Fuente de medición   | Sección de Coverage en Codacy o integración con herramientas de cobertura como Jest, JaCoCo, etc. |
