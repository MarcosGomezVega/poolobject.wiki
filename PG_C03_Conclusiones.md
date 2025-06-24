# Conclusiones sobre rangos de medidas y detección de valores atípicos

## Conclusiones métricas de paquetes

Se analizan los valores de las medidas (umbrales y posibles anomalías) desglosando por autor, tipo de entidad y características del código (tamaño, complejidad, herencia...).

- NA (Número de atributos): En algunos casos, se observan rangos amplios que exceden valores típicos cercanos a cero, lo que podría indicar presencia anómala de atributos a nivel de paquete.
- NCL (Número de clases): Los rangos observados son bajos o moderados, sugiriendo poca modularización en algunos paquetes. No se detectan anomalías claras en esta métrica.
- NM (Número de métodos): Se aprecian rangos amplios en algunos casos, indicando variabilidad significativa en la complejidad funcional de los paquetes. No es necesariamente anómalo, pero merece atención.
- TLLOC (Tamaño total del paquete): Los valores varían desde rangos bajos hasta valores modestos, sin indicios evidentes de anomalías en los tamaños analizados.

## Conclusiones métricas de clases

Estas métricas describen el diseño y características internas de las clases.

- WMC (Complejidad): Se detectan rangos que en ciertos casos son muy amplios, lo que puede reflejar clases con complejidad significativamente variable; valores muy altos podrían ser indicadores de código difícil de mantener.
- RFC, CBO (Acoplamiento): Generalmente bajos, aunque se recomienda vigilar valores fuera de los percentiles típicos que podrían indicar acoplamiento excesivo.
- LCOM5 (Falta de cohesión): Valores bajos en la mayoría de los casos, lo que sugiere buena cohesión, aunque rangos amplios podrían señalar clases menos cohesionadas.
- DIT, NOC (Herencia): Los valores máximos suelen ser bajos, indicando jerarquías poco profundas; valores fuera de este rango podrían ser atípicos.
- TLLOC (Tamaño de clase): Se observan clases con tamaños muy variables; tamaños elevados pueden ser señal de clases sobrecargadas.

## Conclusiones tamaño por clases (Lorenz y Kidd)

- NA (Número de atributos): Normalmente cercano a cero; valores elevados podrían indicar clases con demasiados atributos.
- NM (Número de métodos): Intervalos amplios en algunos casos, indicando que ciertas clases pueden tener mayor funcionalidad.
- NOS (Número de sentencias): Variabilidad moderada, con rangos que en ciertos casos son altos, lo que podría indicar lógica compleja dentro de clases específicas.
- TLLOC (Tamaño): Algunas clases presentan tamaños superiores a la mediana, lo cual puede considerarse un indicador de posible complejidad o falta de modularización.

## Conclusiones métricas de métodos

- McCC (Complejidad ciclomática): En general, valores bajos o constantes, aunque se debe verificar si esto corresponde a una simplificación real o a dificultades en la medición.
- TLLOC (Tamaño del método): Hay métodos con tamaños superiores a la media, lo que podría relacionarse con mayor complejidad o funcionalidades más extensas.

## Conclusión general de convergencia

---

# Análisis de datos en común

Dado que no se cuenta con datos suficientes de otros compañeros, no es posible realizar comparaciones o análisis de convergencia entre proyectos.

### ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?

No siempre. En varias métricas los rangos entre Q1 y Q3 son estrechos, lo que sugiere convergencia, pero en otras (como número de métodos o tamaño de código) la dispersión es alta, indicando diferencias significativas.

La media puede estar sesgada por valores atípicos, mientras que la mediana suele ser más robusta ante estas variaciones.

### ¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?

Sí, la evaluación automatizada es factible utilizando métricas estadísticas con límites definidos o patrones de calidad. Herramientas de análisis estático pueden recolectar métricas y compararlas con percentiles para detectar posibles problemas.

Sin embargo, la interpretación debe ser complementada con análisis humano para contextualizar resultados.

### ¿Los valores de las métricas pueden depender de los tipos de software?

Sí, el tipo de software (web, embebido, empresarial, móvil, etc.) afecta su arquitectura y, por ende, sus métricas.

- Software modular y extensible suele tener muchas clases con bajo acoplamiento.
- Software embebido puede concentrar mucha funcionalidad en pocas clases o métodos.
- Frameworks y plataformas pueden influir con estructuras predefinidas y anotaciones.

Por tanto, no es recomendable aplicar los mismos umbrales sin considerar el contexto del proyecto.

### ¿El proceso puede influir en la calidad del producto? ¿Sería útil añadir métricas de proceso? ¿Cuáles?

El proceso de desarrollo impacta directamente en la calidad. Prácticas ágiles, integración continua y pruebas automáticas suelen mejorar la calidad y mantenibilidad.

Sería valioso incluir métricas de proceso como:

- Número y frecuencia de commits por desarrollador
- Gestión de issues abiertos y cerrados
- Cobertura y calidad de pruebas automatizadas
- Tiempo promedio para resolver errores
- Historial de revisiones por archivo o clase

Estas métricas ayudarían a correlacionar calidad de producto con comportamiento del equipo de desarrollo.