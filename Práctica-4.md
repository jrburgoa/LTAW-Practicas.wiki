<img src="https://github.com/user-attachments/assets/9434a32d-d487-4ee6-9e36-ca6a4b3ee933" alt="Portada width="800">
<img src="https://github.com/user-attachments/assets/2c0404d6-8959-4200-8174-0d1c07254ced" alt="Portada width="800">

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