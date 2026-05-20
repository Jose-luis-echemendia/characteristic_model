# Apoyo visual para explicar las respuestas del FM

Este documento resume, en forma visual, las ideas principales detrás de las tres respuestas:

- preservación semántica del modelo curricular,
- evolución con trazabilidad e inmutabilidad,
- validación y generación escalable de configuraciones.

## 1) De estructura curricular a modelo formal

```mermaid
flowchart LR
    A[Estructura curricular original] --> B[Feature model formal]
    B --> C[Features con significado semántico]
    C --> D[Materiales didácticos
conferencia, práctica, PDF, evaluación]
    C --> E[Atributos académicos
créditos, semestre, horas, temas, prerrequisitos]
    B --> F[Jerarquía curricular
módulos, submódulos, obligatorias, optativas]
    B --> G[Restricciones formales
prerrequisitos, exclusiones, cardinalidades]
    G --> H[Validador lógico
SAT/SMT, satisfacibilidad]
    F --> I[Analizador estructural
ciclos, redundancias, accesibilidad]
    H --> J[Configuración válida]
    I --> J
```

### Idea para explicarlo

La traducción no convierte la asignatura en una etiqueta vacía: la transforma en una feature con significado, relaciones y reglas que permiten validar si la configuración sigue representando bien el dominio.

## 2) Evolución del modelo sin romper versiones previas

```mermaid
flowchart TD
    A[DRAFT: edición del modelo] --> B[Snapshot inmutable]
    B --> C[Versión publicada]
    C --> D[Configuraciones ya aceptadas]
    C --> E[Nueva versión copiada
copy-on-write]
    E --> F[Validación de consistencia]
    F --> G[Publicación de la nueva versión]
    G --> H[Trazabilidad completa
versión, fecha, autor, snapshot]
    H --> C
```

### Idea para explicarlo

Cada cambio vive en una nueva versión; la publicada no se altera. Eso conserva el historial y evita que una versión nueva invalide configuraciones que antes ya eran válidas.

## 3) Validación y generación escalable

```mermaid
flowchart LR
    A[Selección parcial o completa] --> B[Validación incremental]
    B --> C{¿Es satisfacible?}
    C -->|Sí| D[Opciones válidas / completar configuración]
    C -->|No| E[Detectar conflicto o restricción incompatible]
    D --> F[Estrategias de generación]
    F --> F1[GREEDY]
    F --> F2[RANDOM]
    F --> F3[BEAM_SEARCH]
    F --> F4[GENETIC]
    F --> F5[CP-SAT]
    F --> F6[SAT_ENUM]
    F --> F7[BDD]
    F --> G[Procesamiento asíncrono
Celery + lotes + caché]
    G --> H[Escalabilidad con control de costo]
```

### Idea para explicarlo

El sistema usa validación exacta cuando hace falta, pero para crecer sin colapsar combina poda, heurísticas, caché, ejecución asíncrona y estrategias distintas según el tamaño del problema.

## Resumen en una frase

**Semántica + inmutabilidad + validación incremental + heurísticas** = un modelo que conserva el significado del dominio, evoluciona con trazabilidad y sigue siendo escalable.

## Cómo usar este apoyo en tu explicación

1. Empieza por el bloque 1 para decir que el FM conserva el significado curricular.
2. Sigue con el bloque 2 para mostrar que las versiones no se pisan entre sí.
3. Cierra con el bloque 3 para justificar por qué la solución sigue siendo viable en escenarios grandes.

Si quieres, puedo convertir esto en una versión más “de presentación” con menos texto y un diagrama más limpio para diapositivas.
