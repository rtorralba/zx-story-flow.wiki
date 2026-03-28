[[Home]]

# Cómo modificar el contenido y las propiedades de una pantalla.

### Seleccionar pantalla
- Hacer doble clic sobre el nodo a editar o pulsar sobre su rueda dentada.

### Renombrar la pantalla
- Hacer clic en el nombre de la pantalla o en `lápiz` y podrás ponerle un nombre, este nombre `no aparecerá en tu aventura`, solo es descriptivo para el proyecto.

### Vista sencilla/avanzada
- Con este botón podemos intercambiar entre `vista sencilla` para proyectos BASIC o una `vista avanzada` para los proyectos MuCho o CYD.
- En la `vista avanzada` tendremos acceso a la `AYUDA SINTAXIS MUCHO` desde donde podremos seleccionar el código a insertar en el proyecto.

### Insertar Imagen
- Pulsando en este botón podemos seleccionar un imagen en formato .SCR que se mostrará en el primer tercio de la pantalla de juego.
- Debe estar situada al principio de la caja de texto, ya que cualquier cosa que este en las primeras 8 líneas de la caja de texto por encima de la imagen no se mostrara en el juego.
- Los `nombres de archivo` de las imágenes son `caseninsensitive`, solo pueden ser letras y números sin espacios y no mas de 10 caracteres.

### Regla de guía
- Línea discontinua vertical en la caja de texto, nos indica el limite de caracteres en horizontal definidos en el cajetín, `32` por defecto.
- Haciendo clic en el y borrando el contenido tendremos acceso a las diferentes opciones para configurar las columnas de pantalla.
- Hay que tener en cuenta que es una mera `guía visual` y no tiene efecto en el juego.

### Pantalla completa
- El icono rectangular junto al cajetín de regla de guía nos permite poner la ventana en pantalla completa, para restaurar a vista normal usamos la `X`.

### Caja de texto
- Aquí es donde contamos la aventura, insertamos imágenes y código.
- Hay que tener en cuenta siempre las limitaciones de filas y columnas:
	- Las `imágenes` ocupan 8 líneas.
	- Cada `Opción` que tenga el `nodo` ocupa 1 línea y el `separador` ocupa 1 mas.
	- El código y comentarios de Mucho no nos restan líneas.

### Opciones
- Aquí definimos cuantas opciones tendremos para elegir.
- Añadimos mas opciones haciendo clic en `+ Añadir opción` y las eliminamos con el botón `X`.
- Pulsando en el texto podemos escribir lo que se mostrará en el juego.
- Solo es posible una línea de texto por opción.

### Configuración de Colores
- Si marcamos la casilla `Configuración de Colores` podemos elegir los colores del borde, página, separador y opciones para esta pantalla, que serán heredados por las sucesivas pantallas a menos que se indique una nueva `Configuración de Colores` en otra pantalla.
- Con la opción `Limpiado` realizaremos un borrado de atributos de `Todo`, solo de la `Pagina` o únicamente de la `Interfaz`.

Con la `X` de la esquina superior cerramos y guardamos los cambios.