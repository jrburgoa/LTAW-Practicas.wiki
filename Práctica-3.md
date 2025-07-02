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
<img src="https://github.com/user-attachments/assets/f93c1d12-c884-4739-8eb0-68911317f8b2" alt="Captura 3" width="400">

- Canal global y chats privados  
  Mensajes globales a todos y conversaciones uno-a-uno.

<img src="https://github.com/user-attachments/assets/604c5644-14fa-49a8-ba90-3edc4a478abd" alt="Captura 3" width="800">


- Notificaciones de conexión/desconexión  
  Avisos en el chat general cuando alguien entra o sale.

<img src="https://github.com/user-attachments/assets/28f592cb-19df-4a06-a984-6196083e75c3" alt="Captura 3" width="400">

- Comandos del servidor  
  - `/help`: lista de comandos  
  - `/list`: usuarios conectados  
  - `/hello`: saludo del servidor  
  - `/date`: fecha y hora actual
<img src="https://github.com/user-attachments/assets/fbf79f44-88b6-40d4-b7c7-465c0b00d189" alt="Captura 3" width="800">

- Saludo al inicio.  

<img src="https://github.com/user-attachments/assets/a0c5b0a8-a735-41fe-8619-2aa01f1558e3" alt="Captura 3" width="400">

- Lista de usuarios en tiempo real y notificación de mensajes no leidos  
  Barra lateral que muestra quién está conectado.

<img src="https://github.com/user-attachments/assets/8e1d5570-a38c-4beb-9b5c-1cf000ea7f9b" alt="Captura 3" width="400">

- Mensajes estilo burbuja  
  Propios alineados a la derecha, ajenos a la izquierda, con flechas y colores distintos.

<img src="https://github.com/user-attachments/assets/f4c86cca-c1fa-4a6d-b1e8-b21b1b220b62" alt="Captura 3" width="800">

---

## Mejoras

- Sonido al recibir mensajes.  
- Badge de no leídos  
  Contador rojo junto a cada chat privado que muestra mensajes pendientes.  
- Autoscroll inteligente  
  Baja la ventana solo si el usuario está viendo el final.  
- Tema oscuro y tipografía “SpideyFont”  
  Fondo de telaraña y paleta de grises/rojos inspirada en Spider-Man.

---

## Documentación técnica

### Proceso de login
Al acceder, el cliente envía un nickname.  
El servidor verifica que no exista y que no sea “server” (caso insensible).  
- Si falla, devuelve un error.  
- Si pasa, devuelve la página de chat y arranca la conexión WebSocket.

### Eventos de Socket.io
Los intercambios usan eventos para separar responsabilidades:

- **connect**  
  Inicia el canal WebSocket.  
- **connect_login**  
  Tras `connect`, el cliente envía su usuario para ligarlo al socket.  
- **chatList**  
  El servidor emite la lista actualizada de usuarios conectados.  
- **message**  
  Ruta única para todos los mensajes (globales, privados o comandos).  
- **disconnect**  
  Se dispara cuando un cliente cierra la pestaña; limpia la lista y notifica salidas.

### Comandos especiales
Los mensajes que empiezan por `/` no se reenvían globalmente.  
El servidor los interpreta internamente y responde solo al emisor.  
(`/help`, `/list`, `/hello`, `/date`, etc.)

### Otras funcionalidades
- Cada mensaje lleva adjunta la hora de envío.  
- El comando `/list` muestra los usuarios conectados.  
- Las conversaciones privadas censuran la emisión de comandos al resto.

## AUTOR

[JOHANN BURGOA](https://github.com/jrburgoa)

## LICENCIA

![image](https://github.com/user-attachments/assets/45e1c883-5d4e-4e78-aac6-fd48c406f29d)




