# Conclusiones sobre rangos de medidas y detección de valores atípicos

## Conclusiones métricas de paquetes

Analizar los valores de las medidas (umbrales y anómalos) desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño, complejidad, herencia...)

## Conclusiones métricas de clases

Estas métricas describen las características generales de los paquetes.

- NA (Número de atributos): Valores altos en algunos casos pueden indicar presencia significativa de atributos a nivel de paquete, lo que podría considerarse una anomalía si se esperaba cero.
- NCL (Número de clases): Rangos bajos indican poca modularización en cuanto a número de clases dentro del paquete. Normalmente no se considera anómalo.
- NM (Número de métodos): Amplios rangos indican variabilidad en la complejidad funcional. No necesariamente anómalo, pero sí importante de analizar.
- TLLOC (Tamaño total del paquete): Tamaños modestos no muestran anomalías evidentes.

## Conclusiones métricas de clases

- WMC (Complejidad): Rangos muy altos pueden indicar clases con complejidad excesiva o muy densas, lo que puede ser una anomalía.
- RFC, CBO (Acoplamiento): Valores bajos reflejan bajo acoplamiento y menor complejidad en las interacciones; valores altos serían anómalos.
- LCOM5 (Falta de cohesión): Valores elevados sugieren problemas de cohesión interna, posible indicio de anomalías.
- DIT, NOC (Herencia): Rangos bajos indican jerarquías poco profundas, normalmente no anómalos.
- TLLOC (Tamaño de la clase): Clases significativamente grandes pueden representar valores atípicos.

## Conclusiones métricas de métodos

- McCC (Complejidad ciclomática): Valores muy bajos indican métodos simples; valores elevados podrían ser anomalías.
- TLLOC (Tamaño del método): Métodos muy extensos pueden asociarse a mayor complejidad y posiblemente a valores anómalos.

## Conclusión de general convergencia

---

# Analizar los datos en común

Ninguno de mis compañeros ha realizado la práctica, por lo tanto no puedo comparar ni encontrar convergencia entre los distintos valores.

### ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?

### ¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?

Sí, es posible evaluar automáticamente usando métricas estadísticas, especialmente si se definen límites o patrones de calidad. Herramientas de análisis estático pueden recolectar estas métricas y comparar con valores de referencia (percentiles) para detectar problemas (clases grandes, complejidad alta, acoplamientos excesivos).

No obstante, la interpretación automática debe complementarse con juicio humano, ya que métricas similares pueden tener significados diferentes según el contexto.

### ¿Los valores de las métricas pueden depender de los tipos de software?

Totalmente. El tipo de software (web, embebido, empresarial, móvil...) determina la arquitectura y, por tanto, las métricas:

- Software modular y extensible puede tener muchas clases con bajo acoplamiento.
- Programas embebidos pueden concentrar funcionalidad en pocas clases o métodos.
- Frameworks (Spring, Django) influyen con anotaciones y estructuras predefinidas.

Por ello, no es recomendable usar los mismos límites para todos los proyectos sin contextualización.

### ¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?

Sí, el proceso impacta directamente en la calidad. Métodos ágiles con revisiones frecuentes, integración continua y pruebas automáticas suelen generar software más robusto y mantenible.

Sería valioso incorporar métricas de proceso como:

- Número de commits por desarrollador
- Frecuencia de commits
- Número de issues abiertos y cerrados
- Cobertura de pruebas automatizadas
- Tiempo medio para resolver errores
- Historial de revisiones por archivo o clase
