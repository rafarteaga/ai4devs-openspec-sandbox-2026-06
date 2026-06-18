## Aplicación deliberada de los 3 Pilares en una micro-tarea
Validador de email

### Pilar 1 — Herramienta:

La Herramienta seleccionada es *Claude Code*, ya que es la que considero es lo mejor hoy por hoy, y es la que tengo contratada la licencia de uso pagada.

### Pilar 2 — Contexto:

Información que se está aportando:

- Objetivo y Alcance
- Lenguaje y plataforma
- Estándares de desarrollo
- Validación
- Manejo de errores
- Pruebas
- Estructura esperada
- Rendimiento y Seguridad

En principio está claramente especificado todo lo que de forma general debe cumplir la aplicación.

### Pilar 3 — Prompt:

El Prompt tiene una estructura clara y precisa de lo que se espera de la aplicación. Se advierte al agente que debe tomar en cuenta el contexto de AGENTS.md, el Prompt contiene:

- Objetivo
- Requerimientos funcionales
- Reglas de Validación
- Entregables
- Pruebas
- Generar README de la solución
- Restricciones
- Criterio de finalización

### Detalle del Prompt

Tarea: Implementar Validador de Email

Lee y sigue estrictamente las instrucciones definidas en el archivo AGENTS.md ubicado en la raíz del proyecto.

Objetivo

Desarrollar una librería denominada email_validator que permita validar direcciones de correo electrónico mediante validación sintáctica local.

La solución debe ser robusta, mantenible, testeable y cumplir los estándares definidos en AGENTS.md.

Requerimientos Funcionales

Implementar una función pública:

validate_email(email: str) -> dict

La función debe retornar:

{ "valid": True, "reason": None }

o

{ "valid": False, "reason": "Descripción del error" } Reglas de Validación

Validar como mínimo:

Presencia de una única arroba (@). Parte local no vacía. Dominio no vacío. Dominio con extensión válida. Ausencia de espacios internos. Ausencia de puntos consecutivos. Longitud razonable según estándares comunes. Caracteres permitidos en parte local y dominio.

No realizar:

Consultas DNS. Consultas MX. Verificación SMTP. Consumo de APIs externas. Validación de existencia real de la cuenta. Validación de disponibilidad del dominio. Entregables

Generar:

email_validator/ ├── validator.py ├── tests/ │ └── test_validator.py └── README.md Testing

Crear pruebas unitarias para:

Correos válidos. Correos inválidos. Valores nulos. Cadena vacía. Espacios en blanco. Casos límite.

La cobertura debe ser suficiente para validar todas las reglas implementadas.

README

Incluir:

Descripción del proyecto. Requisitos. Instalación. Ejemplos de uso. Ejecución de pruebas. Restricciones Utilizar únicamente Python estándar. No instalar dependencias externas. No agregar funcionalidades fuera del alcance definido. Mantener una arquitectura simple. Aplicar principios Clean Code. Criterio de Finalización

Antes de marcar la tarea como completada:

Ejecutar todas las pruebas. Confirmar que todas las pruebas pasan. Revisar que no existan dependencias externas. Revisar que no existan llamadas de red. Verificar cumplimiento de AGENTS.md.

Al finalizar, entregar un resumen indicando:

Archivos creados. Reglas implementadas. Casos de prueba ejecutados. Resultado de los tests. Posibles mejoras futuras fuera del alcance actual.

### Resultado

En la primera iteración el agente generó una librería para ser usada en otro programa como un addon. Realicé una segunda iteración para que me ayude a construir un formulario que use la librería en donde se puedan digitar correos y comprobar si es válido.

## OpenSpec

### Verificación de versión

openspec --version
1.4.1

### Estructura de carpetas

ls -la
total 16
drwxr-xr-x  6 rafael  staff   192 Jun 17 18:27 .
drwxr-xr-x  6 rafael  staff   192 Jun 17 18:43 ..
-rw-r--r--@ 1 rafael  staff  6148 Jun 17 18:27 .DS_Store
drwxr-xr-x  4 rafael  staff   128 Jun 17 18:24 .amazonq
drwxr-xr-x  4 rafael  staff   128 Jun 17 18:25 .claude
drwxr-xr-x  6 rafael  staff   192 Jun 17 18:27 openspec

ls -R openspec/
changes		config.yaml	specs

openspec//changes:
archive

openspec//changes/archive:

openspec//specs:

### Observaciones

- Nunca encontré el archivo "openspec/project.md", no se si las nuevas versiones no lo crean de una vez.
- Veo algunos SKILLs que se crear por defecto, que entiendo serán fuente de contexto.
- Necesitaría entender mejor la metodología de SDD, y contrastarlo con la herramienta (OpenSpec)
