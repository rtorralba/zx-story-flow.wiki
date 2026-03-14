[[Home]] > [[ZX-Story-Flow/es/README|Español]]

# Opciones generales (MuCho / BASIC)

Explicación de las opciones que afectan a proyectos orientados a MuCho y al export a BASIC/TAP.

- Formato objetivo: elige entre `MuCho` o `BASIC/TAP` para adaptar reglas de exportación.
- Longitud de línea: mantener en 32 columnas para compatibilidad con Spectrum.
- Transliteración: convertir caracteres acentuados y `ñ` para evitar problemas en BASIC.
- Atributos de color:
  - `Page` (INK/PAPER/BRIGHT/FLASH)
  - `Separator` (atributo para la línea separadora)
  - `Interface` (atributo para opciones y menús)
- Variables globales y condiciones: define variables que permitan rutas condicionales entre pantallas.
- Guardado automático (si disponible en la versión web): activa para evitar pérdidas.

Recomendación: si exportas a `.tap`, prueba la exportación con un emulador antes de distribuirla.
