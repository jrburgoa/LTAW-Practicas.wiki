<img src="https://github.com/user-attachments/assets/5ac6b287-98d0-4b18-aa8c-ca91a9a04a87" alt="Captura 3" width="800">

# Índice

1. [Introducción](#introducción)  
2. [Manual de usuario](#manual-de-usuario)  
3. [Características](#características)  
4. [Mejoras](#mejoras)  
5. [Documentación técnica](#documentación-técnica)  
6. [Autor](#autor)  
7. [Licencia](#licencia) 
---

## Introducción

Este proyecto es un chat web en tiempo real construido con **Node.js**, **Express** y **Socket.io**. Permite que múltiples usuarios se conecten desde el navegador, intercambien mensajes en un canal global o en conversaciones privadas y utilicen comandos especiales procesados por el servidor.

Cada nuevo usuario recibe un saludo personalizado según la hora del día y el resto es notificado de su llegada.

---

## Manual de usuario
# Cómo iniciar el servidor.
1. Clona o descarga el repositorio P3 en tu equipo.  
2. Abre una terminal dentro de la carpeta del proyecto.  
3. Instala las dependencias node.js.
5. Abre tu navegador y navega a `http://localhost:8080/`.

6. Introduce un nickname (no “server” ni uno ya en uso) y haz clic en **Entrar**.

7. Empieza a chatear:
   - Pulsa **Enter** o el botón **Enviar** para mandar mensajes.  
   - Selecciona usuarios en la barra lateral para chatear en privado.  
   - Escribe `/help`, `/list`, `/hello` o `/date` para ejecutar comandos del servidor.

---

## Características

- Nickname único  
  Validación en el servidor para evitar duplicados y nombres reservados.

- Canal global y chats privados  
  Mensajes globales a todos y conversaciones uno-a-uno.

- Notificaciones de conexión/desconexión  
  Avisos en el chat general cuando alguien entra o sale.

- Comandos del servidor  
  - `/help`: lista de comandos  
  - `/list`: usuarios conectados  
  - `/hello`: saludo del servidor  
  - `/date`: fecha y hora actual

- Saludo según la hora  
  “Buenos días”, “Buenas tardes” o “Buenas noches” al iniciar sesión.

- Lista de usuarios en tiempo real  
  Barra lateral que muestra quién está conectado.

- Mensajes estilo burbuja  
  Propios alineados a la derecha, ajenos a la izquierda, con flechas y colores distintos.

---

## Mejoras

- Sonido al enviar y al recibir mensajes.  
- Badge de no leídos  
  Contador rojo junto a cada chat privado que muestra mensajes pendientes.  
- Indicador “escribiendo…”  
  Aviso en el canal global cuando alguien está redactando.  
- Autoscroll inteligente  
  Baja la ventana solo si el usuario está viendo el final.  
- Tema oscuro y tipografía “SpideyFont”  
  Fondo de telaraña y paleta de grises/rojos inspirada en Spider-Man.

---

## Documentación técnica

### Estructura del proyecto

- `server.js`: Servidor HTTP + Socket.io  
- `userChat.html` / `userChat.js` / `userChat.css`: Frontend  
- `public/`: Recursos estáticos (imágenes, fuentes, sonidos)

### Flujo de conexión

1. **HTTP POST /login**  
   - Recibe `userName`.  
   - Valida unicidad y reserva “server”.  
   - Devuelve la interfaz de chat con el nickname inyectado.

2. **Socket.io**  
   - `connect`: abre WebSocket.  
   - `connect_login`: cliente envía su nickname.  
   - `chatList`: servidor envía lista de usuarios conectados.  
   - `message`: intercambio de mensajes o ejecución de comandos.  
   - `disconnect`: limpia lista y notifica salidas.

### Comandos especiales

El servidor interpreta mensajes que empiezan con `/` como comandos y responde solo al emisor. El resto de mensajes se reenvía globalmente o al destinatario privado.

### Historial en memoria

Se mantiene un objeto JS con el historial de cada canal:

```js
const CHAT_DATABASE = {
  general: "<div class='invisibleDiv'></div>",
  [userId]: "<div class='invisibleDiv'></div>",
  …
};

