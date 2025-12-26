# Liroda Print Service

Este es un servicio de escritorio autocontenido, construido con Electron, que actúa como un puente entre la aplicación web de Liroda (en la nube) y las impresoras físicas (tiqueadoras térmicas) en la red local del bar o restaurante.

## Propósito

Las aplicaciones web, por razones de seguridad, no pueden acceder directamente al hardware local de un usuario, como las impresoras USB o de red. Este servicio resuelve ese problema al:

1.  **Ejecutarse localmente** en una computadora del establecimiento que tenga acceso a las impresoras.
2.  **Exponer una API local simple** a través de un servidor Express.
3.  **Recibir órdenes de impresión** desde el backend principal de Liroda (Laravel).
4.  **Traducir** los datos de la comanda/ticket al lenguaje específico de la impresora (ESC/POS).
5.  **Enviar** el trabajo de impresión a la impresora correcta (Caja, Cocina, Barra).

## Arquitectura

- **Proceso Principal (`main.ts`):** Es el backend de la aplicación Electron. Utiliza Node.js. Es responsable de crear la ventana de la interfaz, iniciar el servidor API local y manejar la comunicación con el hardware.
- **Proceso de Renderizado (`renderer.ts` y `index.html`):** Es el frontend de la aplicación Electron. Es una página web simple que actúa como panel de configuración para mapear estaciones (Caja, Cocina) a impresoras físicas.
- **Script de Precarga (`preload.ts`):** Un script que se ejecuta en un contexto privilegiado para exponer de forma segura funciones del proceso principal (como `getPrinters`) al proceso de renderizado, sin comprometer la seguridad.
- **Servidor API (`server.ts`):** Inicia un servidor Express que escucha en `localhost:9090` las peticiones `POST` para imprimir.
- **Lógica de Impresión (`printer.ts`):** Abstrae la complejidad de hablar con las impresoras. Utiliza la librería `node-thermal-printer` para generar los comandos ESC/POS.

## Flujo de Trabajo de Impresión

1.  **Evento en Liroda Web:** Un camarero envía una comanda o un gerente cierra una venta.
2.  **Llamada al Backend Principal:** El frontend de Next.js envía la petición al backend de Laravel.
3.  **Notificación al Servicio de Impresión:** Después de guardar los datos en su base de datos, el backend de Laravel hace una petición `POST` a la IP pública del bar, que debe estar redirigida (port forwarding) al `localhost:9090` de la máquina donde corre Liroda Print Service.
    - `POST http://<IP_PUBLICA_DEL_BAR>:9090/print/order`
    - `POST http://<IP_PUBLICA_DEL_BAR>:9090/print/ticket`
4.  **Procesamiento Local:** El servidor Express en `server.ts` recibe la petición.
5.  **Impresión:** El servidor llama a la función correspondiente en `printer.ts` (ej. `printOrder`), que formatea los datos y los envía a la impresora configurada.

## Cómo Empezar a Desarrollar

1.  **Instalar dependencias:**
    ```bash
    npm install
    ```
2.  **Compilar TypeScript a JavaScript:**
    ```bash
    npm run build
    ```
3.  **Iniciar la aplicación en modo desarrollo:**
    ```bash
    npm start
    ```

## Siguientes Pasos

- [ ] Implementar la lógica para guardar y cargar la configuración de las impresoras desde un archivo JSON local.
- [ ] Hacer que el servidor API utilice la impresora guardada en la configuración en lugar de un nombre fijo.
- [ ] Añadir más opciones de formato al ticket en `printer.ts`.
- [ ] Empaquetar la aplicación con `electron-builder` para crear instaladores para Windows y macOS.
# liroda-print-service
