[Índice de contenidos](https://github.com/olive-editor/olive/wiki/es)

## Menús

![Menús Olive Vídeo Editor](https://olivevideoeditor639es.files.wordpress.com/2019/07/olive_menus_01.png)
* [Archivo](https://github.com/olive-editor/olive/wiki/es-menus#archivo)
* [Editar](https://github.com/olive-editor/olive/wiki/es-menus#editar)
* [Ver](https://github.com/olive-editor/olive/wiki/es-menus#ver)
* [Reproducción](https://github.com/olive-editor/olive/wiki/es-menus#reproducción)
* [Ventana](https://github.com/olive-editor/olive/wiki/es-menus#ventana)
* [Herramientas](https://github.com/olive-editor/olive/wiki/es-menus#herramientas)
* [Ayuda](https://github.com/olive-editor/olive/wiki/es-menus#ayuda)

_Entre paréntesis indico las combinaciones rápidas de teclado por defecto._

* ### **Archivo:**

    * **Nuevo:** Podemos crear 3 tipos de archivos nuevos. Un nuevo proyecto **`(Ctrl+N)`**, una nueva secuencia **`(Ctrl+Máy+N)`** o una nueva carpeta.

    * **Abrir Proyecto:** **`(Ctrl+O)`** Hace lo que indica, abrir un proyecto de Olive existente.

    * **Abrir Recientes:** Despliega un menú con vínculos a los archivos abiertos recientemente.

    * **Guardar Proyecto:** **`(Ctrl+S)`** Guarda el proyecto en el que estamos trabajando.

    * **Guardar Proyecto Como:** **`(Ctrl+Máy+S)`** Abre el asistente para dar un nuevo nombre al proyecto en el que estamos trabajando.

    * **Importar:** **`(Ctrl+I)`** Opción para importar archivos para cargar en nuestro proyecto. Estos se importan a la carpeta de proyecto.

    * **Exportar:** **`(Ctrl+M)`** Exporta nuestro proyecto con los parámetros que indiquemos en el asistente de exportación.

    * **Cerrar la aplicación:** Cierra el editor Olive.

***

* ### **Editar:**

    * **Deshacer Cambios:** **`(Ctrl+Z)`** Deshace los últimos cambios realizados en el proyecto.

    * **Rehacer Cambios:** **`(Ctrl+Máy+Z)`** Rehace los cambios que hemos deshecho anteriormente.

    * **Cortar:** **`(Ctrl+X)`** Corta lo seleccionado quedando este material en el portapapeles. Cuando cortamos en mitad de clips existentes estos no se mueven quedando el hueco de lo cortado.

    * **Copiar** **`(Ctrl+C)`** Copia lo seleccionado quedando este material en el portapapeles.

    * **Pegar:** **`(Ctrl+V)`** Pega lo que tengamos en el portapapeles desde la posición del cursor de reproducción. Si donde pegamos hay clips o la longitud de lo pegado alcanza a clips existentes éstos serán sustituidos por el material pegado. Por lo que este modo de pegar sustituye el material existente si se pega sobre éste. El material se pega en la misma pista o pistas desde donde se copió. _Si deseamos que este material esté en otra pista lo recomendable es pegarlo al final de los clips, o clip, situando el cursor tras los existentes y posteriormente mover éstos con la **"Herramienta de Puntero"**_ **`(V)`** _a la ubicación deseada._

    * **Insertar (Pegar):** **`(Ctrl+Máy+V)`** Funciona exactamente igual que la herramienta de pegar, pegando desde la posición del cursor de reproducción, con la diferencia que pegando (insertando) de este modo todo el material que esté a la derecha del cursor de reproducción se desplazará la longitud que abarque lo pegado. Si pegamos sobre un clip éste se cortará en la posición del cursor de reproducción y se desplazara hacia la derecha sin sobrescribirse. Por lo que este modo de insertar no sustituye el material que pisa, sino que lo desplaza. Por lo que si insertamos en un espacio en blanco entre medias de clips los de la derecha se desplazarán.

    * **Duplicar:** **`(Ctrl+D)`** Duplica lo seleccionado.

    * **Eliminar Selección (No elimina el hueco):** **`(Supr)`** Elimina lo seleccionado, sea un clip completo, varios, o parte de ellos mediante la selección libre, sin mover el resto, dejando el hueco de lo eliminado. Puesto en en Olive las selecciones pueden ser múltiples sin ser continuas, o sea que podemos tener varios clips seleccionados sin que sean contiguos, o incluso fragmentos de estos también sin que sean contiguos, con la tecla de suprimir se eliminará todo lo seleccionado dejando vacío lo que ocupaban estas o esta selección. En algunos teclados la tecla de suprimir viene marcada con el diminutivo "Del" de "Delete" (Suprimir en inglés).

    * **Extraer Selección (Elimina el hueco):** **`(Máy+Supr)`** Como indica el enunciado suprime lo seleccionado desplazando lo que hay tras la selección hacia la izquierda eliminando el hueco. El desplazamiento afecta a todas las pistas aunque la selección sea unicamente en una. O sea que los clips o fragmentos de estos que estén a la derecha de la selección se desplazarán hacia la izquierda juntando los clips o fragmentos sin dejar espacio vacío entre ellos. Cuidado que si tenemos varias pistas superpuestas, por ejemplo un clip de vídeo con un clip de texto encima y este clip a continuación tiene otro clip y seleccionamos un fragmento del clip de abajo, del primero de texto citado, los clips de las pistas de arriba se solaparán puesto que el de más a la derecha se desplazará hacia la izquierda. Por lo que cuando usemos este modo de eliminación debemos tener mucho cuidado con lo que tengamos en las pistas superiores o inferiores si tan sólo seleccionamos un clip de las diferentes pistas que conforman la columna.

    * **Dividir clips:** **`(Ctrl+K)`** Divide los clips. Puede funcionar de varios modos, si no hay nada seleccionado en la línea de tiempo lo que hace es dividir los clips que el cursor de reproducción atraviese. En caso de tener una columna, o sea varios clips uno encima de otro, los dividirá todos. En el anterior caso citado si solo queremos dividir uno de los que el cursor atraviesa deberemos seleccionarlo, si seleccionamos varios dividirá todos los seleccionados e ignorará los no seleccionados. El otro modo es en selecciones parciales de clips, realizadas con la herramienta de selección, dividirá desde el inicio de la selección hasta el final.

    * **Seleccionar todo:** **`(Ctrl+A)`**

    * **Deseleccionar todo:** **`(Ctrl+Máy+A)`**

    * **Añadir Transición Predeterminada:** **`(Ctrl+Máy+D)`**

    * **Unir/Separar clips seleccionados:** **`(Ctrl+L)`**

    * **Habilitar/Deshabilitar clips seleccionados:** **`(Máy+E)`**

    * **Anidar selección en una secuencia:** Anidar en una secuencia es un modo muy útil de agrupar varios clips en un solo clip, que en este caso es una secuencia que podemos insertar en otra como si fuera un clip de video y en cualquier momento podemos abrir esta y editarla. Esta anidación se compone de los clips que tengamos seleccionados en el momento de usar este comando.

    * **Extraer desde el punto de inicio del clip:** **`(Q)`** Si lo aplicamos en un espacio vacío borra el espacio vacío del lado izquierdo del cursor de reproducción. Esta función también elimina imágenes si el cursor está en un clip. Si lo aplicamos a un clip  lo que hace esta función es extraer el clip que es atravesado por el cursor de reproducción desde el inicio del mismo hasta la posición del cursor, desplazando éste hacia la izquierda junto con todo lo que tenga detrás (a su derecha). Si hay otros clips encima o debajo que choquen con el cursor de reproducción cuando se desplacen pueden alterar el resultado, por lo que en estos casos hay que observar bien el proceso, puesto que el resultado puede no ser el deseado.

    * **Extraer desde el punto final del clip:** **`(W)`** 
Si lo aplicamos a un espacio vacío borra el espacio vacío del lado derecho del cursor de reproducción. Esta función también elimina imágenes si el cursor está en un clip. Si lo aplicamos a un clip funciona exactamente igual que el anterior, pero extrae desde el final del clip a la posición del cursor de reproducción, desplazando todo lo que tenga a su derecha el fragmento extraído. Al igual que el anterior si hay clips encima o debajo sobre el fragmento que va ser extraído el resultado puede no ser el deseado.

    * **Eliminar desde el punto de inicio del clip:**  **`(Ctrl+Alt+Q)`** Esta función lo que hace es eliminar desde el inicio del clip hasta la posición del cursor de reproducción sin mover nada. En pistas superpuestas el resultado puede variar.

    *  **Eliminar desde el punto final del clip:** **`(Ctrl+Alt+W)`** Hace exactamente lo mismo que el anterior pero eliminando desde el final del clip hasta la posición de cursor de reproducción sin mover nada. Atención en fragmentos de pistas apiladas, el resultado puede variar y no ser el deseado.

    *  **Establecer punto de entrada:** **`(I)`** Establece el punto de inicio de la zona de edición de la línea de tiempo.

    *  **Establecer punto de salida:** **`(O)`** Establece el punto de final de la zona de edición de la línea de tiempo.

    *  **Resetear punto de entrada**

    *  **Resetear puno de salida**

    *  **Limpiar puntos de Entrada/Salida**: **`(G)`**

    *  **Eliminar lo comprendido entre los puntos de Entrada/Salida:** **`(;)`** En teclado en español este acceso de teclado es **`(Máy+,)`** Este comando elimina lo comprendido por la zona de edición dejando el hueco.

    *  **Extraer lo comprendido entre los puntos de Entrada/Salida:** **`(')`** En este caso se elimina lo abarcado por la línea de edición y todo lo que esté a la derecha de ésta se desplaza a la izquierda. Se elimina el hueco.

    *  **Establecer/Editar Marcador**

***

* ### Ver

    * **Ampliar:** **`(=)`**

    * **Reducir:** **`(-)`**

    * **Aumentar la altura de la pista:** **`(Ctrl+=)`**

    * **Disminuir la altura de la pista:** **`(Ctrl+-)`**

    * **Alternar Mostrar Todo:** **`(\)`** En el teclado en español este acceso se compone de **`(AltGr+º)`**

    * **Ver las líneas de las pistas**

    * **Ondas de audio recortadas**

        ***

    _Los parámetros del siguiente bloque indican como se visualizarán los indicadores de tiempo_
    * **Fotogramas**

    * **Descartar fotograma (Drop Frame)**

    * **No descartar fotograma (Non-Drop Frame)**

    * **Milisegundos**

        ***

    * **Área segura para Títulos y Acción:** La opciones están en un desplegable y son:
        * **Apagado**
        * **Por defecto**
        * **4:3**
        * **16:9**
        * **Personalizado**

    * **Pantalla completa:** **`(F11)`**

    * **Visor a pantalla completa:** Por visor entiéndase el monitor de visualización del proyecto a pantalla completa. Para salir de este modo pulsar la tecla **`(Esc)`** o situar el cursor del ratón en la parte alta del monitor y hacer clic en el texto que indica para salir del citado modo.

***

* ### Reproducción

    * **Ir al inicio** **`(Home)`**

    * **Fotograma anterior** **`(Flecha Izq)`**

    * **Reproducir/Pausar** **`(Espacio)`**

    * **Reproducir desde la marca de entrada a la marca de salida** **`(Máy+Espacio)`**

    * **Siguiente fotograma** **`(Flecha Der)`**

    * **Ir al final** **`(Fin)`**

    * **Ir al corte anterior** **`(Flecha Arriba)`**

    * **Ir al siguiente corte** **`(Flecha Abajo)`**

    * **Ir al punto de entrada** **`(Máy+I)`**

    * **Ir al punto de salida** **`(Máy+O)`**

    * **Reproducir hacia la Izquierda (Inversa)** **`(J)`**

    * **Parar la Reproducción** **`(K)`**

    * **Reproducir hacia la Derecha (Normal)** **`(L)`**

    * **Bucle (Loop)**

***

* ### Ventana

    ![Menús Olive Video Editor - Ventana](https://olivevideoeditor639es.files.wordpress.com/2019/07/olive_menus_ventana_02.png)

    En este menú en la parte de arriba tenemos los conmutadores para activar y desactivar la visualización de los diferentes paneles de la interfaz. Esto es muy útil cuando estamos trabajando en un determinado panel el poder cerrar de manera sencilla los que no precisamos para tener mayor espacio y volverlos a abrir cuando volvamos a necesitarlos.
    
    * **Maximizar Panel:** Maximiza el panel activo.

    * **Bloquear Paneles:** Muy útil para mantener fija la configuración de los paneles.

    * **Restaurar valores por defecto de la interfaz:** Se agradece este comando que en caso de desconfigurar la interfaz de usuario de una manera rápida recuperamos su aspecto por defecto.

***

* ### Herramientas


// EN CONSTRUCCIÓN \\\