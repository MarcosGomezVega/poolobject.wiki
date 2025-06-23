# Análisis de Herramientas de Detección de Defectos

## Pregunta 1: Objetividad en la Detección de Defectos

### ¿Pueden las reglas de detección garantizar objetividad absoluta? ¿Existe riesgo de falsos positivos?

La detección mediante reglas constituye una herramienta valiosa en el desarrollo de software, aunque carece de objetividad completa. Si bien las reglas fundamentadas en prácticas establecidas de programación nos aproximan a evaluaciones más objetivas, persiste la probabilidad de detectar falsos positivos.

Un caso ilustrativo sería cuando una clase diverge de un patrón de diseño específico, pero dicha divergencia resulta esencial para el funcionamiento adecuado del sistema. En consecuencia, las reglas de detección presentan limitaciones en su objetividad y efectivamente pueden generar identificaciones erróneas.

## Pregunta 2: Utilidad de las Métricas

### ¿Contribuyen las métricas a identificar problemas en el código?

Efectivamente, las métricas constituyen herramientas fundamentales para detectar deficiencias en el código. Estas permiten evaluar tanto la eficacia como el desempeño del software, garantizando el cumplimiento de estándares mínimos de calidad.

Las métricas facilitan:
- Detección de problemas arquitectónicos
- Identificación de complejidad excesiva
- Localización de código redundante
- Evaluación del acoplamiento y cohesión
- Base para auditorías de calidad futuras

## Pregunta 3: Limitaciones de las Métricas

### ¿Es posible detectar cualquier defecto mediante métricas? Proporcione un caso práctico

Las métricas no abarcan la totalidad de defectos posibles. En nuestra experiencia práctica, identificamos deficiencias relacionadas con comentarios (categoría: intra-clase, cuantificable) a través de un proceso indirecto.

PMD reportó numerosos errores de complejidad, lo cual motivó una revisión manual del código. Durante esta inspección, descubrimos que el método problemático podía refactorizarse en múltiples métodos más pequeños, reduciendo significativamente su complejidad.

## Pregunta 4: Evaluación de InCode

### ¿Cuáles son las capacidades y limitaciones de InCode para detectar defectos?

**Capacidades destacadas:**
- Emplea métricas orientadas a objetos para identificar problemas arquitectónicos, resultando eficaz en la detección de código redundante, violaciones de encapsulación y métodos mal ubicados
- Facilita la comprensión y evaluación de la calidad arquitectónica del proyecto, potenciando la eficiencia y fiabilidad del software

**Limitaciones identificadas:**
- Presenta dificultades para detectar patrones como "Shotgun Surgery" y "Divergent Change", que requieren análisis de propagación de cambios en la arquitectura
- No incorpora información de estereotipos UML, lo cual podría enriquecer el proceso de detección
- Demanda capacitación específica para su uso efectivo, potencialmente obstaculizando su implementación en ciertos contextos

## Pregunta 5: Evaluación de PMD

### ¿Qué ventajas y desventajas presenta PMD en la detección de defectos?

**Ventajas principales:**

- **Compatibilidad con IDEs**: La integración con Eclipse permitió realizar análisis directamente en el entorno de desarrollo, simplificando la localización de defectos en el código fuente

- **Catálogo extenso de reglas**: PMD incluye un conjunto comprehensivo de reglas preconfiguradas, eliminando la necesidad de definiciones manuales

- **Flexibilidad de configuración**: Permite personalización completa de reglas y creación de nuevas, aunque en nuestro caso no fue requerido

- **Usabilidad**: Presenta una interfaz intuitiva y accesible

**Desventajas observadas:**

- **Alcance limitado**: Si bien PMD detecta eficientemente defectos convencionales basados en reglas, los problemas que escapan a estos patrones permanecen indetectables

- **Falsos positivos**: Como analizador estático, genera alertas que pueden no representar problemas reales, requiriendo verificación manual para confirmar la validez de cada hallazgo