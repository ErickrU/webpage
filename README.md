# webpage

Panel web para una estación IoT: un ESP8266/ESP32 con sensor DHT11 escribe lecturas en Firebase Realtime Database y una página en Firebase Hosting las muestra tras iniciar sesión. Proyecto académico (UTEC Tulancingo, 2022), sin mantenimiento.

## Contenido

```
public/index.html          página con inicio de sesión y lecturas de temperatura y humedad
public/scripts/auth.js     inicio y cierre de sesión con Firebase Authentication (correo y contraseña)
public/scripts/index.js    lectura de los valores en Realtime Database
database.rules.json        reglas de la base de datos
firebase.json, .firebaserc configuración de Firebase Hosting
esp8266_sourceode/firebaseOauth/firebaseOauth.ino   firmware del microcontrolador
```

## Usarlo con tu propio proyecto de Firebase

1. Crea un proyecto en Firebase con Authentication (correo y contraseña), Realtime Database y Hosting.
2. Sustituye el objeto `firebaseConfig` de `public/index.html` y el proyecto de `.firebaserc` por los tuyos.
3. Ajusta `database.rules.json`: el archivo del repositorio niega toda lectura y escritura, así que la página no mostrará datos hasta que permitas leer al usuario autenticado.
4. Publica:

```bash
npm install -g firebase-tools
firebase login
firebase deploy
```

## Firmware

Abre `firebaseOauth.ino` en el IDE de Arduino, instala las bibliotecas `Firebase ESP Client` y `DHT sensor library`, y completa las constantes que vienen vacías: `WIFI_SSID`, `WIFI_PASSWORD`, `API_KEY`, `USER_EMAIL`, `USER_PASSWORD` y `DATABASE_URL`. El DHT11 va en el pin 12.

No subas el archivo con esos valores rellenados a un repositorio.
