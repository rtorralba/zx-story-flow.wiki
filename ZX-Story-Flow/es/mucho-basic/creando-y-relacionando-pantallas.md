[[Home]] > [[ZX-Story-Flow/es/README|Español]]

# Creando y relacionando pantallas (MuCho / BASIC)

Pasos para crear pantallas (nodos) y enlazarlas entre sí.

1. Crear una pantalla
  - Haz clic en `Añadir pantalla` o el botón `+` del editor.
  - Escribe el texto principal de la pantalla en el campo de contenido.

2. Añadir opciones
  - En la sección de opciones/outputs, añade cada respuesta que quieras mostrar.
  - Cada opción puede tener texto corto y una etiqueta interna.

3. Conectar pantallas
  - Arrastra desde el punto de salida (output) de una pantalla hasta la pantalla de destino.
  - Comprueba que la conexión aparece en el diagrama y en la lista de conexiones del proyecto.

4. Condiciones y variables
  - Si una transición depende de una variable, añade la condición en la conexión.
  - Utiliza variables globales para rutas complejas.

5. Probar el flujo
  - Exporta el TAP BASIC y pruébalo en un emulador o el MuCho, lo compilas con dicha herramientas y pruebas con el emulador.

Consejo: nombra pantallas clave (inicio, final, cofres) para encontrarlas rápidamente.
