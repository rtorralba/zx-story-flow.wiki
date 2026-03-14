[[Home]]

# Gestión de proyecto

Como empezar un nuevo proyecto, gestionar su guardado y recuperación posterior y que opciones generales tenemos.

Lo primero que tenemos que tener en cuenta es que ZX STORY FLOW es una aplicación web, y recordará por donde ibas cuando vuelvas a entrar en la pagina (si no cambias de ordenador o navegador) y podrás continuar con lo que estabas haciendo, pero te recomendamos siempre guardar tu proyecto.

Si es la primera vez que entras en ZX STORY FLOW te encontraras con un proyecto en blanco llamado "Untitled", lo ideal es que empieces por cambiarle el nombre. Si teníamos algún proyecto en curso y queremos empezar uno nuevo pulsaremos en `Proyecto`--`Nuevo`.

Ahora debemos definir que tipo de proyecto vamos a realizar, para ello vamos a `Proyecto`, `Config` y lo primero que tenemos que indicar es que `Tipo de proyecto` vamos a utilizar:

Si vamos a realizar una aventura en BASIC o la vamos a exportar a MuCho, seleccionaremos la opción `MuCho`, si vamos a realizar una aventura que exportaremos a `CYD` seleccionaremos esta opción.

En la `Interfaz de Edición` debemos decidir entre `Vista Sencilla` o `Vista Avanzada`; si nuestra aventura se va a realizar en BASIC la opción `Vista Sencilla` es la que debemos elegir, la vista avanzada no nos proporciona nada de utilidad para BASIC, si vamos a exportarla a MuCho o CYD es indispensable utilizar la opción `Vista Avanzada`.

Lo siguiente que debemos configurar es el color por defecto del Borde, Página, Separador y Opciones de nuestra aventura. Podemos seleccionar un INK y un PAPER (así como su BRIGHT y FLASH) para cada una de las opciones, teniendo en cuenta que salvo que mas adelante indiquemos lo contrario de forma especifica, estos serán los colores que utilizara nuestro proyecto en todas sus pantallas.

El BORDE y PAGINA todos sabemos lo que es, quizá el SEPARADOR y las OPCIONES, si no estamos habituados a las aventuras requiere una explicación:

El SEPARADOR es una "línea", "adorno" o "greca" que separa el texto de la historia de las opciones a elegir para continuar, en ZX STORY FLOW esta "línea" se puede hacer a nuestro gusto en este mismo apartado de configuración, en la sección `Gráficos` en la parte inferior, `Grafico Separador`. Aquí ponemos crear pixel a pixel con los colores de INK y PAPER seleccionados en `Separador` el grafico que queremos que aparezca entre el texto y las opciones, recordando siempre que este grafico se repetirá de izquierda a derecha de forma continua hasta completar la línea de separación.

Las OPCIONES son las líneas de texto que nos aparecerán en la parte baja de la pantalla para que decidamos que acción vamos a realizar en la aventura, estas opciones estarán precedidas de un "icono" que nos indicaran que dicha opción es la seleccionada, y aquí es donde entra en acción el editor de `Grafico Selector`, con el podremos dibujar que forma y colores, definidos en `Separador`, queremos que tenga el selector de opciones.

Y por ultimo tenemos la sección solo para `BASIC` donde podemos seleccionar la pantalla que se mostrara durante la carga del juego, que deberá ser en formato scr para ZX SPECTRUM. 

Y ya hemos terminado en la sección `Config` de ZX STORY FLOW, podemos cerrar en X de arriba.

Podemos guardar el proyecto (cosa altamente recomendable) si vamos a `Proyecto`-`Guardar`, automáticamente el nombre del proyecto será el mismo que hayamos asignado al principio, pero podemos poner el que queramos, se guardará en formato .json.
Con la opción `Proyecto`-`Cargar` podemos recuperar un proyecto previamente guardado.

Por ultimo nos quedan las opciones `Importar` y `Exportar`.
Con `Importar` podemos cargar un proyecto en formato `.txt` o `.mucho` para editarlo con ZX STORY FLOW.
Con la opción `Exportar` podremos realizar varias opciones:
Exportar a `Imagen PNG`: Con esta opción podremos generar un archivo PNG con la imagen de todos los nodos y conexiones de nuestra aventura.
Exportar a `.Tap`: Crearemos un archivo .tap con nuestra aventura en formato BASIC que podremos cargar en cualquier emulador o maquina real.
Exportar a `MuCho`: Se creara un archivo que será reconocible por MuCho para continuar creando tu aventura con ese motor.
Exportar a `BASIC`: Nos creará un archivo con las instrucciones en BASIC de nuestra aventura, para que los mas "entendidos" puedan modificarla a su gusto.