<img src="https://github.com/user-attachments/assets/9434a32d-d487-4ee6-9e36-ca6a4b3ee933" alt="Portada" width="800">
<img src="https://github.com/user-attachments/assets/2c0404d6-8959-4200-8174-0d1c07254ced" alt="Portada" width="800">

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
## Objetivo
- Transformar el servidor web de chat en una aplicación de escritorio.
- Facilitar su uso: basta `npm start` para arrancar la ventana y el servidor.

## Características principales
- Interfaz gráfica que muestra:
  - Versión de Node.js
  - Versión de Electron
  - Versión de Chrome embebido
  - Dirección IP y puerto donde los clientes deben conectarse
  - Últimos mensajes recibidos del canal general
  - Contador y lista de usuarios conectados
- Botón “Test” para emitir un mensaje de prueba desde la interfaz a todos los clientes.
- Calculo automático de la URL de conexión a partir de la IP local (no hard-coded).

## Especificaciones técnicas
1. Base: servidor Express + Socket.IO de la P3.  
2. Frontend Electron:

   - Proceso **main** levanta el servidor HTTP y abre la ventana.
   - Proceso **renderer** pinta los datos recibidos (mensajes, usuarios, versiones).
   - Comunicación entre procesos vía `ipcMain` / `ipcRenderer`.  
3. Flujo de arranque:

   1. Instalamos *Node*, también necesitamos el package.json de las sesión 10 de teoría.
   2. Instalamos el resto de dependencias como: *ip, colors, express, electron, socket.io*
   3. `npm start` → abre la GUI y el servidor  
   4. Clientes acceden desde el navegador a `http://<IP-local>:8080` para chatear 
 
4. No hace falta empaquetado final; se ejecuta directamente con Node/Electron.

---

## Características

La app extiende el servidor de la P3 añadiendo una GUI que concentra en un único sitio toda la información y control del chat.

- **Panel de versiones**  
  Muestra en tiempo real las versiones de:
  - Node.js  
  - Electron  
  - Chrome (Chromium embebido)  
  - La propia aplicación  

<img src="https://github.com/user-attachments/assets/5315ae7e-780f-4071-a11a-5d7813aab1d9" alt="Version" width="200">

- **Sección de usuarios conectados**  
  Lista y cuenta cuántos están en línea, con indicador visual de presencia.  

<img src="https://github.com/user-attachments/assets/c278a809-8360-40b9-ac61-43284527715a" alt="Version" width="200">

- **Chat general**  
  Reproduce en un área central todos los mensajes públicos que llegan al canal “general”.  
  No incluye conversaciones privadas para mantener la privacidad.  
<img src="https://github.com/user-attachments/assets/b4f42583-9688-4edf-b88f-db50d57e03b8" alt="Users" width="800">  

- **Botones de prueba, envío y clear**  
  - **Test**: dispara el mensaje fijo “Este es un mensaje de prueba” al canal general.  
  - **Enviar**: toma el texto del input y lo remite a todos los clientes.
  - **Clear**:Quita todos los mensajes para tener un chat más limpio.


Con estas innovaciones, cualquier usuario de la red local podrá gestionar y supervisar el chat sin tocar la consola ni buscar URLs: todo queda accesible desde la ventana de escritorio.  

## Mejoras

- **Código QR integrado**  
  Al iniciar, la app genera un código QR que apunta a la dirección del servidor.  
  Los usuarios solo escanean con el móvil y acceden al chat sin teclear IP ni puerto.

- **Botón de Clear**  
  Sirve para eliminar los mensajes que hay en el chat en ese momento para dejar un chat más limpio

---

## Documentación técnica

**Estructura clave**  
- `P4/P3/` – complementarios del main.js (userChat.html, css, js)
- `P4/` – front original (Main.js)  
- `renderer.html` – plantilla HTML  
- `renderer.css` – estilos  
- `renderer.js` – listeners IPC → actualiza el DOM  
- `renderer_UI.js` – listeners UI → envía eventos al main  
- `QR.png` –  carga del QR  
- `main.js` – proceso principal (extiende `server.js` de la P3)  
- `package.json` – dependencias y scripts

***main.js***  
- Arranca **Express+Socket.IO** (login, mensajes).  
- Al iniciar el servidor crea la ventana Electron.  
- Genera un QR y envía versiones/IP/puerto → renderer (via IPC).  
- Reenvía cada mensaje y estado de usuarios al renderer (`genChat`, `usersCon`).

## AUTOR ##

[JOHANN BURGOA](https://github.com/jrburgoa)

## LICENCIA

![image](https://github.com/user-attachments/assets/45e1c883-5d4e-4e78-aac6-fd48c406f29d)



