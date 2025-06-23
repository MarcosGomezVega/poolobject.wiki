# Registro de Anomalías de Código - Proyecto Ajedrez

## Descripción General

Este documento presenta las entidades de código que contienen defectos detectados mediante diversas técnicas. El análisis se realizó empleando herramientas automatizadas (InCode, PMD), sistemas de medición con umbrales definidos (SourceMeter, RefactorIT) y revisiones manuales del código fuente.

### Formato de Documentación

Cada defecto registrado incluye los siguientes campos:

| Campo | Descripción |
|-------|-------------|
| **C1** | Identificación del defecto |
| **C2** | Categoría de entidad: subsistema, clase o método |
| **C3** | Ruta completa de la entidad afectada (pueden existir múltiples entradas para un mismo defecto) |
| **C4** | Ubicación en el código (líneas) y referencia al repositorio |
| **C5** | Métricas y umbrales aplicados en la detección |
| **C6** | Herramienta o método de detección utilizado |

## 1. Anomalías a Nivel de Paquete

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Alta complejidad | Subsistema | com.chess.engine.bitboards | 1–250 | Más de 250 violaciones | SourceMeter |
| Estructura repetitiva | Subsistema | com.chess.engine.classic.pieces | 1–300 (múltiples archivos) | Duplicación detectada | Revisión manual |

## 2. Anomalías en Clases

### 2.1 Problemas Cuantificables

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Large Class | Clase | com.chess.engine.bitboards.BitBoard | 1–250 | NOA > 12, NLOC > 200, LCOM elevado | SourceMeter |
| Data Class | Clase | com.chess.engine.bitboards.BitBoardV2 | 1–80 | NOA alto, LCOM reducido | InCode |
| God Class | Clase | com.chess.engine.classic.board.BoardUtils | 1–150 | NLOC > 150, VG elevado | SourceMeter |

### 2.2 Complejidad No Justificada

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Feature Envy | Clase | com.chess.engine.bitboards.BitBoard | 50–200 | CBO, LCOM | InCode |
| Middle Man | Clase | com.chess.engine.classic.board.MoveTransition | 1–40 | N/A | PMD |

### 2.3 Código Duplicado

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Duplicated Code | Clase | com.chess.engine.classic.pieces.Rook | 25–80 | N/A | PMD |
| Duplicated Code | Clase | com.chess.engine.classic.pieces.Queen | 25–80 | N/A | PMD |

### 2.4 Complejidad Condicional

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Long Method | Método | Queen.calculateLegalMoves() | 20–60 | VG > 15, NLOC > 40 | PMD |

## 3. Problemas Inter-Clases

### 3.1 Gestión de Datos

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Data Class | Clase | com.chess.engine.bitboards.BitBoardV2 | 1–80 | LCOM reducido | InCode |
| Data Class | Clase | com.chess.engine.bitboards.Move | 1–40 | N/A | InCode |

### 3.2 Jerarquía de Herencia

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Refused Bequest | Clase | com.chess.engine.classic.pieces.Piece | 1–100 | DIT elevado, LCOM elevado | InCode |

### 3.3 Distribución de Responsabilidades

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Divergent Change | Clase | com.chess.engine.classic.board.Board | 1–200 | NLOC elevado | InCode |

### 3.4 Adaptabilidad a Cambios

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Shotgun Surgery | Clase | com.chess.engine.classic.board.Board | 1–200 | N/A | Revisión manual |

### 3.5 Diseño de Bibliotecas

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Speculative Generality | Clase | com.chess.engine.classic.board.Move | 1–50 | N/A | PMD |

## 4. Defectos en Métodos

| Defecto (C1) | Entidad (C2) | Localización (C3) | Líneas (C4) | Métricas (C5) | Herramienta (C6) |
|--------------|--------------|-------------------|-------------|---------------|------------------|
| Long Method | Método | Queen.calculateLegalMoves() | 20–60 | NLOC > 40, VG > 15 | PMD |