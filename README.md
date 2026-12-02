# Práctica 4.2 Diseño de interfaces con Flexbox y CSS Grid

En esta práctica repasaremos los dos principales sistemas de maquetación de interfaces web mediante CSS: **Flexbox** y **CSS Grid Layout**.

Posteriormente, aplicaremos estos conocimientos al desarrollo de una interfaz web responsive de temática libre, combinando ambas técnicas para conseguir un diseño adaptable a diferentes dispositivos.

El proyecto deberá desarrollarse utilizando exclusivamente HTML y CSS, separando ambos lenguajes en archivos independientes.

## Parte 1  Repaso de Flexbox y CSS Grid

### Repaso de Flexbox

Finaliza el tutorial **Learn CSS: Layout with Flexbox de Codecademy** de la parte de *Learn intermediate CSS*: https://www.codecademy.com/learn/learn-css-flexbox-and-grid
      
![](media/a8ef4b8035dca1f0187f42c476dd20ce.png)  
      
![](media/566d4e87e8064f493da137dc5d096cd0.png)

 a. Captura la finalización de dicho módulo desde tu **cuenta** en el que se aprecie claramente que estás logueado con los datos de tu cuenta.

 b. Resuelve el ejercicio final (**Review**) y envía el código HTML y CSS resultante en la carpeta *parte1*

### Repaso de Grid Layout

Resuelve y practica los ejercicios de **CSS Grid** disponibles en el recurso interactivo GridGarden: <https://cssgridgarden.com/>

Realiza capturas de pantalla que muestren el nivel máximo alcanzado.

## Parte 2 Mini-proyecto: diseño de una interfaz web

**Entorno de trabajo:** Visual Studio Code.

Diseña y desarrolla una interfaz web de temática libre utilizando conjuntamente **Flexbox y CSS Grid Layout**.

Puedes elegir la temática, los colores, las tipografías, las imágenes y el estilo visual de tu interfaz.

### Estructura de la interfaz

La interfaz deberá incluir, como mínimo, las siguientes zonas, utilizando las etiquetas semánticas correspondientes de HTML:

- `header`: cabecera de la página.
- `nav`: menú de navegación.
- `main`: contenido principal.
- `aside`: contenido complementario o barra lateral.
- `footer`: pie de página.

Se utilizará **CSS Grid Layout** para:
- Estructura general de la página: header, main, aside y footer.
- Distribución de una colección de al menos seis tarjetas.
- Reorganización de los elementos según el tamaño de pantalla.
- Definición de filas, columnas, áreas y separación entre elementos. definir la estructura general de la página. 

Se utilizará Flexbox para:
- Menú de navegación con al menos cuatro enlaces y un logo SVG.
- Distribución del contenido interno de las tarjetas.
- Alineación de botones, iconos o textos.
- Agrupación y distribución de otros elementos de la interfaz.

El siguiente esquema muestra un ejemplo de cómo pueden combinarse ambos sistemas de maquetación:

![Ejemplo de estructura con Flexbox y CSS Grid](media/estructura-flex-grid.png)

### Menú de navegación

El menú creado mediante **Flexbox** deberá incluir:

- Un nombre o título identificativo.
- Un logotipo en formato SVG.
- Al menos cuatro enlaces relacionados con la temática elegida.
- Una distribución adecuada de los elementos mediante Flexbox.
- La posibilidad de reorganizar los elementos cuando disminuya el espacio disponible.
- Una cabecera o menú que permanezca visible al hacer scroll, utilizando `sticky` o `fixed`.

Personaliza libremente los colores, las fuentes y el diseño del menú.

Los enlaces no tienen que dirigir necesariamente a otras páginas reales.

### Contenido principal

El contenido principal deberá incluir una colección de al menos **seis elementos visuales**, adaptados a la temática elegida.

Por ejemplo:

- Tarjetas de productos.
- Tarjetas de películas.
- Destinos turísticos.
- Fotografías.
- Indicadores de información.

Utiliza **CSS Grid** para distribuir los elementos en filas y columnas.

Cada tarjeta deberá contener varios elementos, como imágenes, títulos, descripciones, etiquetas, botones o iconos.

Utiliza **Flexbox** para distribuir el contenido interno de las tarjetas o agrupar sus elementos.

### Adaptación responsive

Adapta la interfaz desarrollada para que pueda visualizarse correctamente en, al menos, tres tamaños de pantalla:

| Dispositivo | Ancho de referencia |
|-------------|--------------------:|
| Escritorio  | 1440px              |
| Tablet      | 768px               |
| Móvil       | 375px               |

Utiliza las propiedades de Flexbox y Grid, junto con las **media queries** que consideres necesarias.

El siguiente esquema muestra un ejemplo de cómo podría reorganizarse la interfaz:

![Adaptación responsive de la interfaz](media/estructura_responsive.png)

### Herramientas de desarrollo

#### Inspector de elementos

Utiliza el inspector de elementos del navegador (F12) para visualizar los contenedores Flexbox y Grid de tu interfaz y haz al menos 3 capturas de pantalla.

Realiza dos capturas de pantalla:

- Una en la que se visualice un contenedor Flexbox y su distribución de elementos.
- Otra en la que se visualice un contenedor Grid con sus filas, columnas o áreas.

Identifica las principales propiedades responsables de la distribución de cada contenedor.

#### Uso de herramientas de IA

Durante el desarrollo del mini-proyecto puedes utilizar herramientas de inteligencia artificial como apoyo al diseño, la generación de código o la resolución de problemas.

Algunas herramientas que puedes utilizar son:

- [ChatGPT](https://chatgpt.com/).
- [Claude](https://claude.ai/).
- [v0](https://v0.app/).
- [UI Prompt](https://uiprompt.art/).

Si has utilizado alguna herramienta de IA, incluye en la documentación de la práctica:

- La herramienta utilizada.
- Un ejemplo de los prompts empleados.
- Al menos dos modificaciones realizadas manualmente sobre
  el código generado, explicando su finalidad.
- Algún problema, limitación o resultado inesperado que
  hayas encontrado, si procede.

Independientemente de las herramientas utilizadas, deberás comprender el código entregado y ser capaz de explicar y modificar sus propiedades CSS.