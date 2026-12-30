# Salar de Uyuni · Espejo 3D

Experiencia interactiva y relajante en el Salar de Uyuni, Bolivia. Funciona en el navegador, tanto en computadora como en celular. El paisaje estilizado incluye el volcán Tunupa, montañas lejanas, montículos de sal y la Isla Incahuasi con sus cactus gigantes.

**Ábrelo aquí:** [https://jchelo21.github.io/salar-uyuni/](https://jchelo21.github.io/salar-uyuni/)

![Salar de Uyuni de noche con la Vía Láctea reflejada en el agua](og-preview.jpg)

## Características

- **Modo espejo:** una capa fina de agua, como en la temporada de lluvias, refleja el cielo y el paisaje. El movimiento del 4x4 y los toques en el agua crean ondas que se expanden.
- **Cielos:** amanecer, mediodía, atardecer rosado y noche estrellada con la Vía Láctea reflejada. También se puede activar un ciclo automático.
- **Modo seco con huellas:** superficie de sal blanca con sus característicos polígonos. El 4x4 deja marcas de llantas y al tocar la sal quedan pisadas.
- **4x4 y cámaras:** conduce un 4x4, explora con la vista libre o deja que el recorrido automático recorra el salar.
- **Foto Dino:** foto de perspectiva forzada con un dinosaurio de juguete que parece gigante junto a un turista y el 4x4. Tiene tres poses: a punto de comerse al turista, con el turista en la palma y con el turista huyendo.

## Controles

- **Superficie:** elige **Espejo (Lluvias)** o **Seco (Sal)**.
- **Cielo:** elige **Amanecer**, **Mediodía**, **Atardecer** o **Noche**, o activa **Ciclo automático del cielo**.
- **Recorrido:** cámara cinematográfica automática, ideal para grabar.
- **Vista libre:** arrastra con el mouse o el dedo para girar la cámara. Usa la rueda del mouse o dos dedos para acercarte o alejarte.
- **Conducir 4x4:** usa **W/S** o las flechas **arriba/abajo** para avanzar y retroceder, y **A/D** o las flechas **izquierda/derecha** para girar. En el celular, usa el joystick en pantalla.
- **Tocar el suelo:** crea ondas en el modo espejo o pisadas en el modo seco.
- **Foto Dino:** la cámara queda fija para conservar la ilusión. Cambia de pose con los botones de la parte inferior.
- **Crear onda** y **Limpiar huellas:** crean una onda adicional o borran las huellas de la sal.
- **Ocultar UI:** oculta la interfaz para grabar o tomar capturas. En el celular, el panel de controles comienza cerrado.

## Tecnología

Hecho con [Three.js](https://threejs.org/) y Grok Bot. Es una representación estilizada del Salar de Uyuni, no una reconstrucción geográfica exacta.

## Ejecutar en local

Sirve esta carpeta con un servidor web local, por ejemplo:

```sh
python3 -m http.server 8000
```

Después abre `http://localhost:8000` en un navegador con WebGL. Three.js r170 y OrbitControls están incluidos en `vendor/` (licencia MIT).
