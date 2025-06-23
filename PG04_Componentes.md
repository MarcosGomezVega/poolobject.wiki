# Informe de Análisis de Defectos - Sistema de Ajedrez

## Paquete `com.chess.engine.bitboards` - Alta Complejidad Detectada

La arquitectura de este módulo presenta problemas significativos de diseño, con una concentración excesiva de responsabilidades en las clases principales (`BitBoard` y `BitBoardV2`). La presencia de numerosos atributos estáticos y funciones específicas para cada pieza evidencia un diseño monolítico con alto acoplamiento.

### Clase `BitBoard`

#### Problemas Identificados:

• **Clase de Gran Tamaño**: Excesiva cantidad de atributos estáticos (uno para cada combinación pieza-color), incrementando su tamaño y diluyendo sus responsabilidades.

• **Envidia de Características**: Dependencia inapropiada de implementaciones internas de `ChessBitSet`, evidenciando acoplamiento problemático.

• **Agrupaciones de Datos**: Patrones repetitivos (`whiteKnights`, `whiteBishops`, etc.) que deberían consolidarse en estructuras más organizadas.

#### Métricas Relevantes:
- Líneas de código (NLOC): Superior a 200
- Cohesión baja (LCOM alto): Los métodos operan sobre grupos diferentes de atributos
- Cantidad de atributos (NOA): Más de 12, aumentando la complejidad general

### Clase `BitBoardV2`

#### Problemas Identificados:

• **Clase de Datos**: Funciona principalmente como contenedor pasivo con campos privados y escaso comportamiento asociado.

• **Jerarquías Paralelas Emergentes**: La duplicidad entre `BitBoard` y `BitBoardV2` sugiere redundancia o solapamiento de funcionalidades.

### Clase `ChessBitSet`

#### Problemas Identificados:

• **Obsesión por Primitivos**: Dependencia excesiva de `BitSet` para modelar estados del juego, requiriendo manipulación manual que complica el testing y la reutilización.

• **Métodos Extensos** *(posible)*: Operaciones como `shiftLeft` y `shiftRight` trabajan directamente con arrays de longs, elevando la complejidad ciclomática.

### Clase `Move`

#### Problemas Identificados:

• **Clase de Datos**: Funciona principalmente como objeto de transferencia (DTO) con escasa lógica propia.

• **Generalidad Especulativa**: Diseño aparentemente sobredimensionado para requisitos no evidentes en el contexto actual.

## Paquete `com.chess.engine.classic.board` - Complejidad Estructural Moderada

Las clases fundamentales de este módulo (`Board`, `Move`, `BoardUtils`, `MoveTransition`) muestran un diseño más modular comparado con el paquete anterior, aunque persisten defectos importantes.

### Clase `Board`

#### Problemas Identificados:

• **Clase de Gran Tamaño**: Al ser el núcleo del modelo, concentra demasiados aspectos del estado del juego.

• **Cambio Divergente**: Indicios de responsabilidades múltiples - modificaciones en reglas o representación afectan diversos métodos simultáneamente.

• **Cirugía de Escopeta** *(posible)*: Su naturaleza central implica que cambios en el modelo requieran modificaciones en múltiples ubicaciones.

### Clase `BoardUtils`

#### Problemas Identificados:

• **Clase Dios** *(emergente)*: Concentra utilidades diversas (validaciones, operaciones sobre casillas) que deberían distribuirse en componentes especializados.

• **Métodos Extensos**: Las funciones estáticas probablemente incluyen estructuras condicionales complejas (if-else, switch) que dificultan la comprensión.

### Clase `Move`

#### Problemas Identificados:

• **Intermediario**: Actúa potencialmente como proxy entre `Piece` y `Board` sin agregar valor significativo.

• **Generalidad Especulativa**: Abstracción excesiva para funcionalidades incompletas (promociones, enroques).

### Clase `MoveTransition`

#### Problemas Identificados:

• **Clase de Datos**: Estructura de datos sin comportamiento significativo.

• **Envidia de Características**: Dependencia excesiva de `Move` o `Board` para información que debería gestionar autónomamente.

## Paquete `com.chess.engine.classic.pieces` - Problemas de Herencia y Duplicación

El diseño de piezas mediante herencia (subclases de `Piece`) presenta problemas sistemáticos de código duplicado y jerarquía cuestionable.

### Clase Abstracta `Piece`

#### Problemas Identificados:

• **Herencia Rechazada**: Las subclases no aprovechan completamente la funcionalidad heredada, sugiriendo una jerarquía inadecuada.

• **Generalidad Especulativa**: Métodos y propiedades diseñados para casos generales que solo aplican a piezas específicas.

• **Obsesión por Primitivos**: Representación de posiciones mediante primitivos (`int`) en lugar de abstracciones significativas.

### Implementaciones: `King`, `Queen`, `Rook`, `Knight`, `Bishop`, `Pawn`

#### Problemas Identificados:

• **Código Duplicado**: Repetición significativa en implementaciones de `calculateLegalMoves()` y validaciones similares.

• **Sentencias Switch**: Uso de estructuras condicionales para gestionar comportamientos específicos en lugar de aprovechar el polimorfismo.

• **Métodos Extensos**: Las funciones de cálculo de movimientos tienden a crecer excesivamente, complicando el mantenimiento.