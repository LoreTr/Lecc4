# ⏳ Ejercicio Práctico de Síntesis: Maquetando una Tarjeta de Perfil (60 Minutos)

El objetivo de este ejercicio es aplicar los conceptos de Modelo de Cajas, Tipos de Display (block, inline-block) y Posicionamiento (relative, absolute) para construir una tarjeta de perfil de usuario bien estructurada y dimensionada.


## 📝 Fase 1: Estructura y Contenido

En esta fase, solo se debe trabajar con el código

1) Contenedor Principal: Crea un div principal con la clase tarjeta-perfil.

2) Imagen de Perfil: Dentro, coloca un div con la clase avatar-contenedor. Dentro de este, añade una imagen de perfil (puedes usar un placeholder o una imagen local).

3) Información Básica: Debajo del contenedor del avatar, agrega un div con la clase info-usuario. Incluye un h2 para el nombre del usuario y un ``<p>`` para un título o descripción.

4) Botones de Acción: Crea otro div con la clase acciones. Dentro, coloca tres span (etiquetas en línea por defecto) con texto: "Seguir", "Mensaje", "Compartir".


Resultado esperado al final de la Fase 1: Una estructura HTML semántica y clara

## 📐 Fase 2: Modelo de Cajas y Tipos de Display

Ahora, aplica el CSS para dar forma y espacio a los elementos, utilizando los conceptos de width/height, padding, margin y display

1) Dimensionar la Tarjeta (tarjeta-perfil):
    * Define un ancho fijo (ej. 300px).

    * Aplica un margin: 50px auto; para centrarla horizontalmente.

    * Aplica un border delgado y un box-shadow para simular elevación (opcional, pero mejora la visualización).

    * Utiliza box-sizing: border-box; para asegurar que el padding no altere el ancho de 300px.

2) Ajustar el Avatar (avatar-contenedor)

    * Define un ancho y alto fijos para la imagen de perfil (ej. 120px x 120px).

    * Aplica un relleno (padding) interno de 5px para que la imagen no toque el borde del contenedor.

    * Utiliza margin: 10px auto; para centrar este contenedor dentro de la tarjeta.

    * Haz que el avatar-contenedor sea circular utilizando border-radius: 50%.

3) Formatear los Botones (acciones):

    * Aplica a los span la propiedad display: inline-block; para que se muestren uno al lado del otro y puedas aplicarles ancho, alto y relleno.

    * Asigna a cada span un padding horizontal (5px 10px) y un margin-right de 5px para separarlos.

## 📌 Fase 3: Posicionamiento

En esta fase, utilizarás position: relative y position: absolute para colocar un elemento clave fuera del flujo normal.

1) Preparar el Contenedor: Aplica al contenedor principal (tarjeta-perfil) la propiedad position: relative;. Esto lo convierte en el punto de referencia para los elementos hijos posicionados absolutamente.

2) Crear el "Badge" de Estado: Agrega un nuevo div con la clase badge-online (que simula un punto verde de "En línea") justo debajo del avatar-contenedor en el HTML.

3) Posicionar el Badge:

    * Aplica al badge-online la propiedad position: absolute;.

    * Utiliza las propiedades top y right con valores negativos (o altos/bajos) para mover el badge y que se solape ligeramente en la esquina superior derecha del avatar-contenedor.

    * Define un width y height pequeños (ej. 15px) y un border-radius: 50% para hacerlo circular.

## Fase 4: Personalización y toque final

1) Tipografía y Color: Ajusta la fuente y los colores de fondo y texto para que la tarjeta sea visualmente atractiva (ej. colores corporativos, tipografía más legible).

2) Bordes y Sombras: Experimenta con diferentes valores de border-radius y box-shadow para dar profundidad a la tarjeta.

3) Toca tu Borde y Relleno: Modifica el relleno y el margen de los elementos de texto (``h2`` y ``<p>``) para optimizar el espaciado vertical y la legibilidad.


### ⚠️ ¡Atención Alumno! Puntos Clave a Verificar:

* Modelo de Cajas: ¿El ancho de tu tarjeta incluye el borde y el relleno correctamente (gracias a box-sizing)?

* Elementos en Línea: ¿Los botones (span) se muestran en fila, y el inline-block te permitió darles dimensiones?

* Posicionamiento: ¿El badge se movió fuera del flujo y se posicionó exactamente en relación con la tarjeta (tarjeta-perfil) y no con el cuerpo de la página.



