# Social Network Web

Aplicacion web de red social construida con Angular 5. Consume la API REST de [social-network-api](https://github.com/mcmauriciodev/social-network-api) y ofrece las principales funciones de una comunidad: registro e inicio de sesion, perfiles de usuario, publicaciones, likes, seguimiento de usuarios y mensajes privados.

## Funcionalidades

- Registro, autenticacion y gestion de los datos del usuario.
- Timeline con publicaciones propias y de usuarios seguidos.
- Creacion de publicaciones con texto e imagen.
- Likes y paginacion infinita en el timeline.
- Busqueda y listado paginado de usuarios.
- Perfiles con publicaciones y relaciones de seguimiento.
- Mensajes privados recibidos y enviados.
- Rutas protegidas para usuarios autenticados.

## Tecnologias

- Angular 5 y Angular CLI 1.6.6
- TypeScript 2.5
- RxJS
- Angular Materialize y Bootstrap
- Express para servir la compilacion en produccion

## Requisitos

El proyecto fue configurado originalmente para Node.js 6.11.0 y npm 3.10.10. Para mantener el entorno de la version original se recomienda usar un gestor de versiones de Node.

## Instalacion y desarrollo

Instalar las dependencias:

```bash
npm install
```

Ejecutar la compilacion con Express:

```bash
npm start
```

El servidor Express utiliza el puerto definido por `PORT` o el puerto `8080`. Para iniciar Angular con recarga automatica se puede ejecutar directamente:

```bash
ng serve
```

La aplicacion quedara disponible en `http://localhost:4200/`.

## Compilacion

Generar una compilacion de produccion:

```bash
npm run build
```

Los archivos compilados se guardan en `dist/` y `server.js` los sirve con Express.

## Pruebas

Pruebas unitarias con Karma:

```bash
npm test
```

Pruebas end-to-end con Protractor:

```bash
npm run e2e
```

## Configuracion de la API

La URL base de la API se configura en `src/app/services/global.ts` mediante el objeto `GLOBAL.url`. Por defecto apunta a la instancia desplegada en Heroku.
