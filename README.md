  # ⚾ TifloBéisbol

**TifloBéisbol** es un simulador de béisbol de alto rendimiento diseñado específicamente para ser **100% accesible** para personas con discapacidad visual. Utiliza una combinación de audio descriptivo, paisajes sonoros 3D (Spatial Audio) y retroalimentación háptica para llevar la emoción del diamante a cualquier dispositivo.

## 🚀 Características Principales

* **Accesibilidad Total:** Optimizado para lectores de pantalla (TalkBack/VoiceOver) con anuncios en tiempo real mediante `aria-live` y `SpeechSynthesis`.
* **Multijugador Online:** Juega contra amigos en tiempo real usando tecnología Peer-to-Peer (PeerJS). ¡Crea una sala y comparte el código de 4 dígitos!
* **Modo Solo (IA):** Enfréntate a la máquina en un duelo estratégico.
* **PWA (App Instalable):** Funciona como una aplicación nativa en Android e iOS y permite el juego **Offline** (sin internet) gracias a su Service Worker.
* **Configuración Flexible:** Elige partidas de 3, 6 o 9 innings.
* **Control Táctil y de Teclado:** Atajos rápidos con teclado numérico (teclas 0-3) para una respuesta instantánea.

## 🛠️ Tecnologías Utilizadas

* **HTML5 & CSS3:** Interfaz responsiva y animaciones SVG de bajo consumo.
* **JavaScript (Vanilla):** Lógica del juego pura, sin dependencias pesadas.
* **PeerJS:** Conectividad WebRTC para el modo multijugador.
* **Web Audio API:** Gestión de sonidos y ambiente de estadio.
* **Service Workers:** Para la persistencia de datos y carga sin conexión.

## 📦 Instalación y Uso

No requiere instalación técnica. Solo accede al enlace de **GitHub Pages** y:

1.  **En Android:** Abre en Chrome -> Opciones -> Instalar Aplicación.
2.  **En iOS:** Abre en Safari -> Compartir -> Agregar a la pantalla de inicio.

## 📖 Cómo Jugar

1.  **Ofensiva:** Escucha el tipo de lanzamiento (Recta, Curva, Cambio). Presiona el botón de **Batear** (o Barra Espaciadora) en el momento justo del impacto sonoro.
2.  **Defensa:** Si el oponente batea, deberás tocar la base iluminada lo más rápido posible para lograr el Out.
3.  **Robo de Base:** Si tienes corredores, usa la tecla **R** para intentar estafar una base cuando el lanzador se prepare.

## 💙 Donaciones y Apoyo
Si te gusta este proyecto y quieres apoyar su mantenimiento y la creación de más juegos accesibles, puedes realizar una donación a través de PayPal:
[Donar vía PayPal](https://www.paypal.me/oscarinacgg)

---
*Desarrollado con pasión para derribar las barreras del juego digital.*
