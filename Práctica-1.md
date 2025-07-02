# ÍNDICE
- **[Documentación técnica](https://github.com/jrburgoa/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#documentaci%C3%B3n-t%C3%A9cnica)**
- **[Servidor (Back-end)](https://github.com/jrburgoa/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#servidor-back-end)**
- **[Servidor (Front-end)](https://github.com/jrburgoa/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#servidor-front-end)**
- **[Manual de usuario](https://github.com/jrburgoa/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#manual-de-usuario)**


## Documentación Técnica
Este proyecto consiste en el desarrollo de una tienda online dedicada a la venta de **Tarjetas Gráficas NVIDIA**. 
La idea es ofrecer un espacio donde los usuarios puedan conocer los modelos disponibles, sus especificaciones y realizar compras de forma sencilla. 

A continuación, se explica la estructura del sistema y cómo se han implementado sus diferentes componentes.

## Servidor (Back-end)

Para gestionar el servidor, vamos a usar **Node.js**, utilizando los módulos `http`, `fs` y `path`. El archivo principal es `tienda.js`, donde se configura el servidor web que escucha en el puerto **8001**, proporcionando los archivos necesarios a los usuarios. 

Si algún recurso no está disponible, se redirige automáticamente a una página de error (`error.html`). También se incluye una función que imprime en la terminal detalles sobre los archivos solicitados, facilitando el seguimiento del tráfico en la tienda.


## Servidor (Front-end)
La interfaz visual de la tienda, llamada **MSI GPUs STORE**, está diseñada en `front-end.html`. Desde la página principal, los visitantes pueden ver los **diferentes modelos de tarjetas gráficas disponibles**, cada uno con su propia página (`producto1.html`, `producto2.html`, `producto3.html`). 

Cada producto cuenta con una **descripción detallada**, su **precio** y un **botón de regreso a la página principal**. La apariencia de la tienda está definida en `front-end.css`, donde se han diseñado los estilos para mejorar la experiencia del usuario.

## Manual de usuario
Para empezar ejecutando el servidor, tenemos que iniciar **tienda.js**. Tenemos que abrir el terminal, acceder a la ubicación donde se ubica nuestro servidor y ejecutamos lo siguiente:

`node tienda.js`

Una vez realizado este paso, el servidor estará pendiente de las peticiones que le lleguen en el puerto establecido.

Por ultimo nos dirigimos al navegador y buscamos la siguiente URL: [https://localhost:9090/](https://localhost:8001/)

## CARACTERÍSTICAS DE MI PÁGINA WEB

* Aquí podemos ver la página principal:
<img src="https://github.com/user-attachments/assets/0380e412-1d57-4601-b57c-7a963322ea7f" alt="Captura 1" width="800">

* Si entramos en algún apartado haciendo "click" sobre el producto que nos interesa:
<img src="https://github.com/user-attachments/assets/985efeb2-85ea-4e25-9ad5-3d9cbbf24745" alt="Captura 2" width="800">

* Si queremos entrar en algún apartado y no tiene servicio, recibiremos un error:
<img src="https://github.com/user-attachments/assets/bd68e77a-86ed-4b6e-96bb-c33d86b28d48" alt="Captura 3" width="800">


## AUTOR

[JOHANN BURGOA](https://github.com/jrburgoa)

## LICENCIA

![image](https://github.com/user-attachments/assets/45e1c883-5d4e-4e78-aac6-fd48c406f29d)
