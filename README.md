# Semana 12-13: WebXR Streetball VR

**Asignatura**: Informática Gráfica

**Autores:** Nicolás Hernández Castro y Gabriel Godoy Navarro  

Aplicación interactiva de realidad virtual (WebVR) desarrollada con **Three.js (r126)** y la API nativa **WebXR** que simula una cancha de baloncesto callejero. Permite agarrar y lanzar el balón, desplazarse por la pista mediante rayo láser o joystick, y competir en un modo contrarreloj de 60 segundos.

Enlace al Codesandbox: https://codesandbox.io/p/sandbox/semana-12-13-ig-cwhqyy?file=%2Findex.html

## Cómo se ha desarrollado

El proyecto está implementado en un único archivo autocontenido empleando módulos ES6 y APIs web estándar sin dependencias de compilación:

* **Motor 3D y Sesión Inmersiva:**
  * Configuración del renderizador con `renderer.xr.enabled = true`, mapa de sombras suaves (`PCFSoftShadowMap`) e integración del botón de acceso inmersivo `VRButton`.
  * Gestión del jugador mediante un contenedor (`userRig`) que agrupa la cámara y ambos controladores (`getControllerGrip`), permitiendo desplazar al usuario por el espacio virtual sin perder la referencia relativa de sus manos.
  * Modelos 3D de los mandos cargados dinámicamente con `XRControllerModelFactory`.

* **Entorno, Iluminación y Texturas Procedurales:**
  * **Cielo 360° y Decoración:** Esfera envolvente texturizada combinada con modelos 3D de árboles importados mediante `FBXLoader` y niebla exponencial para dar profundidad espacial.
  * **Generación Procedural en Canvas:** Para evitar dependencias externas pesadas, se generan dinámicamente en memoria las texturas de las líneas de la cancha, el tablero con recuadro de tiro, el marcador digital en tiempo real, los botones 3D y la textura del balón, incluyendo un mapa de relieve `bumpMap` con granulado de cuero y costuras oficiales.

* **Físicas del Balón y Detección de Colisiones:**
  * **Agarre y Lanzamiento Manual:** Uso de jerarquía padre-hijo (`controllerR.attach(ball)`) al agarrar y cálculo continuo de la velocidad lineal suavizada de la mano (`smoothedHandVel`) para aplicar el vector de impulso al soltar, afectado por gravedad.
  * **Colisiones y Puntuación:** Rebote calculado contra el plano del tablero, colisión contra el aro metálico mediante vectores normales, detección de paso descendente por el interior del aro (diferenciando tiros de 2 puntos y triples según la coordenada Z del jugador) y retorno automático tras tocar el suelo.

* **Audio Sintetizado (`Web Audio API`):**
  * Efectos de sonido generados en tiempo real mediante osciladores (`AudioContext`) para el agarre, rebote en tablero/aro/suelo y celebración de canasta.

### Tabla de controles

| Acción | Mando VR (Meta Quest / WebXR) | Emulador WebXR (PC) | Funcionamiento |
| :--- | :--- | :--- | :--- |
| **Agarrar balón** | **Mando derecho:** Mantener Gatillo | Mantener **`Clic izquierdo` del ratón** | Con la esfera en verde, mantener pulsado sujeta el balón en la mano. |
| **Lanzar balón** | **Mando derecho:** Impulsar brazo y soltar Gatillo | Apuntar con el ratón y soltar **`Clic izquierdo`** | En gafas VR aplica la dirección y velocidad de la mano. En emulador lanza con fuerza fija hacia donde estés mirando. |
| **Pulsar botones 3D** | **Mando izquierdo:** Apuntar + Gatillo | Apuntar con el rayo azul al cartel y pulsar la tecla **`Q`** | Activa los carteles interactivos `PEDIR BALÓN` o `MODO 60S`. |
| **Teletransporte** | **Mando izquierdo:** Apuntar al suelo + Gatillo | Apuntar con el rayo azul al suelo y pulsar la tecla **`Q`** | Desplaza al jugador al instante a cualquier punto libre de la pista. |
| **Desplazamiento libre** | **Mando derecho:** Joystick | **Flechas del teclado (`↑` `↓` `←` `→`)** | Permite caminar libremente por la cancha en la dirección hacia la que estés mirando. |

---

## Modos de Juego

* **Modo Libre:** Practica lanzamientos desde cualquier punto de la pista. Los tiros dentro de la zona suman **+2 puntos** y los realizados detrás de la línea de triple suman **+3 puntos**.
* **Modo Contrarreloj:** Reinicia el marcador e inicia una cuenta atrás de **60 segundos**. Cada vez que encestas, el soporte del balón cambia aleatoriamente de posición en la cancha para encadenar tiros desde distintos ángulos.

## Vídeo de demostración (en emulador)

[![Demostración IG Semana 12-13](https://img.youtube.com/vi/W8xAdJyA1Fs/maxresdefault.jpg)](https://www.youtube.com/watch?v=W8xAdJyA1Fs)
