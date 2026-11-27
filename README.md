# Goldzco · Joyería Dubai 3D

Maqueta 3D interactiva del local (Retail 9-01, 9-02 y 9-03, 173,44 m²) para probar distribuciones de muebles y formas de acomodar las prendas en las vitrinas.

## Cómo usarla

Abre `index.html` en un navegador actualizado (Chrome, Edge o Safari). Necesita conexión a internet la primera vez, porque carga la librería 3D (three.js 0.160.0) desde jsDelivr.

- **Mover muebles:** clic y arrastrar. Girar, pegar a la pared, duplicar, eliminar y deshacer.
- **Acomodar prendas:** elegir un tipo de exhibición y hacer clic en un compartimiento, una fila o un mueble entero.
- **Vistas:** general, planta, entrada, pasillo, vitrinas, fondo, fachada y lateral.
- **Versiones:** se guardan en el navegador; se pueden importar desde un archivo `.json`.

## Qué es exacto y qué es estimado

- Del plano: frente de 20,10 m, fondo de 6,60 m (10,04 m en el 9-01), columnas, cinco vanos al frente y tres en el lateral.
- Estimado a partir de fotos y video: posición de cada mueble, altura del techo (3,30 m), medidas de las vitrinas, ubicación de la bóveda y cuáles vanos son puerta.

El botón "Exportar render de esta vista" guarda un PNG de 3840 px de ancho desde la posición de cámara elegida.

## Segundo local

`local2/index.html` es la misma herramienta adaptada al segundo local (F&B 02, 110,80 m²), con los muebles blancos con filetes cobre y vidrio que aparecen en su video. La posición de los muebles y de la oficina es una estimación a partir del video.

## Guardado en la nube

Si el enlace lleva una clave después de `#` (16 caracteres o más), la distribución y las versiones se guardan en Firebase Realtime Database y se sincronizan en tiempo real entre todos los que abran ese mismo enlace. Sin clave, todo queda solo en el navegador. La clave no está en este repositorio.

## Local 3 (borrador)

`local3/index.html` es un borrador de prueba de una cafetería de 4,00 × 2,00 m, con paredes blancas y mobiliario negro. Solo las medidas son reales; puerta, ventana, altura y distribución son supuestos.
