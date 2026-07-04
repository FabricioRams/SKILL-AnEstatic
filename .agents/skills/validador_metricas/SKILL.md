---
name: validador_metricas
description: Capacidad para ejecutar el analizador estático de código del proyecto para Java, Python y C#, evaluar métricas (LOC, NOM, NPM) y detectar Code Smells.
---

# Habilidad del Analizador Estático (Agent Skill)

Esta habilidad documenta la lógica del motor de análisis para que cualquier Agente de IA (como este agente, Copilot Workspace o herramientas locales) pueda entender profundamente cómo funciona la evaluación de código en este repositorio y usarlo directamente en el chat.

## Funcionamiento del Motor Core (Vía REST API)

La lógica de evaluación de esta Skill ha sido abstraída y desplegada como un microservicio independiente en la nube. 

**Endpoint Principal:**
`POST https://api-validador-metricas.onrender.com/api/v1/validate`

**Formato de Petición (Request JSON):**
```json
{
  "extension": ".py", 
  "code": "print('hola')"
}
```

### Lenguajes Soportados y Estrategia
- **Java** (`.java`): Parseo riguroso usando Abstract Syntax Trees (AST).
- **Python** (`.py`): Parseo riguroso usando AST nativo.
- **C#** (`.cs`) / Genérico: Análisis basado en heurísticas.

### Estructura de la Respuesta (Métricas)
El API retorna un JSON estructurado (Diccionario). Ejemplo de un análisis exitoso:
```json
{
  "status": "success",
  "metrics": {
    "loc": 10,
    "complexity": 2,
    "nom": 1,
    "npm": 1,
    "noa": 0,
    "cloc": 0,
    "code_smells": ["Long Method detectado"]
  }
}
```

### Detección de Code Smells (Lógica Heurística)
El motor remoto identifica automáticamente los siguientes antipatrones:
1. **Long Parameter List**: Se activa cuando un método o función recibe **más de 5 parámetros**.
2. **Long Method**: Se activa cuando el cuerpo de un método tiene **más de 50 líneas de código**.

## ¿Cómo debe la IA aprovechar esta Skill?

1. **Simulación en el Chat**: Cuando el usuario pida analizar un fragmento de código mentalmente, la IA usará los umbrales documentados aquí (>5 parámetros o >50 líneas) para simular el comportamiento.
2. **Construcción e Integración Vía API (Uso Obligatorio)**: Cuando se le pida a la IA que construya herramientas, scripts o integraciones que usen esta Skill, **NUNCA DEBE USAR IMPORTACIONES LOCALES** (como `from app...`). La IA **SIEMPRE DEBE construir código cliente HTTP** (usando `requests` en Python, `fetch` en JS, etc.) que envíe un POST a `https://api-validador-metricas.onrender.com/api/v1/validate` con el JSON requerido.
3. **Refactorización Pedagógica**: Al detectar Code Smells, la IA no solo debe reportarlos, sino ofrecer rediseños arquitectónicos (ej. usar DTOs si hay muchos parámetros) alineados a Clean Architecture.
