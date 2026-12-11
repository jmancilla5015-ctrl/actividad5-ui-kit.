
# UI Kit - Sistema de Control de Rescate y Adopción Animal

## 1. Descripción del proyecto

Este proyecto consiste en el desarrollo de una biblioteca de componentes visuales (UI Kit), utilizando HTML5 y CSS3 puro, como parte de la Unidad 3: Estilo de un documento web y diseño adaptable.

La finalidad es establecer una línea gráfica uniforme para el Sistema de Control de Rescate y Adopción Animal, mediante componentes reutilizables que faciliten la presentación y organización de la información.

## 2. Objetivo

Diseñar y desarrollar componentes de interfaz de usuario reutilizables, aplicando variables CSS, modelo de cajas, selectores, pseudoclases y diseño adaptable.

## 3. Tecnologías utilizadas

- HTML5: estructura y organización semántica del contenido.
- CSS3: diseño visual y estilos de los componentes.
- Visual Studio Code: editor de código.
- Google Chrome: pruebas de visualización.
- Git: control de versiones.
- GitHub: almacenamiento y publicación del proyecto.

## 4. Estructura del proyecto

actividad5-ui-kit-rescate-animal/

| Archivo | Descripción |
|---------|-------------|
| index.html | Página principal y demostración de componentes. |
| style.css | Hoja de estilos y diseño del sistema. |
| README.md | Documentación y guía de utilización. |

## 5. Componentes desarrollados

### 5.1. Botones

Se desarrollaron tres variantes:

- btn-primary: botón para acciones principales.
- btn-secondary: botón para acciones secundarias.
- btn-danger: botón para acciones de peligro.

Los botones incluyen efectos visuales mediante la pseudoclase :hover y estados de enfoque mediante :focus-visible.

### 5.2. Formularios

Se desarrollaron los siguientes elementos:

- Campos de texto mediante input.
- Listas desplegables mediante select.
- Opciones de selección mediante input type="radio".
- Área de texto mediante textarea.

Los campos presentan bordes, espaciado interno y efectos visuales al recibir el foco.

### 5.3. Tarjetas

Se implementaron tarjetas informativas para representar animales rescatados.

Cada tarjeta muestra el nombre, tipo de animal, estado y nivel de urgencia.

Se utilizaron box-shadow, border-radius y efectos de interacción.

### 5.4. Alertas y etiquetas

Se desarrollaron etiquetas para identificar los niveles de urgencia:

- Alta: atención inmediata.
- Media: requiere seguimiento.
- Baja: atención programada.

También se incorporaron etiquetas para los estados Rescatado, En tratamiento y En adopción.

## 6. Paleta de colores

Los colores principales se definieron mediante variables CSS dentro de :root.

- Primario: #2563EB
- Secundario: #475569
- Éxito: #16A34A
- Error: #DC2626
- Advertencia: #F59E0B

## 7. Guía básica de uso

### Utilizar los botones

Para crear un botón, se debe utilizar la clase general btn junto con la variante deseada.

Ejemplo:

<button class="btn btn-primary">Registrar rescate</button>

### Utilizar los campos de formulario

Los campos se pueden construir mediante las etiquetas input y select, utilizando la clase form-group para mantener una presentación uniforme.

### Utilizar las tarjetas

Para crear una tarjeta se utiliza la clase animal-card y las clases internas correspondientes para el contenido.

### Utilizar las etiquetas

Se utiliza la clase badge junto con la variante de urgencia correspondiente.

Ejemplo:

<span class="badge badge-high">Urgencia alta</span>

## 8. Diseño adaptable

El proyecto utiliza media queries para adaptar la presentación a diferentes tamaños de pantalla.

Se establecieron reglas para tabletas y teléfonos celulares.

También se incorporaron indicadores de enfoque para facilitar la navegación mediante teclado.

## 9. Ejecución del proyecto

1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Verificar que index.html y style.css se encuentren en la misma carpeta.
4. Abrir index.html en un navegador web.
5. Explorar las diferentes secciones del UI Kit.

## 10. Conclusión

El desarrollo de esta biblioteca permitió aplicar los conocimientos de CSS3 mediante la creación de componentes reutilizables para un sistema de rescate y adopción animal.

Además, se trabajó con variables, pseudoclases, modelo de cajas y reglas de diseño adaptable, buscando mantener una interfaz organizada, accesible y consistente.
## Integración con Gitflow

La biblioteca de componentes UI Kit se desarrolla en la rama feature/ui-kit.
Una vez completada su implementación, los cambios se integran en la rama develop. 
