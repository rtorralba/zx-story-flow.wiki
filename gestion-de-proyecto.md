[[Home]]

# Gestión de proyecto

Como empezar un nuevo proyecto, gestionar su guardado y recuperación posterior y que opciones generales tenemos.

Lo primero que tenemos que tener en cuenta es que ZX STORY FLOW es una aplicación web, y recordará por donde ibas cuando vuelvas a entrar en la pagina (si no cambias de ordenador o navegador) y podrás continuar con lo que estabas haciendo, pero te recomendamos siempre guardar tu proyecto.

Si es la primera vez que entras en ZX STORY FLOW te encontraras con un proyecto en blanco llamado "Untitled", lo ideal es que empieces por cambiarle el nombre.

Ahora debemos definir que tipo de proyecto vamos a realizar, para ello vamos a `Proyecto`, `Config` y lo primero que tenemos que indicar es que `Tipo de proyecto` vamos a utilizar:

Si vamos a realizar una aventura en BASIC o la vamos a exportar a MuCho, seleccionaremos la opción `MuCho`, si vamos a realizar una aventura que exportaremos a `CYD` seleccionaremos esta opción.

En la `Interfaz de Edición` debemos decidir entre `Vista Sencilla` o `Vista Avanzada`; si nuestra aventura se va a realizar en BASIC la opción `Vista Sencilla` es la que debemos elegir, la vista avanzada no nos proporciona nada de utilidad para BASIC, si vamos a exportarla a MuCho o CYD es indispensable utilizar la opción `Vista Avanzada`.

Lo siguiente que debemos configurar es el color por defecto del Borde, Página, Separador y Opciones de nuestra aventura. Podemos seleccionar un INK y un PAPER (así como su BRIGHT y FLASH) para cada una de las opciones, teniendo en cuenta que salvo que mas adelante indiquemos lo contrario de forma especifica, estos serán los colores que utilizara nuestro proyecto en todas sus pantallas.

El BORDE y PAGINA todos sabemos lo que es, quizá el SEPARADOR y las OPCIONES, si no estamos habituados a las aventuras requiere una explicación:

El SEPARADOR es una "línea", "adorno" o "greca" que separa el texto de la historia de las opciones a elegir para continuar, en ZX STORY FLOW esta "línea" se puede hacer a nuestro gusto en este mismo apartado de configuración, en la sección `Gráficos` en la parte inferior, `Grafico Separador`. Aquí ponemos crear pixel a pixel con los colores de INK y PAPER seleccionados en `Separador` el grafico que queremos que aparezca entre el texto y las opciones, recordando siempre que este grafico se repetirá de izquierda a derecha de forma continua hasta completar la línea de separación.

Las OPCIONES son las líneas de texto que nos aparecerán en la parte baja de la pantalla para que decidamos que acción vamos a realizar en la aventura, estas opciones estarán precedidas de un "icono" que nos indicaran que dicha opción es la seleccionada, y aquí es donde entra en acción el editor de `Grafico Selector`, con el podremos dibujar que forma y colores, definidos en `Separador`, queremos que tenga el selector de opciones.

Y por ultimo tenemos la sección solo para `BASIC` donde podemos seleccionar la pantalla que se mostrara durante la carga del juego, que deberá ser en formato scr para ZX SPECTRUM. 

1. Nuevo proyecto
  - En la aplicación, selecciona `Nuevo proyecto` o `New`.
  - Asigna un nombre y, opcionalmente, una descripción.

2. Guardar y cargar
  - Usa `Guardar` para descargar el JSON del proyecto a tu equipo.
  - Usa `Cargar` para importar un proyecto existente (archivo `.json`).

3. Tipos de proyecto
  - Selecciona el formato objetivo: `MuCho`, `BASIC/TAP` o `CYD`. Esto ajusta las opciones de exportación y algunas reglas (longitud de línea, atributos de color, etc.).

4. Configuración general
  - Colores globales: define INK/PAPER/BRIGHT/FLASH por defecto.
  - Variables globales: valores reutilizables para condiciones y saltos.
  - Opciones de exportación: selecciona si deseas exportar como `.tap`, `.txt (MuCho)` o `.cyd`.

Consejo: guarda versiones frecuentes con nombres distintos (v1, v1.1) para evitar pérdida de trabajo.
