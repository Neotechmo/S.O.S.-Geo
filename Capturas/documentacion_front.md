# APLICACIÓN DE SISTEMAS GEO-REFERENCIADOS
## Documentación Técnica del Frontend — S.O.S. Geo

- **Institución:** Universidad La Salle Bajío — Facultad de Ingenierías y Tecnologías
- **Proyecto:** S.O.S. Geo (Frontend en Angular 21 + Leaflet + Leaflet-Geoman)
- **URL de despliegue:** https://sosgeo.neotechmo.top/
- **Alcance:** Arquitectura, comandos de generación de Angular CLI y código fuente completo de la carpeta `frontend/` para replicar el proyecto desde cero.

---

## Tabla de contenido

1. [INTRODUCCIÓN Y OBJETIVO](#1-introducción-y-objetivo)
2. [REQUERIMIENTOS PREVIOS E INICIALIZACIÓN DEL PROYECTO](#2-requerimientos-previos-e-inicialización-del-proyecto)
3. [DESARROLLO](#3-desarrollo)
   - [3.1 Configuración Base y Entornos](#31-configuración-base-y-entornos)
     - [`package.json`](#packagejson)
     - [`angular.json`](#angularjson)
     - [`tsconfig.json`](#tsconfigjson)
     - [`src/index.html` y `src/main.ts`](#srcindexhtml-y-srcmaints)
     - [`src/styles.css`](#srcstylescss)
     - [`src/environments/environment.ts` y `environment.development.ts`](#srcenvironmentsenvironmentts-y-environmentdevelopmentts)
   - [3.2 Núcleo de la Aplicación (`core/`)](#32-núcleo-de-la-aplicación-core)
     - [`notification.service.ts`](#notificationservicets)
     - [`auth.service.ts`](#authservicets)
     - [`auth.guard.ts`](#authguardts)
     - [`auth.interceptor.ts`](#authinterceptorts)
   - [3.3 Componentes y Utilidades Compartidas (`shared/`)](#33-componentes-y-utilidades-compartidas-shared)
     - [`navbar.component.ts`](#navbarcomponentts)
     - [`alert-toast.component.ts`](#alert-toastcomponentts)
     - [`phone.ts`](#phonets)
   - [3.4 Configuración Raíz y Enrutamiento (`app/`)](#34-configuración-raíz-y-enrutamiento-app)
     - [`app.config.ts`](#appconfigts)
     - [`app.routes.ts`](#approutests)
     - [`app.component.ts`](#appcomponentts)
   - [3.5 Módulo de Autenticación (`features/auth/`)](#35-módulo-de-autenticación-featuresauth)
     - [`auth-page.component.ts`](#auth-pagecomponentts)
   - [3.6 Módulo de Directorio (`features/directory/`)](#36-módulo-de-directorio-featuresdirectory)
     - [`directory.service.ts`](#directoryservicets)
     - [`directory-admin-page.component.ts`](#directory-admin-pagecomponentts)
     - [`directory-admin-page.component.html`](#directory-admin-pagecomponenthtml)
     - [`directory-admin-page.component.css`](#directory-admin-pagecomponentcss)
   - [3.7 Módulo de Mapa Interactivo y Zonas (`features/map/`)](#37-módulo-de-mapa-interactivo-y-zonas-featuresmap)
     - [`locations.service.ts`](#locationsservicets)
     - [`zones.service.ts`](#zonesservicets)
     - [`zone-draw-vertices.ts`](#zone-draw-verticests)
     - [`location-filter-bar.component.ts`](#location-filter-barcomponentts)
     - [`location-popup.component.ts`](#location-popupcomponentts)
     - [`zone-popup.component.ts`](#zone-popupcomponentts)
     - [`locations-realtime-table.component.ts`](#locations-realtime-tablecomponentts)
     - [`map-dashboard-page.component.ts`](#map-dashboard-pagecomponentts)
   - [3.8 Módulo de Solicitudes de Servicio (`features/requests/`)](#38-módulo-de-solicitudes-de-servicio-featuresrequests)
     - [`requests.service.ts`](#requestsservicets)
     - [`requests-admin-page.component.ts`](#requests-admin-pagecomponentts)
     - [`requests-admin-page.component.html`](#requests-admin-pagecomponenthtml)
     - [`requests-admin-page.component.css`](#requests-admin-pagecomponentcss)
   - [3.9 Componente Auxiliar (`features/pending-page.component.ts`)](#39-componente-auxiliar-featurespending-pagecomponentts)
4. [EJECUCIÓN DEL PROYECTO](#4-ejecución-del-proyecto)
5. [RESULTADOS](#5-resultados)
6. [CONCLUSIONES](#6-conclusiones)

---

## 1. INTRODUCCIÓN Y OBJETIVO

En esta documentación detallamos la construcción completa del **frontend** de **S.O.S. Geo**, una aplicación web georreferenciada orientada a la gestión de puntos de atención, zonas poligonales de cobertura, directorio de categorías y profesionales, así como el seguimiento de solicitudes de servicio.

El cliente web está desarrollado con **Angular 21** bajo una arquitectura moderna basada en **componentes standalone**, **Signals** para el manejo reactivo del estado, **detección de cambios zoneless** (`provideZonelessChangeDetection`) y carga perezosa (*lazy loading*) por ruta. Para la capa cartográfica integramos **Leaflet** junto con **Leaflet-Geoman**, permitiendo renderizar marcadores coloreados dinámicamente por categoría, capturar nuevas ubicaciones con un clic, reubicar puntos existentes, trazar y editar polígonos GeoJSON de cobertura y calcular en tiempo real los servicios más cercanos a la ubicación GPS del dispositivo.

El objetivo de este documento es servir como una guía paso a paso totalmente reproducible: cada módulo incluye el comando de **Angular CLI** necesario para generarlo, el código fuente dividido en bloques lógicos y la explicación técnica detallada de cómo opera cada bloque y cómo se integra con el resto del sistema.

---

## 2. REQUERIMIENTOS PREVIOS E INICIALIZACIÓN DEL PROYECTO

Antes de comenzar a replicar el proyecto frontend, debemos asegurarnos de contar con las siguientes herramientas instaladas en nuestro entorno de desarrollo:

- **Node.js (v20 LTS o superior)** y **npm**: necesarios para ejecutar Angular CLI, instalar dependencias y compilar el proyecto.
- **Angular CLI v21**: instalado de forma global o invocado mediante `npx`.
- **Editor de código**: Visual Studio Code con la extensión *Angular Language Service*.
- **Backend en ejecución**: el servidor API de S.O.S. Geo escuchando en `http://localhost:3000/api` (para desarrollo local) o servido detrás de un proxy en `/api` (para producción).

### Instalación de Angular CLI y creación del proyecto

Primero instalamos la herramienta de línea de comandos de Angular de forma global (si aún no la tenemos) y creamos la carpeta del proyecto `frontend`:

```bash
npm install -g @angular/cli@21
ng new frontend --name sos-geo --routing --style=css --skip-tests --zoneless
cd frontend
```

Con el comando `ng new` generamos la estructura inicial de Angular 21 con enrutamiento, hojas de estilo CSS estándar, sin archivos `.spec.ts` y configurado para modo *zoneless*.

### Instalación de librerías externas

A continuación instalamos las librerías específicas del proyecto: **Leaflet** para el mapa interactivo, **Leaflet-Geoman** para el dibujo y edición de polígonos de zonas, **libphonenumber-js** para el manejo y validación de códigos de marcación telefónica internacionales, y los tipos TypeScript de Leaflet:

```bash
npm install leaflet @geoman-io/leaflet-geoman-free@2.20.8 libphonenumber-js
npm install -D @types/leaflet
```

### Estructura de carpetas del proyecto `frontend/`

Al finalizar todos los pasos descritos en este documento, la carpeta `frontend/` tendrá la siguiente organización modular:

```text
frontend/
├── angular.json
├── package.json
├── tsconfig.json
└── src/
    ├── index.html
    ├── main.ts
    ├── styles.css
    ├── environments/
    │   ├── environment.development.ts
    │   └── environment.ts
    └── app/
        ├── app.component.ts
        ├── app.config.ts
        ├── app.routes.ts
        ├── core/
        │   ├── guards/
        │   │   └── auth.guard.ts
        │   ├── interceptors/
        │   │   └── auth.interceptor.ts
        │   └── services/
        │       ├── auth.service.ts
        │       └── notification.service.ts
        ├── shared/
        │   ├── components/
        │   │   ├── alert-toast/
        │   │   │   └── alert-toast.component.ts
        │   │   └── navbar/
        │   │       └── navbar.component.ts
        │   └── forms/
        │       └── phone.ts
        └── features/
            ├── pending-page.component.ts
            ├── auth/
            │   └── auth-page.component.ts
            ├── directory/
            │   ├── directory.service.ts
            │   ├── directory-admin-page.component.ts
            │   ├── directory-admin-page.component.html
            │   └── directory-admin-page.component.css
            ├── map/
            │   ├── locations.service.ts
            │   ├── zones.service.ts
            │   ├── zone-draw-vertices.ts
            │   ├── location-filter-bar.component.ts
            │   ├── location-popup.component.ts
            │   ├── zone-popup.component.ts
            │   ├── locations-realtime-table.component.ts
            │   └── map-dashboard-page.component.ts
            └── requests/
                ├── requests.service.ts
                ├── requests-admin-page.component.ts
                ├── requests-admin-page.component.html
                └── requests-admin-page.component.css
```

---

## 3. DESARROLLO

### 3.1 Configuración Base y Entornos

En esta primera etapa revisamos y ajustamos los archivos de configuración raíz del espacio de trabajo de Angular, las hojas de estilo globales y las variables de entorno para desarrollo y producción.

#### `package.json`

```json
{
  "name": "sos-geo-frontend",
  "version": "0.1.0",
  "private": true,
  "scripts": { "start": "ng serve", "build": "ng build" },
  "dependencies": {
    "@angular/common": "^21.0.0",
    "@angular/compiler": "^21.0.0",
    "@angular/core": "^21.0.0",
    "@angular/forms": "^21.0.0",
    "@angular/platform-browser": "^21.0.0",
    "@angular/router": "^21.0.0",
    "@geoman-io/leaflet-geoman-free": "2.20.8",
    "leaflet": "^1.9.4",
    "libphonenumber-js": "^1.13.17",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  },
  "devDependencies": {
    "@angular/build": "^21.0.0",
    "@angular/cli": "^21.0.0",
    "@angular/compiler-cli": "^21.0.0",
    "@types/leaflet": "^1.9.22",
    "typescript": "~5.9.0"
  }
}
```

El archivo `package.json` declara el nombre del paquete, los scripts principales (`start` para levantar el servidor de desarrollo y `build` para compilar la aplicación) y las dependencias exactas. Destacan los paquetes base de Angular 21, `rxjs` para flujos asíncronos HTTP, `leaflet` junto con `@geoman-io/leaflet-geoman-free` para el mapa interactivo y dibujo de polígonos, y `libphonenumber-js` para el manejo de ladas internacionales.

#### `angular.json`

Primero definimos la estructura raíz del espacio de trabajo y las opciones base de compilación del proyecto `sos-geo`:

```json
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "projects": {
    "sos-geo": {
      "projectType": "application",
      "root": "",
      "sourceRoot": "src",
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "browser": "src/main.ts",
            "index": "src/index.html",
            "tsConfig": "tsconfig.json",
            "styles": ["src/styles.css"],
            "outputPath": "dist/sos-geo"
          },
```

Aquí le indicamos a Angular CLI que utilice el builder moderno `@angular/build:application`, tomando `src/main.ts` como punto de entrada, `src/styles.css` como hoja de estilos global y generando la salida en `dist/sos-geo`.

Enseguida agregamos la configuración `development` con reemplazo de entornos y el target `serve`:

```json
          "configurations": {
            "development": {
              "optimization": false,
              "sourceMap": true,
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.development.ts"
                }
              ]
            }
          }
        },
        "serve": {
          "builder": "@angular/build:dev-server",
          "options": { "buildTarget": "sos-geo:build:development" }
        }
      }
    }
  },
  "cli": {
    "analytics": "be1048a9-9481-4466-9cf5-48a9a0a899f3"
  }
}
```

La sección `fileReplacements` es clave: al ejecutar `ng serve`, Angular sustituye automáticamente `environment.ts` (`/api`) por `environment.development.ts` (`http://localhost:3000/api` y cuenta demo).

#### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "preserve",
    "strict": true,
    "experimentalDecorators": true,
    "skipLibCheck": true
  },
  "angularCompilerOptions": { "strictTemplates": true },
  "files": ["src/main.ts"]
}
```

Activamos el modo estricto tanto en TypeScript (`strict: true`) como en las plantillas de Angular (`strictTemplates: true`). Esto nos permite detectar errores de tipado en las expresiones HTML y en los servicios durante la compilación antes de llegar al navegador.

#### `src/index.html` y `src/main.ts`

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>S.O.S. Geo</title>
    <base href="/">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body><app-root></app-root></body>
</html>
```

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig).catch(console.error);
```

El archivo `src/index.html` establece el idioma español (`lang="es"`), la ruta base `/` para el enrutador SPA y el punto de montaje `<app-root></app-root>`. Por su parte, `src/main.ts` arranca la aplicación de forma *standalone* invocando `bootstrapApplication` con nuestro componente raíz `AppComponent` y la configuración global `appConfig`.

#### `src/styles.css`

Primero importamos las hojas de estilo de Leaflet y Leaflet-Geoman, y declaramos las variables CSS del tema oscuro de la aplicación:

```css
@import 'leaflet/dist/leaflet.css';
@import '@geoman-io/leaflet-geoman-free/dist/leaflet-geoman.css';

:root {
  color-scheme: dark;
  --brand: #6366f1;
  --navigation: #3b82f6;
  --status: #10b981;
  --alert: #f97316;
  --background: #0f172a;
  --surface: #1e293b;
  --text: #f8fafc;
  --border: #475569;
  --input-border: #64748b;
}
```

Al importar los CSS de Leaflet y Geoman al inicio del archivo global, aseguramos que los mosaicos del mapa, controles de zoom, popups y herramientas de dibujo se rendericen correctamente. Las variables dentro de `:root` centralizan la paleta de colores (fondo oscuro `#0f172a`, superficies `#1e293b`, color de marca `#6366f1`, alertas `#f97316` y estados `#10b981`).

Enseguida definimos los estilos base de tipografía, botones, accesibilidad de foco y la barra de navegación superior:

```css
* { box-sizing: border-box; }
body { margin: 0; background: var(--background); color: var(--text); font: 1rem/1.5 system-ui, sans-serif; }
button, input { font: inherit; }
button { border: 0; border-radius: .5rem; padding: .55rem .85rem; background: color-mix(in srgb, var(--brand) 84%, var(--background)); color: var(--text); cursor: pointer; }
button:disabled { opacity: .6; cursor: default; }
:focus-visible { outline: 3px solid var(--navigation); outline-offset: 3px; }
.navbar { display: flex; flex-wrap: wrap; align-items: center; gap: .75rem 1.5rem; padding: 1rem clamp(1rem, 5vw, 4rem); background: var(--surface); border-bottom: 1px solid var(--border); }
.navbar a { color: inherit; text-decoration: none; }
.navbar .brand { color: color-mix(in srgb, var(--brand) 65%, var(--text)); font-size: 1.25rem; font-weight: 750; }
.navbar nav { display: flex; flex-wrap: wrap; gap: .5rem; }
.navbar nav a { border-radius: .5rem; padding: .4rem .65rem; }
.navbar nav a:hover, .navbar nav .active {
  background: color-mix(in srgb, var(--navigation) 18%, var(--background));
  box-shadow: inset 0 -2px var(--navigation);
}
.navbar .secondary { margin-inline-start: auto; background: var(--background); color: var(--text); border: 1px solid var(--border); }
```

Estas reglas establecen el diseño oscuro general, garantizan un anillo visible de enfoque (`:focus-visible`) para navegación por teclado y estilizan la barra `.navbar` con su enlace activo resaltado.

A continuación agregamos los estilos para los contenedores `.panel`, el formulario de acceso `.auth-panel` y la pila flotante de notificaciones `.toast-stack`:

```css
main { max-width: 72rem; margin: 0 auto; padding: clamp(1rem, 4vw, 3rem); }
.panel { background: var(--surface); border: 1px solid var(--border); border-radius: .9rem; padding: clamp(1rem, 4vw, 2rem); }
.panel h1 { margin-top: 0; }
.auth-panel { max-width: 28rem; margin: 0 auto; }
.auth-panel form { display: grid; gap: .65rem; }
.auth-panel input { width: 100%; background: var(--background); color: var(--text); border: 1px solid var(--input-border); border-radius: .5rem; padding: .55rem .7rem; }
.auth-panel button { margin-top: .65rem; }
.toast-stack { position: fixed; z-index: 10; right: 1rem; bottom: 1rem; display: grid; gap: .5rem; width: min(25rem, calc(100% - 2rem)); max-height: 60vh; overflow: auto; }
.toast { display: flex; justify-content: space-between; align-items: start; gap: .75rem; padding: .65rem .85rem; border: 1px solid var(--status); border-radius: .65rem; background: var(--surface); color: var(--text); }
.toast-error { border-color: var(--alert); }
.toast p { margin: .15rem 0; overflow-wrap: anywhere; }
.toast button { background: transparent; color: inherit; padding: 0 .4rem; }
.auth-panel input[aria-invalid="true"] { border-color: var(--alert); }
.auth-panel small { color: color-mix(in srgb, var(--alert) 80%, var(--text)); }
.auth-panel .auth-switch { margin-top: 1rem; background: var(--background); color: var(--text); border: 1px solid var(--border); }
```

Los contenedores `.panel` unifican el aspecto de formularios y tablas, `.toast-stack` fija las notificaciones en la esquina inferior derecha y `input[aria-invalid="true"]` marca visualmente los errores de validación.

Finalmente, añadimos los estilos personalizados para los marcadores y popups de Leaflet:

```css
.location-marker { display: grid; place-items: center; border-radius: 50%; }
.location-marker::before {
  content: '';
  width: 1.5rem;
  height: 1.5rem;
  background: var(--location-marker-color, var(--brand));
  border: 2px solid var(--text);
  border-radius: 50%;
  box-shadow: 0 1px 5px #0008;
}
.location-marker:hover::before, .location-marker:focus-visible::before {
  box-shadow: 0 0 0 4px color-mix(in srgb, var(--location-marker-color, var(--brand)) 55%, transparent);
}
.location-popup .leaflet-popup-content-wrapper,
.location-popup .leaflet-popup-tip { background: var(--surface); color: var(--text); }
.location-popup .leaflet-popup-content { margin: 1rem; }
.location-popup.leaflet-popup a.leaflet-popup-close-button { color: var(--text); }
```

Con `.location-marker::before` creamos un marcador circular cuyo color se controla dinámicamente desde TypeScript mediante la variable CSS `--location-marker-color` (correspondiente al color de la categoría de cada punto). Además, adaptamos `.location-popup` al tema oscuro para que los popups de Leaflet armonicen con el resto de la interfaz.

#### `src/environments/environment.ts` y `environment.development.ts`

Para generar la carpeta de entornos con Angular CLI ejecutamos:

```bash
ng generate environments
```

Archivo de producción `src/environments/environment.ts`:

```ts
export const environment: {
  apiUrl: string;
  demoAccount?: { email: string; password: string };
} = {
  apiUrl: '/api',
};
```

Archivo de desarrollo `src/environments/environment.development.ts`:

```ts
export const environment = {
  apiUrl: 'http://localhost:3000/api',
  demoAccount: {
    email: 'demo@example.com',
    password: 'DemoSosGeo123!',
  },
};
```

En producción (`environment.ts`) las peticiones apuntan a `/api` en el mismo origen del servidor desplegado. En desarrollo (`environment.development.ts`) apuntan a `http://localhost:3000/api` y habilitan una cuenta local de demostración (`demoAccount`) que permite probar la navegación sin requerir un token del backend.

---

### 3.2 Núcleo de la Aplicación (`core/`)

La carpeta `src/app/core/` agrupa los servicios singleton globales, el guardia de protección de rutas y el interceptor HTTP que inyecta automáticamente el token JWT y centraliza las notificaciones de éxito y error.

#### `notification.service.ts`

Comando de Angular CLI para generar el servicio:

```bash
ng generate service core/services/notification --skip-tests
```

Primero definimos la interfaz `Notification` y el estado interno con `signal` y el mapa de temporizadores:

```ts
import { Injectable, signal } from '@angular/core';

interface Notification {
  id: number;
  type: 'success' | 'error';
  message: string;
}

@Injectable({ providedIn: 'root' })
export class NotificationService {
  private readonly items = signal<Notification[]>([]);
  private readonly timers = new Map<number, ReturnType<typeof setTimeout>>();
  private nextId = 0;
  readonly notifications = this.items.asReadonly();
```

`items` mantiene el arreglo reactivo de notificaciones activas y se expone como solo lectura mediante `notifications`. El `Map` `timers` asocia cada identificador con su temporizador de cierre automático.

Enseguida agregamos los métodos públicos `success`, `error`, `dismiss` y el auxiliar privado `show`:

```ts
  success(message: string): void {
    this.show('success', message);
  }

  error(message: string): void {
    this.show('error', message);
  }

  dismiss(id: number): void {
    clearTimeout(this.timers.get(id));
    this.timers.delete(id);
    this.items.update(items => items.filter(item => item.id !== id));
  }

  private show(type: Notification['type'], message: string): void {
    const id = this.nextId++;
    this.items.update(items => [...items, { id, type, message }]);
    this.timers.set(id, setTimeout(() => this.dismiss(id), 5000));
  }
}
```

Al invocar `success()` o `error()`, `show()` inserta el aviso con un `id` incremental y programa `dismiss(id)` a los 5 segundos. Si el usuario cierra el aviso antes manualmente, `dismiss()` cancela el temporizador con `clearTimeout` y remueve el elemento.

#### `auth.service.ts`

Comando de Angular CLI para generar el servicio:

```bash
ng generate service core/services/auth --skip-tests
```

Primero definimos las constantes de almacenamiento, la interfaz de respuesta y el estado reactivo basado en Signals:

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, computed, inject, signal } from '@angular/core';
import { map, of, throwError } from 'rxjs';
import { environment } from '../../../environments/environment';
import { NotificationService } from './notification.service';

const TOKEN_KEY = 'sos-geo.token';
const DEMO_SESSION_KEY = 'sos-geo.demo-session';

interface AuthResponse {
  token: string;
  message?: string;
}

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly http = inject(HttpClient);
  private readonly notifications = inject(NotificationService);
  private readonly storedToken = signal(localStorage.getItem(TOKEN_KEY));
  private readonly demoSession = signal(
    !!environment.demoAccount && sessionStorage.getItem(DEMO_SESSION_KEY) === 'active',
  );
  readonly token = this.storedToken.asReadonly();
  readonly isAuthenticated = computed(() => !!this.token() || this.demoSession());
```

Al inicializarse, `AuthService` lee el token JWT persistido en `localStorage` bajo la llave `sos-geo.token` y verifica si existe una sesión de prueba activa en `sessionStorage`. La señal derivada `isAuthenticated` (`computed`) se recalcula de forma automática cada vez que cambia el token o la sesión demo, manteniendo sincronizada la barra de navegación y las rutas protegidas.

Enseguida implementamos los métodos públicos `login` y `register`:

```ts
  login(email: string, password: string) {
    const demoAccount = environment.demoAccount;
    if (demoAccount && email.toLowerCase() === demoAccount.email) {
      if (password !== demoAccount.password) {
        const message = 'La contraseña del usuario de prueba es incorrecta.';
        this.notifications.error(message);
        return throwError(() => new Error(message));
      }
      this.logout();
      sessionStorage.setItem(DEMO_SESSION_KEY, 'active');
      this.demoSession.set(true);
      this.notifications.success('Sesión de prueba iniciada.');
      return of(undefined);
    }

    return this.authenticate('login', { email, password });
  }

  register(name: string, email: string, password: string) {
    return this.authenticate('register', { name, email, password });
  }
```

El método `login()` comprueba primero si las credenciales corresponden a la cuenta de demostración local (disponible solo en desarrollo). Si no es la cuenta demo, delega la petición al método interno `authenticate()`, al igual que `register()`.

Finalmente agregamos `authenticate` (petición HTTP y persistencia del token) y `logout`:

```ts
  private authenticate(
    action: 'login' | 'register',
    payload: { name?: string; email: string; password: string },
  ) {
    return this.http.post<AuthResponse>(`${environment.apiUrl}/auth/${action}`, payload).pipe(
      map(({ token, message }) => {
        if (!token?.trim()) {
          const error = 'El servidor no devolvió un token de sesión.';
          this.notifications.error(error);
          throw new Error(error);
        }
        this.logout();
        localStorage.setItem(TOKEN_KEY, token);
        this.storedToken.set(token);
        this.notifications.success(message?.trim()
          || (action === 'register' ? 'Cuenta creada.' : 'Sesión iniciada.'));
      }),
    );
  }

  logout(): void {
    localStorage.removeItem(TOKEN_KEY);
    sessionStorage.removeItem(DEMO_SESSION_KEY);
    this.storedToken.set(null);
    this.demoSession.set(false);
  }
}
```

`authenticate()` envía un `POST` a `/api/auth/login` o `/api/auth/register`, valida que la respuesta incluya un token válido, guarda el JWT en `localStorage` y actualiza la señal `storedToken`. `logout()` limpia ambos almacenamientos y restablece el estado de sesión.

#### `auth.guard.ts`

Comando de Angular CLI para generar el guardia funcional:

```bash
ng generate guard core/guards/auth --functional --skip-tests
```

```ts
import { inject } from '@angular/core';
import { CanActivateChildFn, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

export const authGuard: CanActivateChildFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isAuthenticated() ? true : router.createUrlTree(['/auth']);
};
```

`authGuard` implementa `CanActivateChildFn` para proteger de una sola vez todas las rutas hijas privadas (`/map`, `/directory`, `/requests`). Si `auth.isAuthenticated()` es verdadero permite el paso; en caso contrario retorna un `UrlTree` hacia `/auth`, forzando la redirección a la pantalla de inicio de sesión.

#### `auth.interceptor.ts`

Comando de Angular CLI para generar el interceptor funcional:

```bash
ng generate interceptor core/interceptors/auth --functional --skip-tests
```

Primero filtramos las peticiones dirigidas a nuestra API e inyectamos la cabecera `Authorization`:

```ts
import { HttpErrorResponse, HttpInterceptorFn, HttpResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { tap } from 'rxjs';
import { environment } from '../../../environments/environment';
import { AuthService } from '../services/auth.service';
import { NotificationService } from '../services/notification.service';

export const authInterceptor: HttpInterceptorFn = (request, next) => {
  const url = new URL(request.url, document.baseURI);
  const api = new URL(environment.apiUrl, document.baseURI);
  const apiPath = api.pathname.replace(/\/$/, '');

  if (url.origin !== api.origin || (url.pathname !== apiPath && !url.pathname.startsWith(apiPath + '/'))) {
    return next(request);
  }

  const auth = inject(AuthService);
  const notifications = inject(NotificationService);
  const router = inject(Router);
  const isPublicAuth = url.pathname === apiPath + '/auth/login' || url.pathname === apiPath + '/auth/register';
  const token = isPublicAuth ? null : auth.token();
  const authorized = token
    ? request.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : request;
```

Este bloque compara el origen y el prefijo de ruta de la solicitud saliente contra `environment.apiUrl`. Si la petición va a un dominio externo (por ejemplo, mosaicos de OpenStreetMap), se deja pasar intacta sin adjuntar credenciales. Para las rutas privadas de nuestra API, se clona la petición agregando el encabezado `Authorization: Bearer <token>`.

A continuación interceptamos las respuestas y los errores HTTP de forma centralizada:

```ts
  return next(authorized).pipe(
    tap({
      next: event => {
        if (!(event instanceof HttpResponse) || isPublicAuth || ['GET', 'HEAD', 'OPTIONS'].includes(request.method)) return;
        const body: unknown = event.body;
        if (body && typeof body === 'object' && 'message' in body) {
          const { message } = body;
          if (typeof message === 'string' && message.trim()) notifications.success(message);
        }
      },
      error: (response: HttpErrorResponse) => {
        const message = response.error?.error?.message ?? response.error?.message;
        notifications.error(typeof message === 'string' && message.trim()
          ? message
          : response.status === 0
            ? 'No se pudo conectar con el servidor.'
            : 'No se pudo completar la solicitud.');

        if (response.status === 401 && token && token === auth.token()) {
          auth.logout();
          void router.navigateByUrl('/auth', { replaceUrl: true });
        }
      },
    }),
  );
};
```

Con el operador `tap` logramos dos automatizaciones muy útiles:
1. **Notificaciones de éxito automáticas:** en toda operación de escritura (`POST`, `PATCH`, `DELETE`) que devuelva una propiedad `message` en el JSON de respuesta, se publica automáticamente un *toast* verde sin tener que repetir esa lógica en cada componente.
2. **Manejo global de errores y expiración de sesión:** cualquier error HTTP muestra el mensaje exacto retornado por la API (o un mensaje de red si `status === 0`). Además, si el servidor responde `401 Unauthorized` para el token vigente, se cierra la sesión y se redirige al usuario a `/auth`.

---

### 3.3 Componentes y Utilidades Compartidas (`shared/`)

En `src/app/shared/` agrupamos elementos reutilizables que no pertenecen a una sola pantalla: la barra de navegación superior, el componente de notificaciones flotantes y las utilidades para formatear y validar teléfonos internacionales.

#### `navbar.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component shared/components/navbar/navbar --inline-template --inline-style --flat --skip-tests
```

Definimos el decorador `@Component` y la plantilla condicional de navegación:

```ts
import { Component, inject } from '@angular/core';
import { Router, RouterLink, RouterLinkActive } from '@angular/router';
import { AuthService } from '../../../core/services/auth.service';

@Component({
  selector: 'app-navbar',
  imports: [RouterLink, RouterLinkActive],
  template: `
    <header class="navbar">
      <a class="brand" [routerLink]="auth.isAuthenticated() ? '/map' : '/auth'">S.O.S. Geo</a>
      @if (auth.isAuthenticated()) {
        <nav aria-label="Navegación principal">
          <a routerLink="/map" routerLinkActive="active" ariaCurrentWhenActive="page">Mapa</a>
          <a routerLink="/directory" routerLinkActive="active" ariaCurrentWhenActive="page">Directorio</a>
          <a routerLink="/requests" routerLinkActive="active" ariaCurrentWhenActive="page">Solicitudes</a>
        </nav>
        <button type="button" class="secondary" (click)="logout()">Cerrar sesión</button>
      }
    </header>
  `,
})
```

La plantilla muestra los enlaces (**Mapa**, **Directorio**, **Solicitudes**) y el botón **Cerrar sesión** únicamente cuando `auth.isAuthenticated()` es verdadero. `routerLinkActive="active"` resalta la pestaña activa y `ariaCurrentWhenActive="page"` mejora la accesibilidad.

En la clase inyectamos `AuthService` y `Router` para gestionar el cierre de sesión:

```ts
export class NavbarComponent {
  protected readonly auth = inject(AuthService);
  private readonly router = inject(Router);

  protected logout(): void {
    this.auth.logout();
    void this.router.navigateByUrl('/auth', { replaceUrl: true });
  }
}
```

Al pulsar **Cerrar sesión**, `logout()` limpia el token almacenado y reemplaza la ruta actual por `/auth` para evitar regresar a vistas protegidas con el botón atrás.

#### `alert-toast.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component shared/components/alert-toast/alert-toast --inline-template --inline-style --flat --skip-tests
```

```ts
import { Component, inject } from '@angular/core';
import { NotificationService } from '../../../core/services/notification.service';

@Component({
  selector: 'app-alert-toast',
  template: `
    <section class="toast-stack" aria-label="Notificaciones">
      @for (toast of service.notifications(); track toast.id) {
        <div class="toast" [class.toast-error]="toast.type === 'error'">
          <p [attr.role]="toast.type === 'error' ? 'alert' : 'status'">
            {{ toast.message }}
          </p>
          <button type="button" aria-label="Cerrar notificación" (click)="service.dismiss(toast.id)">×</button>
        </div>
      }
    </section>
  `,
})
export class AlertToastComponent {
  protected readonly service = inject(NotificationService);
}
```

Este componente se suscribe de manera reactiva a `service.notifications()` y recorre cada aviso con el bloque `@for (...; track toast.id)`. Asigna dinámicamente la clase `.toast-error` y el rol ARIA `alert` cuando es un error (o `status` para mensajes informativos), además de incluir un botón `×` para cerrar el aviso manualmente.

#### `phone.ts`

Este archivo es una utilidad pura de TypeScript que creamos en `src/app/shared/forms/phone.ts` para reutilizar el catálogo de ladas internacionales y la validación telefónica tanto en **Directorio (Profesionales)** como en **Solicitudes de servicio**:

```bash
mkdir -p src/app/shared/forms
touch src/app/shared/forms/phone.ts
```

Primero construimos el catálogo ordenado de ladas internacionales (`countryDialCodes`) y la función `getDialPrefix`:

```ts
import { AbstractControl, FormControl } from '@angular/forms';
import { getCountries, getCountryCallingCode, parsePhoneNumberFromString } from 'libphonenumber-js/min';

const regionNames = new Intl.DisplayNames('es', { type: 'region' });
export const countryDialCodes = getCountries().map(country => ({
  country,
  name: regionNames.of(country) ?? country,
  dialCode: `+${getCountryCallingCode(country)}`,
})).sort((left, right) => left.name.localeCompare(right.name, 'es'));

const dialCodeByCountry = new Map<string, string>(
  countryDialCodes.map(({ country, dialCode }) => [country, dialCode]),
);

export function getDialPrefix(country: string): string {
  return dialCodeByCountry.get(country) ?? (country === '+' ? '+' : '');
}
```

Usando `Intl.DisplayNames` en español y `libphonenumber-js`, obtenemos todos los países ordenados alfabéticamente con su prefijo (`+52`, `+1`, etc.) y un mapa de consulta rápida para reconstruir el prefijo telefónico.

A continuación definimos `splitPhone`, `validatePhoneLength` y `keepPhoneDigits`:

```ts
export function splitPhone(value: string) {
  const number = value.trim().replace(/[^0-9+]/g, '');
  const parsedCountry = number.startsWith('+') ? parsePhoneNumberFromString(number)?.country : undefined;
  const matchingCountry = parsedCountry
    ?? countryDialCodes.find(({ dialCode }) => number.startsWith(dialCode))?.country;
  const phoneCountry = matchingCountry ?? (number.startsWith('+') ? '+' : '');
  return {
    phoneCountry,
    phone: number.slice(getDialPrefix(phoneCountry).length).replace(/[^0-9]/g, ''),
    legacyDialCode: matchingCountry ? null : phoneCountry,
  };
}

export function validatePhoneLength(form: AbstractControl) {
  const { phoneCountry, phone } = form.getRawValue();
  const length = getDialPrefix(phoneCountry).length + phone.length;
  return length >= 10 && length <= 15 ? null : { phoneLength: true };
}

export function keepPhoneDigits(event: Event, control: FormControl<string>): void {
  const input = event.target as HTMLInputElement;
  const digits = input.value.replace(/[^0-9]/g, '');
  if (input.value !== digits) {
    input.value = digits;
    control.setValue(digits);
  }
}
```

- `splitPhone(value)` separa un número almacenado (como `+524771234567`) en país (`MX`) y dígitos locales (`4771234567`) al editar registros existentes.
- `validatePhoneLength(form)` valida a nivel de `FormGroup` que la longitud total del número (prefijo + dígitos) esté entre 10 y 15 caracteres.
- `keepPhoneDigits(event, control)` limpia en tiempo real cualquier carácter que no sea dígito mientras el usuario escribe.

---

### 3.4 Configuración Raíz y Enrutamiento (`app/`)

#### `app.config.ts`

```ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { ApplicationConfig, provideZonelessChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';
import { authInterceptor } from './core/interceptors/auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

En `app.config.ts` registramos los tres proveedores globales de la aplicación:
1. `provideZonelessChangeDetection()`: activa el motor de detección de cambios sin `zone.js`, apoyándose en Signals para un rendimiento superior.
2. `provideRouter(routes)`: conecta la tabla de rutas del proyecto.
3. `provideHttpClient(withInterceptors([authInterceptor]))`: habilita `HttpClient` con nuestro interceptor de autenticación y notificaciones.

#### `app.routes.ts`

Primero configuramos la ruta pública `/auth` y abrimos el grupo de rutas privadas protegido con `authGuard`:

```ts
import { Routes } from '@angular/router';
import { authGuard } from './core/guards/auth.guard';

export const routes: Routes = [
  {
    path: 'auth',
    title: 'Acceso | S.O.S. Geo',
    loadComponent: () => import('./features/auth/auth-page.component').then(m => m.AuthPageComponent),
  },
  {
    path: '',
    canActivateChild: [authGuard],
    children: [
      { path: '', pathMatch: 'full', redirectTo: 'map' },
```

Cada pantalla se carga de forma perezosa mediante `loadComponent`. Al aplicar `canActivateChild: [authGuard]` sobre el bloque padre, todas las rutas hijas quedan protegidas en una sola declaración.

Dentro de `children` declaramos las tres pantallas operativas (`/map`, `/directory`, `/requests`) y el comodín `**`:

```ts
      {
        path: 'map',
        title: 'Mapa | S.O.S. Geo',
        loadComponent: () => import('./features/map/map-dashboard-page.component').then(m => m.MapDashboardPageComponent),
      },
      {
        path: 'directory',
        title: 'Directorio | S.O.S. Geo',
        loadComponent: () => import('./features/directory/directory-admin-page.component').then(m => m.DirectoryAdminPageComponent),
      },
      {
        path: 'requests',
        title: 'Solicitudes | S.O.S. Geo',
        loadComponent: () => import('./features/requests/requests-admin-page.component').then(m => m.RequestsAdminPageComponent),
      },
    ],
  },
  { path: '**', redirectTo: 'map' },
];
```

Cada ruta define su título de pestaña (`title`) y redirige cualquier dirección desconocida (`**`) hacia `/map` (que a su vez redirige a `/auth` si no existe sesión).

#### `app.component.ts`

```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { AlertToastComponent } from './shared/components/alert-toast/alert-toast.component';
import { NavbarComponent } from './shared/components/navbar/navbar.component';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, NavbarComponent, AlertToastComponent],
  template: `
    <app-navbar />
    <app-alert-toast />
    <main><router-outlet /></main>
  `,
})
export class AppComponent {}
```

`AppComponent` actúa como contenedor principal: mantiene siempre montados la barra de navegación (`<app-navbar />`) y la pila de notificaciones (`<app-alert-toast />`), mientras que `<router-outlet />` dentro de `<main>` intercambia la vista correspondiente a la ruta activa.

---

### 3.5 Módulo de Autenticación (`features/auth/`)

#### `auth-page.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/auth/auth-page --inline-template --inline-style --flat --skip-tests
```

Primero declaramos las importaciones, el decorador `@Component` y la parte inicial del formulario (campo de nombre condicional y correo electrónico):

```ts
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AbstractControl, FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { finalize } from 'rxjs';
import { AuthService } from '../../core/services/auth.service';

@Component({
  imports: [ReactiveFormsModule],
  template: `
    <section class="panel auth-panel">
      <h1>{{ registering() ? 'Crear cuenta' : 'Iniciar sesión' }}</h1>
      <form [formGroup]="form" (ngSubmit)="submit()">
        @if (registering()) {
          <label for="name">Nombre</label>
          <input id="name" type="text" formControlName="name" autocomplete="name" required
            [attr.aria-invalid]="nameInvalid" [attr.aria-describedby]="nameInvalid ? 'name-error' : null">
          @if (nameInvalid) {
            <small id="name-error" role="alert">Escribe un nombre de 3 a 80 caracteres.</small>
          }
        }
        <label for="email">Correo electrónico</label>
        <input id="email" type="email" formControlName="email" autocomplete="username" required
          [attr.aria-invalid]="emailInvalid" [attr.aria-describedby]="emailInvalid ? 'email-error' : null">
        @if (emailInvalid) {
          <small id="email-error" role="alert">Escribe un correo electrónico válido.</small>
        }
```

El bloque `@if (registering())` renderiza el campo de nombre únicamente en modo registro. Cada entrada vincula `aria-invalid` y `aria-describedby` para anunciar mensajes de error accesibles.

Enseguida cerramos la plantilla con el campo de contraseña, el botón de envío y el interruptor entre **Iniciar sesión** y **Crear cuenta**:

```html
        <label for="password">Contraseña</label>
        <input id="password" type="password" formControlName="password" required
          [attr.autocomplete]="registering() ? 'new-password' : 'current-password'"
          [attr.aria-invalid]="passwordInvalid" [attr.aria-describedby]="passwordInvalid ? 'password-error' : null">
        @if (passwordInvalid) {
          <small id="password-error" role="alert">
            {{ registering() ? 'Usa al menos 8 caracteres.' : 'Escribe tu contraseña.' }}
          </small>
        }
        <button type="submit" [disabled]="pending()">
          @if (registering()) {
            {{ pending() ? 'Creando cuenta…' : 'Crear cuenta' }}
          } @else {
            {{ pending() ? 'Iniciando sesión…' : 'Iniciar sesión' }}
          }
        </button>
      </form>
      <button class="auth-switch" type="button" [disabled]="pending()" (click)="toggleMode()">
        {{ registering() ? 'Ya tengo cuenta · Iniciar sesión' : '¿No tienes cuenta? Crear cuenta' }}
      </button>
    </section>
  `,
})
```

El botón principal cambia su etiqueta mientras `pending()` es verdadero para evitar envíos duplicados, y `.auth-switch` alterna entre ambos modos.

En la clase `AuthPageComponent` declaramos primero las dependencias, señales, el `FormGroup` y los getters de validación:

```ts
export class AuthPageComponent {
  private readonly auth = inject(AuthService);
  private readonly router = inject(Router);
  private readonly destroyRef = inject(DestroyRef);
  protected readonly registering = signal(false);
  protected readonly pending = signal(false);
  protected readonly form = inject(FormBuilder).nonNullable.group({
    name: [{ value: '', disabled: true }, (control: AbstractControl<string>) => {
      const length = control.value.trim().length;
      return length >= 3 && length <= 80 ? null : { nameLength: true };
    }],
    email: ['', [Validators.required, Validators.pattern(/^\s*[^\s@]+@[^\s@]+\.[^\s@]+\s*$/)]],
    password: ['', Validators.required],
  });

  protected get nameInvalid(): boolean {
    const { name } = this.form.controls;
    return name.touched && name.invalid;
  }

  protected get emailInvalid(): boolean {
    const { email } = this.form.controls;
    return email.touched && email.invalid;
  }
```

El control `name` inicia deshabilitado (`disabled: true`) para que no bloquee el inicio de sesión; los getters `nameInvalid`, `emailInvalid` y `passwordInvalid` muestran los mensajes únicamente cuando el usuario ha interactuado con el campo o intentado enviar el formulario.

A continuación implementamos `passwordInvalid` y el cambio de modo `toggleMode()`:

```ts
  protected get passwordInvalid(): boolean {
    const { password } = this.form.controls;
    return password.touched && password.invalid;
  }

  protected toggleMode(): void {
    this.registering.update(value => !value);
    const { name, email, password } = this.form.controls;
    this.form.reset({ email: email.value });
    if (this.registering()) {
      name.enable();
      password.setValidators([Validators.required, Validators.minLength(8)]);
    } else {
      name.disable();
      password.setValidators(Validators.required);
    }
    password.updateValueAndValidity();
  }
```

`toggleMode()` habilita o deshabilita el campo `name` y ajusta la regla `minLength(8)` en la contraseña conservando el correo escrito.

Por último definimos `submit()` para validar y enviar el formulario a `AuthService`:

```ts
  protected submit(): void {
    if (this.pending()) return;
    this.form.markAllAsTouched();
    if (this.form.invalid) return;

    const { name, email, password } = this.form.getRawValue();
    this.pending.set(true);
    const request = this.registering()
      ? this.auth.register(name.trim(), email.trim(), password)
      : this.auth.login(email.trim(), password);

    request.pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.pending.set(false)),
    ).subscribe({
      next: () => void this.router.navigateByUrl('/map', { replaceUrl: true }),
      // El interceptor y el servicio publican el error en las notificaciones.
      error: () => {},
    });
  }
}
```

`submit()` valida todos los controles, bloquea reenvíos con `pending()`, ejecuta `register()` o `login()` y redirige a `/map` al completarse con éxito.

---

### 3.6 Módulo de Directorio (`features/directory/`)

El módulo de Directorio permite administrar dos catálogos esenciales del sistema: **Categorías** (con nombre, descripción, color e icono SVG) y **Profesionales** (con especialidad, teléfono internacional, correo, experiencia, estado, categoría y zona asignada).

#### `directory.service.ts`

Comando de Angular CLI para generar el servicio:

```bash
ng generate service features/directory/directory --skip-tests
```

Primero declaramos los modelos base de **Categorías** y los estados de **Profesionales**:

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { map } from 'rxjs';
import { environment } from '../../../environments/environment';

export interface NamedRecord {
  id: string;
  name: string;
}

export interface CategoryInput {
  name: string;
  description: string;
  color: string;
  icon: string;
  isActive: boolean;
}

export interface Category extends CategoryInput {
  id: string;
}

export const professionalStatuses = {
  disponible: 'Disponible',
  en_servicio: 'En servicio',
  inactivo: 'Inactivo',
};
```

`NamedRecord` es la interfaz ligera reutilizada en selectores y relaciones (`id`, `name`). `CategoryInput` define el cuerpo enviado al servidor al crear o editar una categoría, y `professionalStatuses` mapea las claves del backend a etiquetas legibles en español.

A continuación definimos las interfaces de **Profesionales** y los mapas de tipos genéricos del directorio:

```ts
export interface ProfessionalInput {
  fullName: string;
  specialty: string;
  phone: string;
  email: string;
  experienceYears: number;
  status: keyof typeof professionalStatuses;
  category: string;
  zone: string | null;
}

export interface Professional extends Omit<ProfessionalInput, 'category' | 'zone'> {
  id: string;
  category: NamedRecord | null;
  zone: NamedRecord | null;
}

interface DirectoryRecords {
  categories: Category;
  professionals: Professional;
  zones: NamedRecord;
}

interface DirectoryInputs {
  categories: CategoryInput;
  professionals: ProfessionalInput;
}
```

Al separar `ProfessionalInput` (donde `category` y `zone` son IDs de texto) de `Professional` (donde llegan poblados como objetos `NamedRecord`), TypeScript valida con precisión tanto los envíos de formularios como la lectura en tablas.

Finalmente implementamos la clase `DirectoryService` con los tres métodos genéricos `list`, `save` y `delete`:

```ts
interface ApiResponse<T> {
  data: T;
}

@Injectable({ providedIn: 'root' })
export class DirectoryService {
  private readonly http = inject(HttpClient);

  list<K extends keyof DirectoryRecords>(resource: K) {
    return this.http.get<ApiResponse<DirectoryRecords[K][]>>(`${environment.apiUrl}/${resource}`).pipe(
      map(response => response.data),
    );
  }

  save<K extends keyof DirectoryInputs>(resource: K, id: string | null, data: DirectoryInputs[K]) {
    const url = `${environment.apiUrl}/${resource}`;
    const request = id
      ? this.http.patch<ApiResponse<DirectoryRecords[K]>>(`${url}/${id}`, data)
      : this.http.post<ApiResponse<DirectoryRecords[K]>>(url, data);
    return request.pipe(map(response => response.data));
  }

  delete(resource: keyof DirectoryInputs, id: string) {
    return this.http.delete(`${environment.apiUrl}/${resource}/${id}`);
  }
}
```

Con genéricos (`K extends keyof DirectoryRecords`), un único servicio cubre `categories`, `professionals` y la consulta de `zones`. En `save()`, si se recibe un `id` ejecuta `PATCH`; si es `null`, ejecuta `POST`.

#### `directory-admin-page.component.ts`

Comando de Angular CLI para generar el componente (con plantilla y estilos en archivos separados):

```bash
ng generate component features/directory/directory-admin-page --flat --skip-tests
```

Primero definimos las importaciones y el catálogo de iconos SVG vectoriales para categorías:

```ts
import { HttpErrorResponse } from '@angular/common/http';
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AbstractControl, FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Observable, finalize, forkJoin } from 'rxjs';
import { countryDialCodes, getDialPrefix, keepPhoneDigits, splitPhone, validatePhoneLength } from '../../shared/forms/phone';
import { Category, DirectoryService, NamedRecord, Professional, professionalStatuses } from './directory.service';

const categoryIcons = new Map([
  ['car', { label: 'Automóvil', path: 'M5 17h14a2 2 0 0 0 2-2v-3l-2-2-2-5H7l-2 5-2 2v3a2 2 0 0 0 2 2Zm0 0v2m14-2v2M5 10h14M7 14h1m8 0h1' }],
  ['droplet', { label: 'Gota', path: 'M12 2C9 6 5 10 5 14a7 7 0 0 0 14 0c0-4-4-8-7-12Z' }],
  ['zap', { label: 'Rayo', path: 'm13 2-9 12h7l-1 8 10-12h-7l1-8Z' }],
  ['key', { label: 'Llave', path: 'M15 3a6 6 0 0 0-5.6 8.2L3 17.6V21h4v-3h3v-3h2.5A6 6 0 1 0 15 3Zm2 5h.01' }],
  ['wrench', { label: 'Herramienta', path: 'M21 7a6 6 0 0 1-8 5.7L6 20a2 2 0 0 1-3-3l7.3-7A6 6 0 0 1 17 2l-4 4 1 3 3 1 4-4Z' }],
  ['cpu', { label: 'Computadora', path: 'M4 4h16a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1Zm8 13v4m-4 0h8' }],
]);
```

`categoryIcons` almacena los trazados SVG de los 6 iconos disponibles junto con su etiqueta en español para el selector y los atributos `aria-label`.

A continuación creamos las dos funciones auxiliares `textLength` y `upsert`:

```ts
function textLength(min: number, max: number) {
  return (control: AbstractControl<string>) => {
    const length = control.value.trim().length;
    return length >= min && length <= max ? null : { textLength: true };
  };
}

function upsert<T extends { id: string }>(records: T[], saved: T, name: (record: T) => string): T[] {
  return [...records.filter(record => record.id !== saved.id), saved]
    .sort((left, right) => name(left).localeCompare(name(right), 'es'));
}
```

`textLength(min, max)` valida la longitud de texto ignorando espacios al principio y al final, mientras que `upsert()` actualiza un registro en memoria reordenando alfabéticamente la lista sin necesidad de recargar desde el servidor.

Ahora declaramos el componente y todas las señales reactivas de estado del directorio:

```ts
@Component({
  imports: [ReactiveFormsModule],
  templateUrl: './directory-admin-page.component.html',
  styleUrl: './directory-admin-page.component.css',
})
export class DirectoryAdminPageComponent {
  private readonly api = inject(DirectoryService);
  private readonly destroyRef = inject(DestroyRef);
  private readonly forms = inject(FormBuilder).nonNullable;

  protected readonly section = signal<'categories' | 'professionals'>('categories');
  protected readonly saveError = signal('');
  protected readonly categories = signal<Category[]>([]);
  protected readonly professionals = signal<Professional[]>([]);
  protected readonly zones = signal<NamedRecord[]>([]);
  protected readonly loading = signal(false);
  protected readonly loadFailed = signal(false);
  protected readonly busy = signal(false);
  protected readonly deleteError = signal('');
  protected readonly categoryId = signal<string | null>(null);
  protected readonly professionalId = signal<string | null>(null);
  protected readonly statuses = professionalStatuses;
  protected readonly dialCodes = countryDialCodes;
  protected readonly legacyDialCode = signal<string | null>(null);
  protected readonly icons = categoryIcons;
```

Las señales `section`, `categories`, `professionals` y `zones` controlan la pestaña activa y los catálogos cargados; `categoryId` y `professionalId` determinan si el modal está en modo creación (`null`) o edición.

Enseguida definimos los dos formularios reactivos (`categoryForm` y `professionalForm`):

```ts
  protected readonly categoryForm = this.forms.group({
    name: this.forms.control('', textLength(3, 60)),
    description: this.forms.control('', textLength(10, 200)),
    color: this.forms.control('#6366f1', Validators.pattern(/^#[0-9a-f]{6}$/i)),
    icon: this.forms.control('', textLength(1, 30)),
    isActive: true,
  });

  protected readonly professionalForm = this.forms.group({
    fullName: this.forms.control('', textLength(4, 90)),
    specialty: this.forms.control('', textLength(4, 100)),
    phoneCountry: 'MX',
    phone: ['', [Validators.required, Validators.pattern(/^[0-9]+$/)]],
    email: ['', [Validators.required, Validators.pattern(/^\s*[^\s@]+@[^\s@]+\.[^\s@]+\s*$/)]],
    experienceYears: this.forms.control(0, [
      Validators.required, Validators.min(0), Validators.max(60),
      (control: AbstractControl) => Number.isInteger(control.value) ? null : { integer: true },
    ]),
    status: this.forms.control<Professional['status']>('disponible'),
    category: ['', Validators.required],
    zone: '',
  }, { validators: validatePhoneLength });
```

Ambos formularios aplican validaciones estrictas en cliente (rango hexadecimal de color, años de experiencia enteros entre 0 y 60, y validación compuesta de lada + dígitos con `validatePhoneLength`).

En el constructor y `load()` cargamos los tres catálogos en paralelo mediante `forkJoin`:

```ts
  constructor() {
    this.load();
  }

  protected load(): void {
    this.loading.set(true);
    this.loadFailed.set(false);
    forkJoin({
      categories: this.api.list('categories'),
      professionals: this.api.list('professionals'),
      zones: this.api.list('zones'),
    }).pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.loading.set(false)),
    ).subscribe({
      next: ({ categories, professionals, zones }) => {
        this.categories.set(categories);
        this.professionals.set(professionals);
        this.zones.set(zones);
      },
      error: () => this.loadFailed.set(true),
    });
  }
```

`forkJoin` dispara simultáneamente las tres peticiones `GET` y actualiza todas las señales en un solo paso al completarse.

A continuación implementamos la apertura, cierre y guardado del modal de **Categorías**:

```ts
  protected openCategory(dialog: HTMLDialogElement, category?: Category): void {
    this.categoryId.set(category?.id ?? null);
    this.categoryForm.reset(category);
    this.saveError.set('');
    dialog.showModal();
  }

  protected resetCategory(): void {
    this.categoryId.set(null);
    this.categoryForm.reset();
  }

  protected cancelEditor(event: Event, dialog: HTMLDialogElement): void {
    event.preventDefault();
    if (!this.busy()) dialog.close();
  }

  protected saveCategory(dialog: HTMLDialogElement): void {
    this.categoryForm.markAllAsTouched();
    if (this.busy() || this.categoryForm.invalid) return;
    const { name, description, icon, ...fields } = this.categoryForm.getRawValue();
    this.mutate(this.api.save('categories', this.categoryId(), {
      ...fields, name: name.trim(), description: description.trim(), icon: icon.trim(),
    }), category => {
      this.categories.update(rows => upsert(rows, category, row => row.name));
      this.professionals.update(rows => rows.map(row => row.category?.id === category.id
        ? { ...row, category }
        : row));
      this.resetCategory();
      dialog.close();
    }, error => this.showSaveError(error));
  }
```

Al guardar una categoría, `saveCategory()` actualiza tanto la tabla de categorías como la referencia de categoría dentro de la lista de profesionales ya cargados, cerrando después el `<dialog>` nativo.

Enseguida agregamos la apertura, limpieza y guardado del modal de **Profesionales**:

```ts
  protected openProfessional(dialog: HTMLDialogElement, professional?: Professional): void {
    this.resetProfessional();
    if (professional) {
      this.professionalId.set(professional.id);
      const { legacyDialCode, ...phoneFields } = splitPhone(professional.phone);
      this.legacyDialCode.set(legacyDialCode);
      this.professionalForm.reset({
        ...professional,
        ...phoneFields,
        category: professional.category?.id ?? '',
        zone: professional.zone?.id ?? '',
      });
    }
    this.saveError.set('');
    dialog.showModal();
  }

  protected resetProfessional(): void {
    this.professionalId.set(null);
    this.legacyDialCode.set(null);
    this.professionalForm.reset();
  }

  protected keepPhoneDigits(event: Event): void {
    keepPhoneDigits(event, this.professionalForm.controls.phone);
  }
```

Al abrir un profesional para edición, `splitPhone()` descompone el número telefónico en lada y dígitos locales, y precarga los selectores de `category` y `zone`.

Ahora implementamos `saveProfessional()` y `showSaveError()`:

```ts
  protected saveProfessional(dialog: HTMLDialogElement): void {
    this.professionalForm.markAllAsTouched();
    if (this.busy() || this.professionalForm.invalid) return;
    const { fullName, specialty, phoneCountry, phone, email, zone, ...fields } = this.professionalForm.getRawValue();
    this.mutate(this.api.save('professionals', this.professionalId(), {
      ...fields, fullName: fullName.trim(), specialty: specialty.trim(),
      phone: getDialPrefix(phoneCountry) + phone, email: email.trim(), zone: zone || null,
    }), professional => {
      this.professionals.update(rows => upsert(rows, professional, row => row.fullName));
      this.resetProfessional();
      dialog.close();
    }, error => this.showSaveError(error));
  }

  private showSaveError(error: HttpErrorResponse): void {
    this.saveError.set(error.error?.error?.message || 'No se pudo guardar. Inténtalo de nuevo.');
  }
```

`saveProfessional()` concatena el prefijo internacional con los dígitos telefónicos y convierte una zona vacía en `null` antes de enviar la petición.

Por último definimos `deleteCategory()`, `deleteProfessional()` y el auxiliar `mutate()`:

```ts
  protected deleteCategory(category: Category): void {
    if (this.busy() || !window.confirm(`¿Eliminar la categoría «${category.name}»?`)) return;
    this.mutate(this.api.delete('categories', category.id), () => {
      this.categories.update(rows => rows.filter(row => row.id !== category.id));
      if (this.categoryId() === category.id) this.resetCategory();
      if (this.professionalForm.controls.category.value === category.id) {
        this.professionalForm.controls.category.reset();
      }
    }, (error: HttpErrorResponse) => {
      if (error.status === 400) {
        this.deleteError.set(error.error?.error?.message || 'No se pudo eliminar la categoría.');
      }
    });
  }

  protected deleteProfessional(professional: Professional): void {
    if (this.busy() || !window.confirm(`¿Eliminar a «${professional.fullName}» del directorio?`)) return;
    this.mutate(this.api.delete('professionals', professional.id), () => {
      this.professionals.update(rows => rows.filter(row => row.id !== professional.id));
      if (this.professionalId() === professional.id) this.resetProfessional();
    });
  }

  private mutate<T>(request: Observable<T>, next: (value: T) => void, error = (_: HttpErrorResponse) => {}): void {
    this.deleteError.set('');
    this.saveError.set('');
    this.busy.set(true);
    request.pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.busy.set(false)),
    ).subscribe({ next, error });
  }
}
```

Ambos métodos solicitan confirmación con `window.confirm()`. Si el backend impide eliminar una categoría en uso (`HTTP 400`), el error se muestra en `deleteError`. `mutate()` centraliza el bloqueo de interfaz con `busy`.

#### `directory-admin-page.component.html`

Primero definimos el encabezado, los botones de cambio de pestaña (`Categorías` / `Profesionales`) y los estados de carga o error:

```html
<h1>Directorio</h1>
<nav class="sections" aria-label="Secciones del directorio">
  <button
    type="button"
    [attr.aria-pressed]="section() === 'categories'"
    [disabled]="busy()"
    (click)="section.set('categories')"
  >
    Categorías
  </button>
  <button
    type="button"
    [attr.aria-pressed]="section() === 'professionals'"
    [disabled]="busy()"
    (click)="section.set('professionals')"
  >
    Profesionales
  </button>
</nav>

@if (loading()) {
  <p role="status">Cargando directorio…</p>
} @else if (loadFailed()) {
  <p role="alert">No se pudo cargar el directorio.</p>
  <button type="button" (click)="load()">Reintentar</button>
}
```

En la rama `@else if (section() === "categories")` abrimos el modal `<dialog #editor>` con los campos de nombre e icono:

```html
@else if (section() === "categories") {
  <dialog #editor class="panel editor" aria-labelledby="category-editor-title" (cancel)="cancelEditor($event, editor)">
    <h2 id="category-editor-title">{{ categoryId() ? "Editar categoría" : "Nueva categoría" }}</h2>
    <form [formGroup]="categoryForm" (ngSubmit)="saveCategory(editor)">
      <fieldset [disabled]="busy()">
        <label
          >Nombre <input formControlName="name" autofocus required maxlength="60"
        /></label>
        <label
          >Icono
          <select formControlName="icon" required>
            <option value="" disabled>Selecciona un icono</option>
            @for (entry of icons; track entry[0]) {
              <option [value]="entry[0]">{{ entry[1].label }}</option>
            }
            @if (categoryForm.controls.icon.value; as iconKey) {
              @if (!icons.has(iconKey)) {
                <option [value]="iconKey">
                  {{ iconKey }} (icono existente)
                </option>
              }
            }
          </select>
        </label>
```

El selector de icono recorre `categoryIcons` y, si un registro antiguo trae una clave personalizada fuera del catálogo, la conserva temporalmente como `(icono existente)` para no perder datos al editar.

Enseguida agregamos los campos de descripción, color, estado activo, mensajes de validación y botones del modal:

```html
        <label class="wide"
          >Descripción
          <textarea
            formControlName="description"
            required
            maxlength="200"
            rows="2"
          ></textarea>
        </label>
        <label>Color <input type="color" formControlName="color" /></label>
        <label class="checkbox"
          ><input type="checkbox" formControlName="isActive" /> Categoría
          activa</label
        >
        @if (categoryForm.touched && categoryForm.invalid) {
          <p class="wide alert" role="alert">
            Escribe un nombre de 3 a 60 caracteres y una descripción de 10 a
            200. Selecciona un icono.
          </p>
        }
        @if (saveError()) {
          <p class="wide alert" role="alert">{{ saveError() }}</p>
        }
        <div class="wide actions">
          <button>
            {{ categoryId() ? "Guardar cambios" : "Crear categoría" }}
          </button>
          <button class="secondary" type="button" (click)="cancelEditor($event, editor)">
            Cancelar
          </button>
        </div>
      </fieldset>
    </form>
  </dialog>
```

La clase `.wide` extiende la descripción, las alertas y la barra de botones a todo lo ancho del grid del formulario.

Debajo del modal colocamos el encabezado del listado de categorías y la estructura de la tabla:

```html
  <section class="panel" aria-labelledby="category-list">
    <div class="list-header">
      <h2 id="category-list">Categorías registradas</h2>
      <button type="button" [disabled]="busy()" (click)="openCategory(editor)">Crear categoría</button>
    </div>
    @if (deleteError()) {
      <p class="alert" role="alert">{{ deleteError() }}</p>
    }
    @if (categories().length) {
      <div
        class="table-scroll"
        tabindex="0"
        role="region"
        aria-labelledby="category-list"
      >
        <table aria-labelledby="category-list">
          <thead>
            <tr>
              <th>Nombre</th>
              <th>Descripción</th>
              <th>Estado</th>
              <th>Acciones</th>
            </tr>
          </thead>
```

Si `deleteError()` tiene contenido (por ejemplo, al intentar borrar una categoría con registros dependientes), se muestra un aviso accesible justo encima de la tabla.

Finalmente renderizamos las filas del `<tbody>`: primero la columna de nombre con el icono SVG teñido con `category.color`:

```html
          <tbody>
            @for (category of categories(); track category.id) {
              <tr>
                <th scope="row">
                  <span class="category-name">
                    @if (icons.get(category.icon); as icon) {
                      <svg
                        class="category-icon"
                        viewBox="0 0 24 24"
                        role="img"
                        [style.color]="category.color"
                        [attr.aria-label]="icon.label"
                      >
                        <path [attr.d]="icon.path"></path>
                      </svg>
                    } @else {
                      <span>{{ category.icon }}</span>
                    }
                    <span>{{ category.name }}</span>
                  </span>
                </th>
```

El `<svg>` enlaza `[style.color]="category.color"` y `[attr.d]="icon.path"` para dibujar el icono vectorial correspondiente con el color elegido por el usuario.

Y cerramos cada fila con la descripción, el estado y los botones **Editar** y **Eliminar**:

```html
                <td>{{ category.description }}</td>
                <td>{{ category.isActive ? "Activa" : "Inactiva" }}</td>
                <td>
                  <div class="actions">
                    <button
                      class="secondary"
                      type="button"
                      [disabled]="busy()"
                      (click)="openCategory(editor, category)"
                    >
                      Editar
                    </button>
                    <button
                      class="danger"
                      type="button"
                      [disabled]="busy()"
                      (click)="deleteCategory(category)"
                    >
                      Eliminar
                    </button>
                  </div>
                </td>
              </tr>
            }
          </tbody>
        </table>
      </div>
    } @else {
      <p>Aún no hay categorías registradas.</p>
    }
  </section>
}
```

En la rama `@else` abrimos el modal de **Profesionales** con los campos de nombre, especialidad y lada internacional:

```html
@else {
  <dialog #editor class="panel editor" aria-labelledby="professional-editor-title" (cancel)="cancelEditor($event, editor)">
    <h2 id="professional-editor-title">{{ professionalId() ? "Editar profesional" : "Nuevo profesional" }}</h2>
    <form [formGroup]="professionalForm" (ngSubmit)="saveProfessional(editor)">
      <fieldset [disabled]="busy()">
        <label
          >Nombre completo
          <input formControlName="fullName" autofocus required maxlength="90"
        /></label>
        <label
          >Especialidad
          <input formControlName="specialty" required maxlength="100"
        /></label>
        <label
          >Lada internacional
          <select formControlName="phoneCountry">
            @for (option of dialCodes; track option.country) {
              <option [value]="option.country">
                {{ option.name }} ({{ option.dialCode }})
              </option>
            }
            @if (legacyDialCode() === "") {
              <option value="">Sin lada internacional (número guardado)</option>
            } @else if (legacyDialCode() === "+") {
              <option value="+">Número internacional guardado (+)</option>
            }
          </select>
        </label>
```

El selector `phoneCountry` lista los países con su código de marcación y contempla opciones de respaldo si el teléfono guardado previamente no coincide con una lada estándar.

Enseguida agregamos los campos de teléfono, correo electrónico y años de experiencia:

```html
        <label
          >Número de teléfono
          <input
            type="tel"
            inputmode="numeric"
            autocomplete="tel-national"
            formControlName="phone"
            required
            (input)="keepPhoneDigits($event)"
          />
        </label>
        <label
          >Correo electrónico
          <input type="email" formControlName="email" required
        /></label>
        <label
          >Años de experiencia
          <input
            type="number"
            formControlName="experienceYears"
            required
            min="0"
            max="60"
            step="1"
        /></label>
```

El campo de teléfono escucha `(input)="keepPhoneDigits($event)"` para filtrar al vuelo caracteres no numéricos.

A continuación añadimos los selectores de estado, categoría y zona asignada:

```html
        <label
          >Estado
          <select formControlName="status">
            <option value="disponible">{{ statuses.disponible }}</option>
            <option value="en_servicio">{{ statuses.en_servicio }}</option>
            <option value="inactivo">{{ statuses.inactivo }}</option>
          </select>
        </label>
        <label
          >Categoría
          <select formControlName="category" required>
            <option value="" disabled>Selecciona una categoría</option>
            @for (category of categories(); track category.id) {
              <option [value]="category.id">{{ category.name }}</option>
            }
          </select>
        </label>
        <label
          >Zona
          <select formControlName="zone">
            <option value="">Sin zona asignada</option>
            @for (zone of zones(); track zone.id) {
              <option [value]="zone.id">{{ zone.name }}</option>
            }
          </select>
        </label>
```

La categoría es obligatoria, mientras que la zona es opcional (`value=""` envía `null` al servidor).

A continuación mostramos la lista de errores de validación por campo:

```html
        @if (!categories().length) {
          <p class="wide">
            Crea una categoría antes de guardar un profesional.
          </p>
        }
        @if (professionalForm.touched && professionalForm.invalid) {
          <ul class="wide alert" aria-label="Campos por corregir">
            @if (professionalForm.controls.fullName.invalid) {
              <li>Nombre completo: de 4 a 90 caracteres.</li>
            }
            @if (professionalForm.controls.specialty.invalid) {
              <li>Especialidad: de 4 a 100 caracteres.</li>
            }
            @if (professionalForm.controls.phone.invalid) {
              <li>Escribe el número de teléfono usando solo dígitos.</li>
            } @else if (professionalForm.hasError("phoneLength")) {
              <li>
                El teléfono completo debe tener entre 10 y 15 caracteres,
                incluida la lada y el signo + si corresponde.
              </li>
            }
            @if (professionalForm.controls.email.invalid) {
              <li>Escribe un correo electrónico válido.</li>
            }
            @if (professionalForm.controls.experienceYears.invalid) {
              <li>Experiencia: un número entero entre 0 y 60.</li>
            }
            @if (professionalForm.controls.category.invalid) {
              <li>Selecciona una categoría.</li>
            }
          </ul>
        }
```

Cada control inválido agrega su propio mensaje específico en la lista de alertas.

Cerramos el modal con el error de guardado del servidor y los botones **Crear/Guardar** y **Cancelar**:

```html
        @if (saveError()) {
          <p class="wide alert" role="alert">{{ saveError() }}</p>
        }
        <div class="wide actions">
          <button [disabled]="!categories().length">
            {{ professionalId() ? "Guardar cambios" : "Crear profesional" }}
          </button>
          <button class="secondary" type="button" (click)="cancelEditor($event, editor)">
            Cancelar
          </button>
        </div>
      </fieldset>
    </form>
  </dialog>
```

El botón de envío permanece deshabilitado si aún no existen categorías registradas en el sistema.

Por último definimos la tabla de **Profesionales registrados** con su encabezado y cuerpo:

```html
  <section class="panel" aria-labelledby="professional-list">
    <div class="list-header">
      <h2 id="professional-list">Profesionales registrados</h2>
      <button type="button" [disabled]="busy()" (click)="openProfessional(editor)">Crear profesional</button>
    </div>
    @if (professionals().length) {
      <div
        class="table-scroll"
        tabindex="0"
        role="region"
        aria-labelledby="professional-list"
      >
        <table aria-labelledby="professional-list">
          <thead>
            <tr>
              <th>Profesional</th>
              <th>Contacto</th>
              <th>Categoría</th>
              <th>Zona</th>
              <th>Estado</th>
              <th>Acciones</th>
            </tr>
          </thead>
          <tbody>
            @for (professional of professionals(); track professional.id) {
              <tr>
                <th scope="row">
                  <span class="professional-name">
                    <svg class="professional-icon" viewBox="0 0 24 24" aria-hidden="true">
                      <circle cx="12" cy="7" r="4"></circle>
                      <path d="M4 21v-2a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v2"></path>
                    </svg>
                    <span>
                      {{ professional.fullName }}
                      <small>{{ professional.specialty }} · {{ professional.experienceYears }} años</small>
                    </span>
                  </span>
                </th>
```

La primera columna agrupa el icono de usuario, el nombre completo, la especialidad y los años de experiencia en un formato compacto.

Cerramos la fila con los datos de contacto, categoría, zona, estado y los botones de edición y borrado:

```html
                <td>
                  {{ professional.email
                  }}<small>{{ professional.phone }}</small>
                </td>
                <td>{{ professional.category?.name ?? "Sin categoría" }}</td>
                <td>{{ professional.zone?.name ?? "Sin zona asignada" }}</td>
                <td>{{ statuses[professional.status] }}</td>
                <td>
                  <div class="actions">
                    <button
                      class="secondary"
                      type="button"
                      [disabled]="busy()"
                      (click)="openProfessional(editor, professional)"
                    >
                      Editar
                    </button>
                    <button
                      class="danger"
                      type="button"
                      [disabled]="busy()"
                      (click)="deleteProfessional(professional)"
                    >
                      Eliminar
                    </button>
                  </div>
                </td>
              </tr>
            }
          </tbody>
        </table>
      </div>
    } @else {
      <p>Aún no hay profesionales registrados.</p>
    }
  </section>
}
```

Los operadores de coalescencia nula (`??`) muestran etiquetas amigables cuando un profesional no tiene categoría o zona asignada.

#### `directory-admin-page.component.css`

Primero definimos la disposición de encabezados, pestañas, modales `<dialog>` y la rejilla del formulario (`fieldset`):

```css
h1 { margin: 0 0 1rem; }
h2 { margin: 0 0 1rem; font-size: 1.2rem; }
.sections, .actions { display: flex; flex-wrap: wrap; gap: .5rem; }
.sections { margin-bottom: 1rem; }
.list-header { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: .75rem; margin-bottom: 1rem; }
.list-header h2 { margin: 0; }
.editor { width: min(42rem, calc(100% - 2rem)); max-height: calc(100dvh - 2rem); overflow: auto; color: var(--text); }
.editor::backdrop { background: #020617b3; }
.sections button, .secondary, .danger {
  background: var(--background);
  border: 1px solid var(--border);
}
.sections [aria-pressed="true"] { background: var(--surface); border-color: var(--brand); }
.alert, .danger { color: color-mix(in srgb, var(--alert) 75%, var(--text)); }
fieldset {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
  gap: .85rem;
  border: 0;
  padding: 0;
  margin: 0;
  min-inline-size: 0;
}
```

Estas reglas otorgan un fondo oscuro semitransparente (`.editor::backdrop`) a los modales nativos y organizan los campos del formulario en una cuadrícula adaptable con `auto-fit`.

A continuación estilamos los controles de entrada, las tablas responsivas y los iconos SVG de categorías y profesionales:

```css
.wide { grid-column: 1 / -1; }
label { display: grid; gap: .25rem; align-content: start; }
.checkbox { display: flex; align-items: center; align-self: end; min-height: 2.5rem; }
input:not([type="checkbox"]), select, textarea {
  width: 100%;
  min-height: 2.5rem;
  padding: .4rem .55rem;
  border: 1px solid var(--input-border);
  border-radius: .5rem;
  background: var(--background);
  color: var(--text);
  font: inherit;
}
.ng-invalid.ng-touched:not(form) { border-color: var(--alert); }
textarea { resize: vertical; }
.table-scroll { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; text-align: left; }
th, td { padding: .65rem; border-bottom: 1px solid var(--border); vertical-align: top; }
thead { background: var(--background); }
td:last-child { min-width: 11rem; }
small { display: block; font-weight: normal; }
.category-name { display: inline-flex; align-items: center; gap: .45rem; white-space: nowrap; }
.category-name > * { flex-shrink: 0; }
.category-icon, .professional-icon { width: 1.25rem; height: 1.25rem; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; vertical-align: middle; }
.professional-name { display: flex; align-items: flex-start; gap: .45rem; }
.professional-icon { flex-shrink: 0; margin-top: .125rem; color: var(--brand); }
```

`.ng-invalid.ng-touched` pinta el borde en tono de alerta cuando un campo tiene error tras ser tocado, `.table-scroll` habilita el desplazamiento horizontal en pantallas compactas y `.category-icon` hereda el color dinámico asignado a cada categoría.

---

### 3.7 Módulo de Mapa Interactivo y Zonas (`features/map/`)

Este es el módulo central del sistema georreferenciado. Combina servicios de datos con estado reactivo, componentes dinámicos inyectados dentro de popups de Leaflet, una barra de filtros, una tabla sincronizada en tiempo real y herramientas de dibujo/edición de polígonos con **Leaflet-Geoman**.

#### `locations.service.ts`

Comando de Angular CLI para generar el servicio:

```bash
ng generate service features/map/locations --skip-tests
```

Primero definimos el catálogo de estados, el tipo `Coordinates` (`[longitud, latitud]`) y la interfaz de entrada `LocationInput`:

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject, signal } from '@angular/core';
import { map, tap } from 'rxjs';
import { environment } from '../../../environments/environment';

export const locationStatuses = {
  activo: 'Activo',
  en_servicio: 'En servicio',
  inactivo: 'Inactivo',
};

export type Coordinates = [longitude: number, latitude: number];

export interface LocationInput {
  name: string;
  description: string;
  category: string;
  status: keyof typeof locationStatuses;
}
```

Seguimos con la interfaz completa `MapLocation` (tal como la entrega el servidor) y el modelo de filtros:

```ts
export interface MapLocation extends Omit<LocationInput, 'category'> {
  id: string;
  category: { id: string; name: string; color: string } | null;
  location: { type: 'Point'; coordinates: Coordinates };
  contactPhone: string;
  primaryProfessional: { id: string; fullName: string } | null;
  registeredBy: { id: string; name: string } | null;
  createdAt: string;
  updatedAt: string;
}

export interface LocationFilters {
  search: string;
  category: string;
  status: '' | LocationInput['status'];
}

export const emptyLocationFilters: LocationFilters = { search: '', category: '', status: '' };
```

`MapLocation` modela el punto GeoJSON (`type: 'Point'`) junto con su categoría poblada (incluyendo `color` para el marcador), teléfono de contacto, profesional principal y usuario registrante.

Ahora declaramos `LocationsService` con su estado reactivo y los métodos `list` y `create`:

```ts
@Injectable({ providedIn: 'root' })
export class LocationsService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiUrl}/locations`;
  private readonly rows = signal<MapLocation[]>([]);
  private activeFilters = emptyLocationFilters;
  readonly locations = this.rows.asReadonly();

  list(filters: LocationFilters = emptyLocationFilters) {
    const params = { ...filters, search: filters.search.trim() };
    return this.http.get<{ data: MapLocation[] }>(this.url, { params }).pipe(
      map(response => response.data),
      tap(locations => {
        this.activeFilters = params;
        this.rows.set(locations);
      }),
    );
  }

  create(data: LocationInput, [longitude, latitude]: Coordinates) {
    return this.http.post<{ data: MapLocation }>(this.url, { ...data, latitude, longitude }).pipe(
      map(response => response.data),
      tap(location => this.syncSaved(location)),
    );
  }
```

`list()` guarda los filtros aplicados en `activeFilters` y actualiza la señal `rows`. `create()` desestructura las coordenadas `[longitude, latitude]` y sincroniza el resultado localmente con `syncSaved()`.

Finalmente implementamos `update`, `delete` y la sincronización en memoria `syncSaved`:

```ts
  update(id: string, data: LocationInput, coordinates?: Coordinates) {
    const body = coordinates ? { ...data, longitude: coordinates[0], latitude: coordinates[1] } : data;
    return this.http.patch<{ data: MapLocation }>(`${this.url}/${id}`, body).pipe(
      map(response => response.data),
      tap(location => this.syncSaved(location)),
    );
  }

  delete(id: string) {
    return this.http.delete(`${this.url}/${id}`).pipe(
      tap(() => this.rows.update(rows => rows.filter(row => row.id !== id))),
    );
  }

  private syncSaved(location: MapLocation): void {
    const { search, category, status } = this.activeFilters;
    const term = search.toLowerCase();
    // The list endpoint searches both name and description.
    const matches = (!category || location.category?.id === category)
      && (!status || location.status === status)
      && (!term || [location.name, location.description].some(text => text.toLowerCase().includes(term)));

    this.rows.update(rows => {
      const remaining = rows.filter(row => row.id !== location.id);
      if (!matches) return remaining;
      return [...remaining, location].sort((left, right) => Date.parse(right.createdAt) - Date.parse(left.createdAt));
    });
  }
}
```

`syncSaved()` evalúa si el registro creado o editado coincide con `activeFilters`; si coincide, lo mantiene ordenado por fecha descendente en `rows`, manteniendo sincronizados el mapa y la tabla sin requerir un nuevo `GET`.

#### `zones.service.ts`

Comando de Angular CLI para generar el servicio:

```bash
ng generate service features/map/zones --skip-tests
```

Primero declaramos la interfaz `MapZone` y las propiedades base del servicio:

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { map } from 'rxjs';
import type { Polygon } from 'geojson';
import { environment } from '../../../environments/environment';

export interface MapZone {
  id: string;
  name: string;
  color: string;
  area: Polygon;
}

@Injectable({ providedIn: 'root' })
export class ZonesService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiUrl}/zones`;
```

Cada zona utiliza el tipo estándar `Polygon` de `geojson` para garantizar compatibilidad entre Leaflet y MongoDB.

Enseguida agregamos los cuatro métodos CRUD (`list`, `create`, `update` y `delete`):

```ts
  list() {
    return this.http.get<{ data: MapZone[] }>(this.url).pipe(map(response => response.data));
  }

  create(name: string, area: Polygon) {
    return this.http.post<{ data: MapZone }>(this.url, { name, area }).pipe(map(response => response.data));
  }

  update(id: string, name: string, area: Polygon) {
    return this.http.patch<{ data: MapZone }>(`${this.url}/${id}`, { name, area }).pipe(map(response => response.data));
  }

  delete(id: string) {
    return this.http.delete(`${this.url}/${id}`);
  }
}
```

Los métodos de lectura, alta y actualización parcial desenvuelven `response.data`, mientras que `delete()` elimina la zona en `/api/zones/:id`.

#### `zone-draw-vertices.ts`

Esta utilidad personalizada se crea en `src/app/features/map/zone-draw-vertices.ts` para mejorar la experiencia de dibujo de polígonos con Leaflet-Geoman:

```bash
touch src/app/features/map/zone-draw-vertices.ts
```

Primero declaramos la interfaz interna de Geoman y el gancho `enableDraftVertexRemoval`:

```ts
import type * as L from 'leaflet';

interface GeomanPolygonDraft {
  _markers: L.Marker[];
  _layer: L.Polyline & { _latlngInfo: unknown[] };
  _layerGroup: L.LayerGroup;
  _syncHintLine(): void;
  _setTooltipText(): void;
}

export function enableDraftVertexRemoval(map: L.Map): void {
  map.on('pm:drawstart', ({ shape, workingLayer }) => {
    if (shape !== 'Polygon') return;
    workingLayer.on('pm:vertexadded', ({ marker }) => {
      // Geoman only supports undoing the last vertex in its drawing toolbar.
      // Keep its temporary markers, path and metadata aligned when removing any other vertex.
      const draft = map.pm.Draw.Polygon as unknown as GeomanPolygonDraft;
      if (draft._markers.indexOf(marker) <= 0) return;
      marker.getElement()?.setAttribute('aria-label', 'Quitar vértice');
      marker.on('click', () => removeVertex(draft, marker));
    });
  });
}
```

Cuando el usuario comienza a trazar un polígono, cada vértice nuevo (a partir del índice 1, ya que el índice 0 cierra el polígono) recibe un manejador de clic para poder quitarse individualmente.

Luego implementamos `removeVertex` para mantener sincronizadas las estructuras internas de Geoman:

```ts
function removeVertex(draft: GeomanPolygonDraft, marker: L.Marker): void {
  const index = draft._markers.indexOf(marker);
  if (index <= 0) return; // The first vertex closes the polygon.
  const coordinates = draft._layer.getLatLngs() as L.LatLng[];
  coordinates.splice(index, 1);
  draft._layer.setLatLngs(coordinates);
  draft._layer._latlngInfo.splice(index, 1);
  draft._markers.splice(index, 1);
  draft._layerGroup.removeLayer(marker);
  draft._syncHintLine();
  draft._setTooltipText();
}
```

Al quitar un vértice, `removeVertex()` elimina simultáneamente la coordenada del trazo, sus metadatos, su marcador visual y actualiza la línea guía (`_syncHintLine`) y los mensajes del cursor.

#### `location-filter-bar.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/map/location-filter-bar --inline-template --inline-style --flat --skip-tests
```

Primero declaramos las importaciones y el formulario HTML con los campos de búsqueda, categoría y estado:

```ts
import { Component, inject, input, output } from '@angular/core';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';
import { NamedRecord } from '../directory/directory.service';
import { LocationFilters, emptyLocationFilters, locationStatuses } from './locations.service';

@Component({
  selector: 'app-location-filter-bar',
  imports: [ReactiveFormsModule],
  template: `
    <form class="panel" [formGroup]="form" (ngSubmit)="apply()">
      <fieldset [disabled]="disabled()">
        <legend>Filtrar ubicaciones</legend>
        <label>Buscar por nombre
          <input type="search" formControlName="search" maxlength="80" placeholder="Nombre de la ubicación">
        </label>
        <label>Categoría
          <select formControlName="category">
            <option value="">Todas</option>
            @for (category of categories(); track category.id) {
              <option [value]="category.id">{{ category.name }}</option>
            }
          </select>
        </label>
```

El `<fieldset [disabled]="disabled()">` bloquea todos los controles en bloque cuando el mapa está cargando o en modo dibujo/edición de zona.

Enseguida cerramos la plantilla con el selector de estado y los botones **Aplicar** / **Limpiar**, más los estilos encapsulados:

```ts
        <label>Estado
          <select formControlName="status">
            <option value="">Todos</option>
            @for (status of statusOptions; track status) {
              <option [value]="status">{{ statuses[status] }}</option>
            }
          </select>
        </label>
        <div class="actions">
          <button type="submit">Aplicar</button>
          <button type="button" class="secondary" (click)="clear()">Limpiar</button>
        </div>
      </fieldset>
    </form>
  `,
  styles: `
    :host { display: block; margin-bottom: 1rem; }
    fieldset {
      border: 0; padding: 0; margin: 0; min-width: 0;
      display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 12rem), 1fr));
      gap: .75rem; align-items: end;
    }
    legend { font-weight: 700; margin-bottom: .75rem; }
    label { display: grid; gap: .25rem; }
    input, select {
      width: 100%; min-height: 2.5rem; padding: .4rem .55rem;
      background: var(--background); color: var(--text); font: inherit;
      border: 1px solid var(--input-border); border-radius: .5rem;
    }
    .actions { display: flex; flex-wrap: wrap; gap: .5rem; }
    .secondary { background: var(--background); border: 1px solid var(--border); }
  `,
})
```

El grid adaptable distribuye los filtros en columnas según el ancho de pantalla y alinea los botones con la base de los campos (`align-items: end`).

Finalmente definimos la clase `LocationFilterBarComponent` con sus Signal Inputs y el evento `filtersChange`:

```ts
export class LocationFilterBarComponent {
  readonly categories = input.required<NamedRecord[]>();
  readonly disabled = input(false);
  readonly filtersChange = output<LocationFilters>();
  protected readonly statuses = locationStatuses;
  protected readonly statusOptions = Object.keys(locationStatuses) as (keyof typeof locationStatuses)[];
  protected readonly form = inject(FormBuilder).nonNullable.group(emptyLocationFilters);

  protected apply(): void {
    this.filtersChange.emit(this.form.getRawValue());
  }

  protected clear(): void {
    this.form.reset();
    this.apply();
  }
}
```

Al enviar o limpiar, el componente emite los valores actuales de `form` al tablero padre mediante `filtersChange`.

#### `location-popup.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/map/location-popup --inline-template --inline-style --flat --skip-tests
```

Primero definimos las importaciones y el bloque de formulario de edición/creación dentro de la plantilla:

```ts
import { Component, computed, inject, input, output, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';
import { Coordinates, LocationInput, MapLocation, locationStatuses } from './locations.service';

@Component({
  imports: [ReactiveFormsModule],
  template: `
    @if (editing()) {
      <h2>{{ record() ? 'Editar ubicación' : 'Nueva ubicación' }}</h2>
      <form [formGroup]="form" (ngSubmit)="submit()">
        <fieldset [disabled]="busy()">
          <label>Nombre <input formControlName="name" required maxlength="80"></label>
          <label>Descripción <textarea formControlName="description" required maxlength="250" rows="2"></textarea></label>
          <label>Categoría
            <select formControlName="category" required>
              <option value="" disabled>Selecciona una categoría</option>
              @for (category of categories(); track category.id) {
                <option [value]="category.id">{{ category.name }}</option>
              }
            </select>
          </label>
```

Cuando `editing()` es verdadero, el popup se transforma en un formulario reactivo para capturar o modificar nombre, descripción y categoría.

Enseguida agregamos el selector de estado, alertas de validación, botones del formulario y la vista de lectura/confirmación de borrado:

```html
          <label>Estado
            <select formControlName="status">
              @for (status of statusOptions; track status) {
                <option [value]="status">{{ statuses[status] }}</option>
              }
            </select>
          </label>
          @if (validationError()) {
            <p role="alert">{{ validationError() }}</p>
          }
          <div class="actions">
            @if (record()) {
              <button type="button" class="secondary" (click)="moveRequested.emit()">Cambiar ubicación</button>
            }
            <button type="submit" [disabled]="!categories().length">{{ record() ? 'Guardar cambios' : 'Guardar' }}</button>
            <button type="button" class="secondary" (click)="cancel()">Cancelar</button>
          </div>
        </fieldset>
      </form>
    } @else if (record(); as location) {
      <h2>{{ location.name }}</h2>
      <p class="description">{{ location.description }}</p>
      <p>{{ location.category?.name ?? 'Sin categoría' }} · {{ statuses[location.status] }}</p>
```

Al editar un registro existente aparece el botón **Cambiar ubicación**, que dispara `moveRequested` para permitir elegir un nuevo punto sobre el mapa.

Cerramos la plantilla con la confirmación inline de borrado, el pie de coordenadas y los estilos encapsulados:

```ts
      @if (confirmingDelete()) {
        <p>¿Eliminar esta ubicación?</p>
        <div class="actions">
          <button type="button" [disabled]="busy()" (click)="removed.emit()">Confirmar eliminación</button>
          <button type="button" class="secondary" [disabled]="busy()" (click)="confirmingDelete.set(false)">Cancelar</button>
        </div>
      } @else {
        <div class="actions">
          <button type="button" [disabled]="busy()" (click)="beginEdit()">Editar</button>
          <button type="button" class="secondary" [disabled]="busy()" (click)="confirmingDelete.set(true)">Eliminar</button>
        </div>
      }
    }
    <p class="coordinates">
      @if (selectedCoordinates()) { Nueva ubicación sin guardar · }
      Latitud {{ displayedCoordinates()[1].toFixed(6) }} · Longitud {{ displayedCoordinates()[0].toFixed(6) }}
    </p>
    @if (busy()) { <p role="status">Procesando…</p> }
    @if (error()) { <p role="alert">{{ error() }}</p> }
  `,
  styles: `
    :host { display: block; width: min(18rem, 62vw); overflow-wrap: anywhere; }
    h2 { margin: 0 0 .5rem; font-size: 1rem; }
    fieldset { display: grid; gap: .45rem; border: 0; margin: 0; padding: 0; min-width: 0; }
    label { display: grid; gap: .2rem; }
    input, textarea, select {
      width: 100%; padding: .35rem; border: 1px solid var(--input-border); border-radius: .35rem;
      background: var(--background); color: var(--text); font: inherit;
    }
    textarea { resize: vertical; }
    .description { white-space: pre-wrap; }
    .actions { display: flex; flex-wrap: wrap; gap: .4rem; }
    .secondary { background: var(--background); border: 1px solid var(--border); }
    [role="alert"] { color: color-mix(in srgb, var(--alert) 75%, var(--text)); }
    .coordinates { font-size: .75rem; }
  `,
})
```

Las coordenadas se muestran siempre con 6 decimales (`toFixed(6)`) e indican si el usuario ya seleccionó una nueva ubicación pendiente de guardar.

En la clase `LocationPopupComponent` definimos primero los `input`/`output`, las señales y el `FormGroup`:

```ts
export class LocationPopupComponent {
  readonly record = input<MapLocation | null>(null);
  readonly coordinates = input.required<Coordinates>();
  readonly categories = input<{ id: string; name: string }[]>([]);
  readonly saved = output<{ data: LocationInput; coordinates: Coordinates }>();
  readonly removed = output<void>();
  readonly closed = output<void>();
  readonly editStarted = output<void>();
  readonly moveRequested = output<void>();

  readonly busy = signal(false);
  readonly error = signal('');
  readonly editing = signal(false);
  readonly selectedCoordinates = signal<Coordinates | null>(null);
  protected readonly displayedCoordinates = computed(() => this.selectedCoordinates() ?? this.coordinates());
  protected readonly confirmingDelete = signal(false);
  protected readonly validationError = signal('');
  protected readonly statuses = locationStatuses;
  protected readonly statusOptions = Object.keys(locationStatuses) as LocationInput['status'][];
  protected readonly form = inject(FormBuilder).nonNullable.group({
    name: '',
    description: '',
    category: '',
    status: 'activo' as LocationInput['status'],
  });
```

`displayedCoordinates` prioriza las nuevas coordenadas elegidas durante una reubicación (`selectedCoordinates`) sobre las originales (`coordinates`).

A continuación implementamos `beginEdit()` y `cancel()`:

```ts
  beginEdit(): void {
    this.selectedCoordinates.set(null);
    const record = this.record();
    this.form.reset(record ? {
      name: record.name,
      description: record.description,
      category: record.category?.id ?? '',
      status: record.status,
    } : undefined);
    this.validationError.set('');
    this.error.set('');
    this.editing.set(true);
    this.editStarted.emit();
  }

  protected cancel(): void {
    if (!this.record()) {
      this.closed.emit();
      return;
    }
    this.editing.set(false);
    this.selectedCoordinates.set(null);
    this.error.set('');
  }
```

`beginEdit()` precarga el formulario con el registro actual y avisa al mapa para enfocar la vista; `cancel()` cierra el popup si era un alta nueva o regresa al modo lectura si era edición.

Por último definimos `submit()` para validar longitudes y emitir los datos al mapa:

```ts
  protected submit(): void {
    if (this.busy()) return;
    const values = this.form.getRawValue();
    const name = values.name.trim();
    const description = values.description.trim();

    if (name.length < 4 || name.length > 80 || description.length < 10 || description.length > 250 || !values.category) {
      this.validationError.set('Escribe un nombre de 4 a 80 caracteres y una descripción de 10 a 250. Selecciona una categoría.');
      return;
    }

    this.validationError.set('');
    this.saved.emit({ data: { ...values, name, description }, coordinates: this.displayedCoordinates() });
  }
}
```

Si las reglas de longitud y categoría obligatoria se cumplen, emite `saved` junto con las coordenadas vigentes (`displayedCoordinates`).

#### `zone-popup.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/map/zone-popup --inline-template --inline-style --flat --skip-tests
```

Primero definimos la plantilla condicional (vista de zona existente vs. formulario de nueva zona):

```ts
import { Component, input, output, signal } from '@angular/core';

@Component({
  template: `
    @if (name(); as zoneName) {
      <h2>{{ zoneName }}</h2>
      @if (confirming()) {
        <p>¿Eliminar esta zona?</p>
        <div class="actions">
          <button type="button" [disabled]="busy()" (click)="removed.emit()">Confirmar eliminación</button>
          <button type="button" class="secondary" [disabled]="busy()" (click)="confirming.set(false)">Cancelar</button>
        </div>
      } @else {
        <div class="actions">
          <button type="button" [disabled]="busy()" (click)="editRequested.emit()">Editar zona</button>
          <button type="button" class="secondary" [disabled]="busy()" (click)="confirming.set(true)">Eliminar zona</button>
        </div>
      }
    } @else {
      <h2>Nueva zona</h2>
      <form (submit)="submit($event, zoneName.value)">
        <label>Nombre de la zona
          <input #zoneName required maxlength="80" [disabled]="busy()">
        </label>
        <div class="actions">
          <button type="submit" [disabled]="busy()">Guardar zona</button>
          <button type="button" class="secondary" [disabled]="busy()" (click)="closed.emit()">Cancelar</button>
        </div>
      </form>
    }
    @if (busy()) { <p role="status">Procesando…</p> }
    @if (error()) { <p role="alert">{{ error() }}</p> }
  `,
```

Si recibe un `name`, muestra las acciones de editar o eliminar (con confirmación inline); si no recibe `name`, despliega el formulario para nombrar un polígono recién dibujado.

A continuación agregamos los estilos encapsulados y la lógica de `ZonePopupComponent`:

```ts
  styles: `
    :host { display: block; width: min(16rem, 62vw); overflow-wrap: anywhere; }
    h2 { margin: 0 0 .5rem; font-size: 1rem; }
    label { display: grid; gap: .25rem; margin-bottom: .5rem; }
    input {
      width: 100%; padding: .35rem; border: 1px solid var(--input-border);
      border-radius: .35rem; background: var(--background); color: var(--text);
    }
    .actions { display: flex; flex-wrap: wrap; gap: .4rem; }
    .secondary { background: var(--background); border: 1px solid var(--border); }
    [role="alert"] { color: color-mix(in srgb, var(--alert) 75%, var(--text)); }
  `,
})
export class ZonePopupComponent {
  readonly name = input<string>();
  readonly saved = output<string>();
  readonly removed = output<void>();
  readonly editRequested = output<void>();
  readonly closed = output<void>();
  readonly busy = signal(false);
  readonly error = signal('');
  protected readonly confirming = signal(false);

  protected submit(event: Event, value: string): void {
    event.preventDefault();
    if (this.busy()) return;
    const name = value.trim();
    if (name.length < 3 || name.length > 80) {
      this.error.set('Escribe un nombre de 3 a 80 caracteres.');
      return;
    }
    this.saved.emit(name);
  }
}
```

`submit()` valida que el nombre de la zona tenga entre 3 y 80 caracteres antes de emitir `saved` hacia el tablero del mapa.

#### `locations-realtime-table.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/map/locations-realtime-table --inline-template --inline-style --flat --skip-tests
```

Primero declaramos el componente y los encabezados de la tabla en tiempo real:

```ts
import { DatePipe } from '@angular/common';
import { Component, input } from '@angular/core';
import { MapLocation, locationStatuses } from './locations.service';

@Component({
  selector: 'app-locations-realtime-table',
  imports: [DatePipe],
  template: `
    <section class="panel" aria-labelledby="locations-table">
      <h2 id="locations-table">Ubicaciones registradas</h2>
      @if (locations().length) {
        <div class="table-scroll" tabindex="0" role="region" aria-labelledby="locations-table">
          <table aria-labelledby="locations-table">
            <thead><tr>
              <th scope="col">Nombre</th><th scope="col">Descripción</th><th scope="col">Categoría</th>
              <th scope="col">Estado</th><th scope="col">Teléfono</th><th scope="col">Profesional principal</th>
              <th scope="col">Registró</th><th scope="col">Coordenadas</th>
              <th scope="col">Creación</th><th scope="col">Última actualización</th>
            </tr></thead>
```

El contenedor `.table-scroll` con `tabindex="0"` permite desplazarse horizontalmente incluso con teclado cuando hay muchas columnas.

Enseguida renderizamos las filas del `<tbody>` con las coordenadas GeoJSON y las fechas formateadas con `DatePipe`:

```html
            <tbody>
              @for (row of locations(); track row.id) {
                <tr>
                  <th scope="row">{{ row.name }}</th>
                  <td>{{ row.description }}</td>
                  <td>{{ row.category?.name ?? 'Sin categoría' }}</td>
                  <td>{{ statuses[row.status] }}</td>
                  <td>{{ row.contactPhone || 'Sin teléfono' }}</td>
                  <td>{{ row.primaryProfessional?.fullName ?? 'Sin asignar' }}</td>
                  <td>{{ row.registeredBy?.name ?? 'Usuario no disponible' }}</td>
                  <td class="coordinates">
                    <small>Tipo: {{ row.location.type }}</small>
                    <small>Longitud: {{ row.location.coordinates[0] }}</small>
                    <small>Latitud: {{ row.location.coordinates[1] }}</small>
                  </td>
                  <td><time [attr.datetime]="row.createdAt">{{ row.createdAt | date:'dd/MM/yyyy HH:mm' }}</time></td>
                  <td><time [attr.datetime]="row.updatedAt">{{ row.updatedAt | date:'dd/MM/yyyy HH:mm' }}</time></td>
                </tr>
              }
            </tbody>
          </table>
        </div>
      } @else {
        <p role="status">No hay ubicaciones que coincidan con los filtros.</p>
      }
    </section>
  `,
```

Finalmente cerramos con los estilos encapsulados y la clase `LocationsRealtimeTableComponent`:

```ts
  styles: `
    :host { display: block; margin-top: 1rem; }
    h2 { margin: 0 0 1rem; font-size: 1.2rem; }
    .table-scroll { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; text-align: left; }
    th, td { padding: .65rem; border-bottom: 1px solid var(--border); vertical-align: top; }
    thead { background: var(--background); }
    td:nth-child(2) { min-width: 12rem; overflow-wrap: anywhere; }
    .coordinates, time { white-space: nowrap; }
    small { display: block; }
  `,
})
export class LocationsRealtimeTableComponent {
  readonly locations = input.required<MapLocation[]>();
  protected readonly statuses = locationStatuses;
}
```

Al recibir `locations` como `input.required()`, la tabla se actualiza de inmediato ante cualquier cambio en los puntos del mapa o en los filtros activos.

#### `map-dashboard-page.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/map/map-dashboard-page --inline-template --inline-style --flat --skip-tests
```

`MapDashboardPageComponent` es el orquestador principal de `/map`. Lo desglosamos en bloques funcionales para facilitar su lectura y replicación.

**Bloque 1: Importaciones, decorador `@Component`, plantilla HTML y estilos**

Comenzamos con las importaciones de Angular, Leaflet, Leaflet-Geoman y los componentes hijos del mapa:

```ts
import { HttpErrorResponse } from '@angular/common/http';
import { AfterViewInit, Component, ComponentRef, DestroyRef, ElementRef, OnDestroy, ViewContainerRef, computed, effect, inject, signal, viewChild } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import * as L from 'leaflet';
import type { Polygon } from 'geojson';
import '@geoman-io/leaflet-geoman-free';
import { Observable, finalize, forkJoin, of } from 'rxjs';
import { DirectoryService, NamedRecord } from '../directory/directory.service';
import { ZonePopupComponent } from './zone-popup.component';
import { enableDraftVertexRemoval } from './zone-draw-vertices';
import { MapZone, ZonesService } from './zones.service';
import { LocationFilterBarComponent } from './location-filter-bar.component';
import { LocationPopupComponent } from './location-popup.component';
import { LocationsRealtimeTableComponent } from './locations-realtime-table.component';
import { Coordinates, LocationFilters, LocationInput, LocationsService, MapLocation, emptyLocationFilters, locationStatuses } from './locations.service';

const kilometers = new Intl.NumberFormat('es-MX', { maximumFractionDigits: 1 });
```

Importar `@geoman-io/leaflet-geoman-free` registra automáticamente los métodos `.pm` sobre las instancias de mapa y polígonos de Leaflet. `kilometers` formatea distancias mayores a 1 km con un decimal en formato mexicano.

Declaramos el decorador `@Component` con la barra de filtros, alertas de estado y los botones de acción del mapa (**Mi ubicación** y **Dibujar zona**):

```ts
@Component({
  imports: [LocationFilterBarComponent, LocationsRealtimeTableComponent],
  providers: [LocationsService],
  template: `
    <h1>Mapa de ubicaciones</h1>
    <p>Haz clic en el mapa para registrar un punto. Abre un marcador para editarlo o eliminarlo.</p>
    <app-location-filter-bar [categories]="categories()" [disabled]="loading() || busy() || drawingZone() || hasZoneDraft() || relocating() || !!zoneEdit()"
      (filtersChange)="applyFilters($event)" />
    @if (loading()) { <p role="status">Cargando ubicaciones…</p> }
    @if (loadFailed()) {
      <p role="alert">{{ loaded() ? 'No se pudieron aplicar los filtros. Se mantienen los resultados anteriores.' : 'No se pudieron cargar las ubicaciones o categorías.' }}</p>
      <button type="button" [disabled]="busy() || drawingZone() || hasZoneDraft() || relocating() || !!zoneEdit()" (click)="load()">Reintentar</button>
    } @else if (!loading() && !categories().length) {
      <p>Registra una categoría en el directorio para agregar ubicaciones.</p>
    }
    <div class="zone-actions">
      <button type="button" [disabled]="locating() || drawingZone() || hasZoneDraft() || busy() || relocating() || !!zoneEdit()"
        (click)="locateDevice()">{{ locating() ? 'Buscando tu ubicación…' : 'Mi ubicación' }}</button>
      <button type="button" [attr.aria-pressed]="drawingZone()"
        [disabled]="!drawingZone() && (zonesLoading() || zonesFailed() || loading() || busy() || hasZoneDraft() || relocating() || !!zoneEdit())"
        (click)="toggleZoneDrawing()">Dibujar zona</button>
```

Proveer `LocationsService` a nivel de componente garantiza un estado limpio cada vez que el usuario entra a `/map`. Los botones se bloquean mutuamente para evitar operaciones conflictivas (como filtrar mientras se dibuja una zona).

Enseguida agregamos los avisos contextuales de dibujo, reubicación de marcador, editor de zona y el lienzo `#mapCanvas`:

```html
      @if (drawingZone()) {
        <span role="status">Pulsa un vértice para quitarlo. El primero cierra el polígono cuando hay al menos tres. Pulsa Dibujar zona de nuevo para descartar el trazo.</span>
      }
      @if (zonesLoading()) { <span role="status">Cargando zonas…</span> }
      @if (zonesFailed()) {
        <span role="alert">No se pudieron cargar las zonas.</span>
        <button type="button" [disabled]="!!zoneEdit()" (click)="loadZones()">Reintentar zonas</button>
      }
    </div>
    @if (relocating()) {
      <div class="zone-actions">
        <span role="status">Selecciona la nueva ubicación en el mapa.</span>
        <button type="button" [disabled]="!candidate()" (click)="finishRelocation(true)">Usar este punto</button>
        <button type="button" (click)="finishRelocation(false)">Cancelar selección</button>
      </div>
    }
    @if (zoneEdit(); as edit) {
      <form class="panel zone-editor" (submit)="$event.preventDefault(); saveZoneEdit(zoneName.value)">
        <h2>Editar zona</h2>
        <label>Nombre de la zona <input #zoneName [value]="edit.zone.name" required maxlength="80" [disabled]="busy()"></label>
        <p>Arrastra los vértices para ampliar o reducir la zona. Arrastra un punto intermedio para crear un vértice.</p>
        <div class="zone-actions">
          <button type="submit" [disabled]="busy()">{{ busy() ? 'Guardando…' : 'Guardar cambios' }}</button>
          <button type="button" [disabled]="busy()" (click)="cancelZoneEdit()">Cancelar edición</button>
        </div>
        @if (zoneEditError()) { <p role="alert">{{ zoneEditError() }}</p> }
      </form>
    }
    @if (locationError()) { <p role="alert">{{ locationError() }}</p> }
    <div #mapCanvas class="map-canvas" role="region" aria-label="Mapa interactivo de ubicaciones"></div>
    <ng-container #popupHost />
```

`#mapCanvas` es el contenedor HTML donde se monta Leaflet y `#popupHost` es el `ViewContainerRef` usado para instanciar dinámicamente `LocationPopupComponent` y `ZonePopupComponent`.

Cerramos la plantilla con el panel de **Servicios más cercanos**, la tabla en tiempo real y los estilos del componente:

```ts
    @if (devicePosition()) {
      <section class="panel nearby-panel" aria-labelledby="nearby-services">
        <h2 id="nearby-services">Servicios más cercanos</h2>
        <p>Distancia en línea recta desde tu ubicación. Se aplican los filtros del mapa.</p>
        @if (loading()) {
          <p role="status">Cargando puntos de atención…</p>
        } @else if (!loaded()) {
          <p>Reintenta la carga de ubicaciones para ver los servicios cercanos.</p>
        } @else if (nearbyServices().length) {
          <ol class="nearby-list">
            @for (service of nearbyServices(); track service.location.id) {
              <li>
                <button type="button" [disabled]="busy() || drawingZone() || hasZoneDraft() || relocating() || !!zoneEdit()"
                  (click)="showNearbyService(service.location)">{{ service.location.name }}</button>
                <span>{{ formatDistance(service.meters) }} · {{ service.location.category?.name ?? 'Sin categoría' }}
                  · {{ statuses[service.location.status] }}</span>
              </li>
            }
          </ol>
        } @else {
          <p>No hay puntos de atención para los filtros seleccionados.</p>
        }
      </section>
    }
    @if (loaded()) {
      <app-locations-realtime-table [locations]="locations()" />
    }
  `,
```

```ts
  styles: `
    h1 { margin: 0; }
    .zone-actions { display: flex; flex-wrap: wrap; align-items: center; gap: .65rem; margin: .75rem 0; }
    .zone-actions button[aria-pressed="true"] { outline: 2px solid var(--brand); outline-offset: 2px; }
    .map-canvas { height: clamp(24rem, 65vh, 44rem); border: 1px solid var(--border); border-radius: .9rem; z-index: 0; }
    .zone-editor { margin-bottom: .75rem; }
    .zone-editor h2 { margin-top: 0; font-size: 1.2rem; }
    .zone-editor label { display: grid; gap: .25rem; max-width: 24rem; }
    .zone-editor input { background: var(--background); color: var(--text); padding: .4rem .55rem; border: 1px solid var(--input-border); border-radius: .35rem; }
    .nearby-panel { margin-top: 1rem; }
    .nearby-panel h2 { margin: 0; font-size: 1.2rem; }
    .nearby-list { margin-bottom: 0; padding-inline-start: 1.5rem; }
    .nearby-list li + li { margin-top: .5rem; }
    .nearby-list span { display: inline-block; margin-inline-start: .5rem; }
  `,
})
```

El panel de servicios cercanos solo aparece cuando existe `devicePosition()` (tras pulsar **Mi ubicación**), y `.map-canvas` ajusta su altura responsivamente entre `24rem` y `44rem`.

**Bloque 2: Propiedades, Signals, cálculo de servicios cercanos y ciclo de vida de Leaflet**

Primero declaramos las referencias internas de servicios, capas de Leaflet y la estructura del popup activo:

```ts
export class MapDashboardPageComponent implements AfterViewInit, OnDestroy {
  private readonly api = inject(LocationsService);
  private readonly zonesApi = inject(ZonesService);
  private readonly directory = inject(DirectoryService);
  private readonly destroyRef = inject(DestroyRef);
  private readonly canvas = viewChild.required<ElementRef<HTMLDivElement>>('mapCanvas');
  private readonly popupHost = viewChild.required('popupHost', { read: ViewContainerRef });
  private readonly markers = new Map<string, { marker: L.Marker; record: MapLocation }>();
  private readonly markerIcon = L.divIcon({ className: 'location-marker', iconSize: [44, 44], iconAnchor: [22, 22] });
  private map!: L.Map;
  private readonly zoneLayers = new Map<string, L.GeoJSON>();
  private deviceLayers?: L.LayerGroup;
  private relocationMarker?: L.CircleMarker;
  private requestedFilters = emptyLocationFilters;
  private activePopup?: {
    popup: L.Popup;
    component: ComponentRef<LocationPopupComponent | ZonePopupComponent>;
    observer: ResizeObserver;
    onClose?: () => void;
  };
```

Los mapas `markers` y `zoneLayers` indexan cada capa de Leaflet por su `id`, permitiendo actualizar o eliminar elementos puntuales sin redibujar todo el mapa.

A continuación definimos las señales de estado, el cálculo reactivo de los 5 servicios más cercanos (`nearbyServices`) y el `effect()` de sincronización:

```ts
  protected readonly categories = signal<NamedRecord[]>([]);
  protected readonly locations = this.api.locations;
  protected readonly loading = signal(true);
  protected readonly loadFailed = signal(false);
  protected readonly loaded = signal(false);
  protected readonly busy = signal(false);
  protected readonly relocating = signal(false);
  protected readonly candidate = signal<Coordinates | null>(null);
  protected readonly drawingZone = signal(false);
  protected readonly hasZoneDraft = signal(false);
  protected readonly zonesLoading = signal(true);
  protected readonly zonesFailed = signal(false);
  protected readonly zoneEdit = signal<{ zone: MapZone; draft: L.Polygon } | null>(null);
  protected readonly zoneEditError = signal('');
  protected readonly locating = signal(false);
  protected readonly locationError = signal('');
  protected readonly devicePosition = signal<L.LatLng | null>(null);
  protected readonly statuses = locationStatuses;
  protected readonly nearbyServices = computed(() => {
    const position = this.devicePosition();
    if (!position) return [];
    return this.locations().map(location => {
      const [lng, lat] = location.location.coordinates;
      return { location, meters: position.distanceTo([lat, lng]) };
    }).sort((left, right) => left.meters - right.meters).slice(0, 5);
  });

  constructor() {
    effect(() => this.syncMarkers(this.locations()));
  }
```

`nearbyServices` usa `position.distanceTo()` de Leaflet para ordenar automáticamente los puntos visibles por cercanía al dispositivo, y el `effect()` mantiene los marcadores sincronizados con `this.locations()`.

En `ngAfterViewInit()` inicializamos el mapa en León, Guanajuato, añadimos OpenStreetMap y conectamos los clics:

```ts
  ngAfterViewInit(): void {
    this.map = L.map(this.canvas().nativeElement, { zoomControl: false }).setView([21.122, -101.682], 13);
    L.control.zoom({ zoomInTitle: 'Acercar', zoomOutTitle: 'Alejar' }).addTo(this.map);
    this.map.pm.setLang('es');
    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>',
    }).addTo(this.map);
    this.map.on('click', (event: L.LeafletMouseEvent) => {
      if (this.loading() || !this.loaded() || this.busy() || this.drawingZone() || this.hasZoneDraft() || this.zoneEdit()) return;
      const { lng, lat } = event.latlng.wrap();
      if (this.relocating()) {
        this.candidate.set([lng, lat]);
        this.relocationMarker?.remove();
        this.relocationMarker = L.circleMarker([lat, lng], {
          radius: 11, color: '#f97316', fillOpacity: .55, dashArray: '4 3', interactive: false,
        }).addTo(this.map);
        return;
      }
      this.openPopup([lng, lat], null);
    });
```

Un clic sobre el mapa abre el popup de nueva ubicación o, si `relocating()` está activo, dibuja un marcador naranja punteado en la nueva posición candidata.

Completamos `ngAfterViewInit()` con los eventos de Geoman, el cierre de popups, la carga inicial y `ngOnDestroy()`:

```ts
    this.map.on('pm:drawend', () => this.drawingZone.set(false));
    enableDraftVertexRemoval(this.map);
    this.map.on('pm:create', ({ layer }) => {
      if (layer instanceof L.Polygon) this.openZoneDraft(layer);
    });
    this.map.on('popupclose', (event: L.PopupEvent) => {
      if (this.activePopup?.popup !== event.popup) return;
      const { observer, onClose } = this.activePopup;
      this.activePopup = undefined;
      observer.disconnect();
      this.popupHost().clear();
      onClose?.();
    });
    // The map container must be rendered before Leaflet can measure it.
    queueMicrotask(() => {
      if (this.destroyRef.destroyed) return;
      this.load();
      this.loadZones();
    });
  }

  ngOnDestroy(): void {
    this.zoneEdit()?.draft.pm.disable();
    this.activePopup?.observer.disconnect();
    this.map?.off('popupclose');
    this.map?.pm.disableDraw();
    this.map?.remove();
  }
```

`queueMicrotask` asegura que el contenedor ya esté medido antes de cargar ubicaciones y zonas. En `ngOnDestroy()` desconectamos el `ResizeObserver`, deshabilitamos Geoman y destruimos el mapa para evitar fugas de memoria.

**Bloque 3: Carga de ubicaciones, geolocalización del dispositivo y filtros**

Primero definimos `load()` para consultar ubicaciones y categorías y encuadrar automáticamente el mapa:

```ts
  protected load(): void {
    this.loading.set(true);
    this.loadFailed.set(false);
    this.map.closePopup();
    forkJoin({
      locations: this.api.list(this.requestedFilters),
      categories: this.loaded() ? of(this.categories()) : this.directory.list('categories'),
    }).pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.loading.set(false)),
    ).subscribe({
      next: ({ locations, categories }) => {
        this.categories.set(categories);
        this.loaded.set(true);
        if (locations.length && !this.devicePosition()) {
          const points = locations.map(({ location: { coordinates: [lng, lat] } }) => L.latLng(lat, lng));
          this.map.fitBounds(L.latLngBounds(points), { maxZoom: 15, padding: [30, 30] });
        }
      },
      error: () => this.loadFailed.set(true),
    });
  }
```

Las categorías solo se solicitan la primera vez (`this.loaded() ? of(this.categories()) : ...`), evitando peticiones redundantes al filtrar. Al recibir puntos, `fitBounds` ajusta el encuadre del mapa.

Enseguida implementamos `locateDevice()` para validar el entorno seguro y consultar el GPS del navegador:

```ts
  protected locateDevice(): void {
    if (this.locating() || this.drawingZone() || this.hasZoneDraft() || this.busy()) return;
    this.locationError.set('');
    if (!window.isSecureContext) {
      this.locationError.set('Abre la aplicación desde HTTPS o localhost para usar la ubicación del dispositivo.');
      return;
    }
    if (!navigator.geolocation) {
      this.locationError.set('Este navegador no permite obtener la ubicación del dispositivo.');
      return;
    }

    this.locating.set(true);
    navigator.geolocation.getCurrentPosition(
      ({ coords }) => {
        if (this.destroyRef.destroyed) return;
        const position = L.latLng(coords.latitude, coords.longitude);
        this.devicePosition.set(position);
        this.locating.set(false);
        this.deviceLayers?.remove();
        this.deviceLayers = L.layerGroup([
          L.circle(position, { radius: coords.accuracy, color: '#3b82f6', weight: 1, fillOpacity: .12, interactive: false }),
          L.circleMarker(position, {
            radius: 8, color: '#fff', weight: 2, fillColor: '#2563eb', fillOpacity: 1, interactive: false,
          }).bindTooltip('Tu ubicación', { permanent: true, direction: 'top', offset: [0, -10] }),
        ]).addTo(this.map);
```

Al obtener las coordenadas, se dibuja un círculo semitransparente con el radio de precisión (`coords.accuracy`) y un marcador azul con tooltip permanente `"Tu ubicación"`.

Cerramos `locateDevice()` con el encuadre hacia el servicio más cercano, manejo de errores y los métodos `formatDistance`, `showNearbyService` y `applyFilters`:

```ts
        if (!this.drawingZone() && !this.hasZoneDraft() && !this.busy() && !this.relocating() && !this.zoneEdit()) {
          this.map.closePopup();
          const closest = this.nearbyServices()[0]?.location.location.coordinates;
          if (closest) {
            const bounds = L.latLngBounds([position, L.latLng(closest[1], closest[0])]);
            this.map.fitBounds(bounds, { maxZoom: 16, padding: [42, 42] });
          } else {
            this.map.setView(position, 16);
          }
        }
      },
      error => {
        if (this.destroyRef.destroyed) return;
        this.locating.set(false);
        this.locationError.set(error.code === 1
          ? 'Permite el acceso a tu ubicación en el navegador e inténtalo de nuevo.'
          : 'No se pudo obtener tu ubicación. Inténtalo de nuevo.');
      },
      { enableHighAccuracy: true, timeout: 10000, maximumAge: 30000 },
    );
  }

  protected formatDistance(meters: number): string {
    return meters < 1000 ? `${Math.round(meters)} m` : `${kilometers.format(meters / 1000)} km`;
  }

  protected showNearbyService(location: MapLocation): void {
    this.openPopup(location.location.coordinates, location);
    this.canvas().nativeElement.scrollIntoView({ block: 'nearest' });
  }

  protected applyFilters(filters: LocationFilters): void {
    if (this.loading() || this.busy() || this.drawingZone() || this.hasZoneDraft() || this.relocating() || this.zoneEdit()) return;
    this.requestedFilters = filters;
    this.load();
  }
```

`formatDistance()` convierte metros a kilómetros a partir de 1,000 m, y `showNearbyService()` enfoca y abre directamente el popup del punto elegido desde la lista de cercanos.

**Bloque 4: Sincronización de marcadores, popups dinámicos y reubicación de puntos**

Primero implementamos `syncMarkers()` y `upsertMarker()` para mantener sincronizados los marcadores coloreados por categoría:

```ts
  private syncMarkers(locations: MapLocation[]): void {
    const visibleIds = new Set(locations.map(location => location.id));
    for (const [id, { marker }] of this.markers) {
      if (visibleIds.has(id)) continue;
      marker.remove();
      this.markers.delete(id);
    }
    for (const location of locations) {
      if (this.markers.get(location.id)?.record !== location) this.upsertMarker(location);
    }
  }

  private upsertMarker(record: MapLocation): void {
    const [lng, lat] = record.location.coordinates;
    this.markers.get(record.id)?.marker.remove();
    const marker = L.marker([lat, lng], { icon: this.markerIcon, title: record.name, alt: record.name, bubblingMouseEvents: true })
      .on('click', event => {
        if (this.relocating()) return;
        L.DomEvent.stopPropagation(event);
        this.openPopup(record.location.coordinates, record);
      })
      .addTo(this.map);
    const element = marker.getElement();
    element?.setAttribute('aria-label', record.name);
    if (record.category?.color) {
      element?.style.setProperty('--location-marker-color', record.category.color);
    }
    this.markers.set(record.id, { marker, record });
  }
```

`syncMarkers()` solo retira marcadores eliminados y actualiza los modificados. `upsertMarker()` aplica el color de la categoría mediante la variable CSS `--location-marker-color`.

Enseguida definimos `openPopup()`, que crea dinámicamente `LocationPopupComponent` y suscribe sus eventos:

```ts
  private openPopup([lng, lat]: Coordinates, record: MapLocation | null): void {
    if (this.busy() || this.loading() || this.drawingZone() || this.hasZoneDraft() || this.relocating() || this.zoneEdit()) return;
    this.map.closePopup();
    if (record) this.focusLocation(lat, lng, 16);
    const component = this.popupHost().createComponent(LocationPopupComponent);
    component.setInput('record', record);
    component.setInput('coordinates', [lng, lat]);
    component.setInput('categories', this.categories());
    if (!record) component.instance.beginEdit();

    const popup = L.popup({ className: 'location-popup', maxHeight: 360, closeOnClick: false }).setLatLng([lat, lng]);
    component.instance.saved.subscribe(({ data, coordinates }) => this.save(data, coordinates, record, component));
    component.instance.closed.subscribe(() => this.map.closePopup(popup));
    component.instance.editStarted.subscribe(() => {
      const position = popup.getLatLng();
      if (position) this.focusLocation(position.lat, position.lng, 17);
    });
    component.instance.moveRequested.subscribe(() => {
      this.relocating.set(true);
      popup.getElement()?.style.setProperty('visibility', 'hidden');
    });
    if (record) component.instance.removed.subscribe(() => this.remove(record, component));
    this.mountPopup(popup, component, () => this.clearRelocation());
  }
```

Si `record` es `null` (clic en zona libre), el popup se abre directamente en modo edición (`beginEdit()`). Al pulsar **Cambiar ubicación**, el popup se oculta temporalmente mientras el usuario elige el nuevo punto.

A continuación implementamos el cierre de reubicación (`finishRelocation`, `clearRelocation`) y el montaje con `ResizeObserver` (`mountPopup`):

```ts
  protected finishRelocation(useCandidate: boolean): void {
    const active = this.activePopup;
    const candidate = this.candidate();
    if (!this.relocating() || !active || (useCandidate && !candidate)) return;
    const component = active.component.instance;
    if (useCandidate && component instanceof LocationPopupComponent) {
      component.selectedCoordinates.set(candidate);
    }
    this.clearRelocation();
    active.popup.getElement()?.style.removeProperty('visibility');
    active.popup.update();
    active.popup.getElement()?.querySelector<HTMLElement>('input')?.focus({ preventScroll: true });
  }

  private clearRelocation(): void {
    this.relocationMarker?.remove();
    this.relocationMarker = undefined;
    this.candidate.set(null);
    this.relocating.set(false);
  }
```

```ts
  private mountPopup(popup: L.Popup, component: ComponentRef<LocationPopupComponent | ZonePopupComponent>,
    onClose?: () => void): void {
    const content = component.location.nativeElement as HTMLElement;
    const observer = new ResizeObserver(() => {
      if (this.activePopup?.popup !== popup) return;
      const focused = document.activeElement;
      popup.update();
      if (focused instanceof HTMLElement && content.contains(focused)) {
        focused.focus({ preventScroll: true });
      }
    });
    this.activePopup = { popup, component, observer, onClose };
    component.changeDetectorRef.detectChanges();
    popup.setContent(content).openOn(this.map);
    const popupElement = popup.getElement();
    if (popupElement) {
      // Cancel can detach the popup before Leaflet inspects the click target.
      L.DomEvent.on(popupElement, 'click', L.DomEvent.stopPropagation);
      popupElement.querySelector('.leaflet-popup-close-button')?.setAttribute('aria-label', 'Cerrar ventana');
    }
    observer.observe(content);
  }
```

`mountPopup()` observa el tamaño del componente Angular mediante `ResizeObserver` para reposicionar el popup de Leaflet automáticamente cuando el contenido crece o se encoge, preservando el foco del campo activo.

**Bloque 5: Gestión completa de zonas poligonales (dibujo, consulta, edición y borrado)**

Primero activamos el modo de dibujo con Geoman (`toggleZoneDrawing`) y cargamos las zonas existentes (`loadZones`):

```ts
  protected toggleZoneDrawing(): void {
    if (this.drawingZone()) {
      this.map.pm.disableDraw();
      return;
    }
    this.map.closePopup();
    this.drawingZone.set(true);
    this.map.pm.enableDraw('Polygon', { allowSelfIntersection: false, snappable: false });
  }

  protected loadZones(): void {
    this.zonesLoading.set(true);
    this.zonesFailed.set(false);
    this.zonesApi.list().pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.zonesLoading.set(false)),
    ).subscribe({
      next: zones => {
        for (const zone of zones) this.addZone(zone);
        if (zones.length && !this.locations().length && !this.devicePosition()) {
          const bounds = L.featureGroup([...this.zoneLayers.values()]).getBounds();
          this.map.fitBounds(bounds, { maxZoom: 15, padding: [30, 30] });
        }
      },
      error: () => this.zonesFailed.set(true),
    });
  }
```

`toggleZoneDrawing()` habilita el trazado de polígonos sin auto-intersecciones y `loadZones()` renderiza todas las zonas guardadas en el mapa.

A continuación definimos `addZone()` y `openZoneDraft()` para dibujar capas GeoJSON y guardar nuevos polígonos:

```ts
  private addZone(zone: MapZone): void {
    this.zoneLayers.get(zone.id)?.remove();
    const layer = L.geoJSON(zone.area, { style: { color: zone.color, weight: 2, fillOpacity: .24 } })
      .on('click', (event: L.LeafletMouseEvent) => {
        if (this.drawingZone() || this.relocating() || this.zoneEdit()) return;
        L.DomEvent.stopPropagation(event);
        if (!this.busy() && !this.hasZoneDraft()) this.openZonePopup(zone, event.latlng);
      })
      .addTo(this.map);
    this.zoneLayers.set(zone.id, layer);
  }

  private openZoneDraft(layer: L.Polygon): void {
    const area = this.readPolygon(layer);
    if (!area) {
      layer.remove();
      return;
    }

    this.map.closePopup();
    this.hasZoneDraft.set(true);
    const position = layer.getBounds().getCenter();
    const component = this.popupHost().createComponent(ZonePopupComponent);
    const popup = L.popup({ className: 'location-popup', closeOnClick: false }).setLatLng(position);
    component.instance.closed.subscribe(() => this.map.closePopup(popup));
    component.instance.saved.subscribe(name => {
      this.mutate(this.zonesApi.create(name, area), component, zone => {
        this.addZone(zone);
        if (this.activePopup?.component === component) this.openZonePopup(zone, position);
      });
    });
    this.mountPopup(popup, component, () => {
      layer.remove();
      this.hasZoneDraft.set(false);
    });
  }
```

Al cerrar un polígono recién trazado, `openZoneDraft()` abre `ZonePopupComponent` en su centro geométrico para asignar un nombre y persistirlo con `zonesApi.create()`.

Enseguida agregamos `openZonePopup()`, `startZoneEdit()` y `enableZoneVertexEditing()` para consultar, eliminar o editar los vértices de una zona:

```ts
  private openZonePopup(zone: MapZone, position: L.LatLng): void {
    this.map.closePopup();
    const component = this.popupHost().createComponent(ZonePopupComponent);
    component.setInput('name', zone.name);
    const popup = L.popup({ className: 'location-popup' }).setLatLng(position);
    component.instance.editRequested.subscribe(() => this.startZoneEdit(zone));
    component.instance.removed.subscribe(() => {
      this.mutate(this.zonesApi.delete(zone.id), component, () => {
        this.zoneLayers.get(zone.id)?.remove();
        this.zoneLayers.delete(zone.id);
        if (this.activePopup?.component === component) this.map.closePopup(popup);
      });
    });
    this.mountPopup(popup, component);
  }

  private startZoneEdit(zone: MapZone): void {
    if (this.busy() || this.loading() || this.zoneEdit()) return;
    this.map.closePopup();
    this.zoneLayers.get(zone.id)?.remove();
    const rings = zone.area.coordinates.map(ring => ring.map(([lng, lat]) => L.latLng(lat, lng)));
    const draft = L.polygon(rings, { color: zone.color, weight: 2, fillOpacity: .24 }).addTo(this.map);
    this.zoneEditError.set('');
    this.zoneEdit.set({ zone, draft });
    this.map.fitBounds(draft.getBounds(), { maxZoom: 17, padding: [35, 35] });
    this.enableZoneVertexEditing(draft);
  }

  private enableZoneVertexEditing(draft: L.Polygon): void {
    draft.pm.enable({ allowSelfIntersection: false, snappable: false, removeLayerBelowMinVertexCount: false });
  }
```

`startZoneEdit()` reemplaza temporalmente la capa GeoJSON estática por un `L.polygon` editable con Geoman y acerca la cámara al polígono.

Por último definimos `cancelZoneEdit()`, `saveZoneEdit()`, `closeZoneEdit()` y `readPolygon()`:

```ts
  protected cancelZoneEdit(): void {
    const edit = this.zoneEdit();
    if (!edit || this.busy()) return;
    this.closeZoneEdit(edit.zone);
  }

  protected saveZoneEdit(value: string): void {
    const edit = this.zoneEdit();
    if (!edit || this.busy()) return;
    const name = value.trim();
    if (name.length < 3 || name.length > 80) {
      this.zoneEditError.set('Escribe un nombre de 3 a 80 caracteres.');
      return;
    }
    const area = this.readPolygon(edit.draft);
    if (!area) {
      this.zoneEditError.set('La zona debe conservar un polígono válido.');
      return;
    }

    this.zoneEditError.set('');
    this.busy.set(true);
    edit.draft.pm.disable();
    this.zonesApi.update(edit.zone.id, name, area).pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.busy.set(false)),
    ).subscribe({
      next: saved => this.closeZoneEdit(saved),
      error: (error: HttpErrorResponse) => {
        this.zoneEditError.set(error.error?.error?.message ?? 'No se pudo guardar la zona.');
        this.enableZoneVertexEditing(edit.draft);
      },
    });
  }
```

```ts
  private closeZoneEdit(zone: MapZone): void {
    const edit = this.zoneEdit();
    if (!edit) return;
    edit.draft.pm.disable();
    edit.draft.remove();
    this.zoneEdit.set(null);
    this.addZone(zone);
    const center = this.zoneLayers.get(zone.id)?.getBounds().getCenter();
    if (center) this.openZonePopup(zone, center);
  }

  private readPolygon(layer: L.Polygon): Polygon | null {
    const area = layer.toGeoJSON(false).geometry;
    if (area.type !== 'Polygon') return null;
    // MongoDB expects longitudes in [-180, 180], including in repeated world copies.
    return {
      type: 'Polygon',
      coordinates: area.coordinates.map(ring => ring.map(([lng, lat]) => [L.Util.wrapNum(lng, [-180, 180], true), lat])),
    };
  }
```

`readPolygon()` convierte la capa de Leaflet a GeoJSON y normaliza las longitudes al rango `[-180, 180]` requerido por los índices geoespaciales de MongoDB.

**Bloque 6: Enfoque de cámara y mutaciones genéricas (`save`, `remove`, `mutate`)**

Primero definimos `focusLocation()` para centrar el mapa dejando espacio para el popup, y `save()` para crear o actualizar una ubicación:

```ts
  private focusLocation(lat: number, lng: number, minimumZoom: number): void {
    const zoom = Math.max(this.map.getZoom(), minimumZoom);
    const point = this.map.project([lat, lng], zoom);
    // Leave room above the point for its popup.
    const offset = Math.min(this.map.getSize().y / 4, 130);
    const center = this.map.unproject(point.subtract([0, offset]), zoom);
    this.map.setView(center, zoom, { animate: false });
  }

  private save(data: LocationInput, coordinates: Coordinates, record: MapLocation | null,
    component: ComponentRef<LocationPopupComponent>): void {
    const request = record
      ? this.api.update(record.id, data, component.instance.selectedCoordinates() ?? undefined)
      : this.api.create(data, coordinates);
    this.mutate(request, component, saved => {
      if (this.activePopup?.component !== component) return;
      if (!this.locations().includes(saved)) {
        this.map.closePopup(this.activePopup.popup);
        return;
      }
      if (!record) {
        this.openPopup(saved.location.coordinates, saved);
        return;
      }
      component.setInput('record', saved);
      component.setInput('coordinates', saved.location.coordinates);
      component.instance.selectedCoordinates.set(null);
      component.instance.editing.set(false);
      const [longitude, latitude] = saved.location.coordinates;
      this.activePopup.popup.setLatLng([latitude, longitude]);
    });
  }
```

Al guardar una edición, si el punto fue reubicado también se mueve la posición del popup (`setLatLng`) y se regresa al modo lectura.

Finalmente agregamos `remove()` y el auxiliar genérico `mutate()`:

```ts
  private remove(record: MapLocation, component: ComponentRef<LocationPopupComponent>): void {
    this.mutate(this.api.delete(record.id), component, () => {
      if (this.activePopup?.component === component) this.map.closePopup(this.activePopup.popup);
    });
  }

  private mutate<T>(request: Observable<T>, component: ComponentRef<LocationPopupComponent | ZonePopupComponent>,
    success: (value: T) => void): void {
    if (this.busy() || this.loading()) return;
    this.busy.set(true);
    component.instance.busy.set(true);
    component.instance.error.set('');
    request.pipe(takeUntilDestroyed(this.destroyRef), finalize(() => {
      this.busy.set(false);
      if (this.activePopup?.component === component) component.instance.busy.set(false);
    })).subscribe({
      next: value => {
        this.busy.set(false);
        success(value);
      },
      error: (error: HttpErrorResponse) => {
        if (this.activePopup?.component === component) {
          component.instance.error.set(error.error?.error?.message ?? 'No se pudo completar la operación.');
        }
      },
    });
  }
}
```

`mutate()` coordina el estado `busy` entre el tablero y el popup activo, evitando clics repetidos y mostrando el mensaje de error devuelto por la API dentro del mismo popup.

---

### 3.8 Módulo de Solicitudes de Servicio (`features/requests/`)

El módulo de Solicitudes permite registrar, filtrar, editar y eliminar reportes o solicitudes de atención ciudadana, vinculando cada folio con una categoría, un punto de atención en el mapa y, opcionalmente, un profesional asignado.

#### `requests.service.ts`

Comando de Angular CLI para generar el servicio:

```bash
ng generate service features/requests/requests --skip-tests
```

Primero declaramos los catálogos de estados y prioridades de una solicitud de servicio:

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { map } from 'rxjs';
import { environment } from '../../../environments/environment';
import { NamedRecord } from '../directory/directory.service';

export const requestStatuses = {
  pendiente: 'Pendiente',
  en_proceso: 'En proceso',
  atendida: 'Atendida',
  cancelada: 'Cancelada',
};

export const requestPriorities = {
  baja: 'Baja',
  media: 'Media',
  alta: 'Alta',
  critica: 'Crítica',
};
```

Estos diccionarios vinculan las claves internas de la API con las etiquetas mostradas en formularios, filtros y tablas.

Enseguida definimos las interfaces `RequestInput`, `ServiceRequest` y `RequestFilters`:

```ts
export interface RequestInput {
  title: string;
  description: string;
  status: keyof typeof requestStatuses;
  priority: keyof typeof requestPriorities;
  contactName: string;
  contactPhone: string;
  category: string;
  location: string;
  professional: string | null;
}

export interface ServiceRequest extends Omit<RequestInput, 'category' | 'location' | 'professional'> {
  id: string;
  folio: string;
  category: NamedRecord | null;
  location: NamedRecord | null;
  professional: { id: string; fullName: string } | null;
  requestedBy: NamedRecord | null;
}

export interface RequestFilters {
  search: string;
  status: string;
  priority: string;
  category: string;
  location: string;
}
```

`ServiceRequest` extiende `RequestInput` reemplazando los identificadores de relaciones por los objetos poblados que entrega el backend, además de incluir el `folio` autogenerado.

Finalmente implementamos `RequestsService` con los métodos `list`, `listLocations`, `save` y `delete`:

```ts
interface ApiResponse<T> {
  data: T;
}

@Injectable({ providedIn: 'root' })
export class RequestsService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiUrl}/service-requests`;

  list(filters: RequestFilters) {
    const params = Object.fromEntries(Object.entries(filters).filter(([, value]) => value));
    return this.http.get<ApiResponse<ServiceRequest[]>>(this.url, { params }).pipe(
      map(response => response.data),
    );
  }

  listLocations() {
    return this.http.get<ApiResponse<NamedRecord[]>>(`${environment.apiUrl}/locations`).pipe(
      map(response => response.data),
    );
  }

  save(id: string | null, data: RequestInput) {
    return id ? this.http.patch(`${this.url}/${id}`, data) : this.http.post(this.url, data);
  }

  delete(id: string) {
    return this.http.delete(`${this.url}/${id}`);
  }
}
```

En `list(filters)`, se eliminan los campos vacíos antes de enviar los parámetros *query string* a `/api/service-requests`. `save()` alterna entre `PATCH` (edición) y `POST` (alta).

#### `requests-admin-page.component.ts`

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/requests/requests-admin-page --flat --skip-tests
```

Primero declaramos las importaciones, el validador `textLength` y las señales de estado del componente:

```ts
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AbstractControl, FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Observable, finalize, forkJoin } from 'rxjs';
import { countryDialCodes, getDialPrefix, keepPhoneDigits, splitPhone, validatePhoneLength } from '../../shared/forms/phone';
import { DirectoryService, NamedRecord, Professional } from '../directory/directory.service';
import { RequestFilters, RequestInput, RequestsService, ServiceRequest, requestPriorities, requestStatuses } from './requests.service';

function textLength(min: number, max: number) {
  return (control: AbstractControl<string>) => {
    const length = control.value.trim().length;
    return length >= min && length <= max ? null : { textLength: true };
  };
}

@Component({
  imports: [ReactiveFormsModule],
  templateUrl: './requests-admin-page.component.html',
  styleUrl: './requests-admin-page.component.css',
})
export class RequestsAdminPageComponent {
  private readonly api = inject(RequestsService);
  private readonly directory = inject(DirectoryService);
  private readonly forms = inject(FormBuilder).nonNullable;
  private readonly destroyRef = inject(DestroyRef);
```

Enseguida definimos las señales de catálogos, opciones de estado/prioridad y los dos formularios reactivos (`filters` y `editor`):

```ts
  protected readonly categories = signal<NamedRecord[]>([]);
  protected readonly locations = signal<NamedRecord[]>([]);
  protected readonly professionals = signal<Professional[]>([]);
  protected readonly requests = signal<ServiceRequest[]>([]);
  protected readonly editingId = signal<string | null>(null);
  protected readonly loading = signal(false);
  protected readonly busy = signal(false);
  protected readonly catalogFailed = signal(false);
  protected readonly listFailed = signal(false);
  protected readonly dialCodes = countryDialCodes;
  protected readonly legacyDialCode = signal<string | null>(null);
  protected readonly statuses = requestStatuses;
  protected readonly priorities = requestPriorities;
  protected readonly statusOptions = Object.keys(requestStatuses) as RequestInput['status'][];
  protected readonly priorityOptions = Object.keys(requestPriorities) as RequestInput['priority'][];

  protected readonly filters = this.forms.group({ search: '', status: '', priority: '', category: '', location: '' });
  private appliedFilters: RequestFilters = this.filters.getRawValue();
```

```ts
  protected readonly editor = this.forms.group({
    title: this.forms.control('', textLength(4, 90)),
    description: this.forms.control('', textLength(10, 300)),
    status: this.forms.control<RequestInput['status']>('pendiente'),
    priority: this.forms.control<RequestInput['priority']>('media'),
    contactName: this.forms.control('', textLength(3, 80)),
    phoneCountry: 'MX',
    phone: ['', [Validators.required, Validators.pattern(/^[0-9]+$/)]],
    category: ['', Validators.required],
    location: ['', Validators.required],
    professional: '',
  }, { validators: validatePhoneLength });

  constructor() {
    this.load();
  }
```

El formulario `editor` establece por defecto `status: 'pendiente'`, `priority: 'media'` y `phoneCountry: 'MX'`, aplicando la validación de longitud telefónica `validatePhoneLength`.

A continuación implementamos la carga de catálogos (`load`), el filtrado (`applyFilters`, `clearFilters`) y la consulta de solicitudes (`loadRequests`):

```ts
  protected load(): void {
    this.loading.set(true);
    this.catalogFailed.set(false);
    forkJoin({
      categories: this.directory.list('categories'),
      locations: this.api.listLocations(),
      professionals: this.directory.list('professionals'),
    }).pipe(takeUntilDestroyed(this.destroyRef)).subscribe({
      next: ({ categories, locations, professionals }) => {
        this.categories.set(categories);
        this.locations.set(locations);
        this.professionals.set(professionals);
        this.loadRequests();
      },
      error: () => {
        this.catalogFailed.set(true);
        this.loading.set(false);
      },
    });
  }
```

```ts
  protected applyFilters(): void {
    const values = this.filters.getRawValue();
    this.appliedFilters = { ...values, search: values.search.trim() };
    this.loadRequests();
  }

  protected clearFilters(): void {
    this.filters.reset();
    this.applyFilters();
  }

  protected loadRequests(): void {
    this.loading.set(true);
    this.listFailed.set(false);
    this.api.list(this.appliedFilters).pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.loading.set(false)),
    ).subscribe({
      next: requests => this.requests.set(requests),
      error: () => this.listFailed.set(true),
    });
  }
```

`load()` obtiene en paralelo categorías, puntos de atención y profesionales y, al finalizar, ejecuta `loadRequests()`.

Enseguida agregamos la precarga de edición (`edit`), limpieza (`reset`) y sanitización de teléfono (`keepPhoneDigits`):

```ts
  protected edit(request: ServiceRequest, title: HTMLInputElement): void {
    this.editingId.set(request.id);
    const { legacyDialCode, ...phoneFields } = splitPhone(request.contactPhone);
    this.legacyDialCode.set(legacyDialCode);
    this.editor.reset({
      title: request.title,
      description: request.description,
      status: request.status,
      priority: request.priority,
      contactName: request.contactName,
      ...phoneFields,
      category: request.category?.id ?? '',
      location: request.location?.id ?? '',
      professional: request.professional?.id ?? '',
    });
    title.focus();
  }

  protected reset(): void {
    this.editingId.set(null);
    this.legacyDialCode.set(null);
    this.editor.reset();
  }

  protected keepPhoneDigits(event: Event): void {
    keepPhoneDigits(event, this.editor.controls.phone);
  }
```

Al pulsar **Editar**, `edit()` separa la lada con `splitPhone()`, carga todos los campos en el formulario superior y enfoca automáticamente el input del título.

Por último definimos `save()`, `remove()` y el auxiliar `mutate()`:

```ts
  protected save(): void {
    this.editor.markAllAsTouched();
    if (this.busy() || this.loading() || this.editor.invalid) return;

    const { title, description, contactName, phoneCountry, phone, professional, ...fields } = this.editor.getRawValue();
    this.mutate(this.api.save(this.editingId(), {
      ...fields,
      title: title.trim(),
      description: description.trim(),
      contactName: contactName.trim(),
      contactPhone: getDialPrefix(phoneCountry) + phone,
      professional: professional || null,
    }), () => this.reset());
  }

  protected remove(request: ServiceRequest): void {
    if (this.busy() || !window.confirm(`¿Eliminar la solicitud «${request.folio}»?`)) return;
    this.mutate(this.api.delete(request.id), () => {
      if (this.editingId() === request.id) this.reset();
    });
  }

  private mutate(request: Observable<unknown>, onSuccess: () => void): void {
    this.busy.set(true);
    request.pipe(
      takeUntilDestroyed(this.destroyRef),
      finalize(() => this.busy.set(false)),
    ).subscribe({
      next: () => {
        onSuccess();
        this.loadRequests();
      },
      error: () => {}, // El interceptor muestra el mensaje de la API.
    });
  }
}
```

Tras cada creación, edición o eliminación exitosa, `mutate()` recarga la tabla respetando `appliedFilters`. Los errores HTTP se muestran automáticamente mediante `authInterceptor`.

#### `requests-admin-page.component.html`

Primero abrimos el encabezado, el aviso de fallo de catálogos y los campos de identificación y contacto del formulario **Nueva solicitud / Editar solicitud**:

```html
<h1>Solicitudes de servicio</h1>

@if (catalogFailed()) {
  <p role="alert">No se pudieron cargar las categorías, los puntos de atención o los profesionales.</p>
  <button type="button" (click)="load()">Reintentar</button>
} @else {
  <section class="panel" aria-labelledby="request-editor">
    <h2 id="request-editor">{{ editingId() ? 'Editar solicitud' : 'Nueva solicitud' }}</h2>
    <form [formGroup]="editor" (ngSubmit)="save()">
      <fieldset [disabled]="loading() || busy()">
        <label>Título <input #titleInput formControlName="title" required maxlength="90"></label>
        <label>Contacto <input formControlName="contactName" required maxlength="80"></label>
        <label>Lada internacional
          <select formControlName="phoneCountry">
            @for (option of dialCodes; track option.country) {
              <option [value]="option.country">{{ option.name }} ({{ option.dialCode }})</option>
            }
            @if (legacyDialCode() === '') {
              <option value="">Sin lada internacional (número guardado)</option>
            } @else if (legacyDialCode() === '+') {
              <option value="+">Número internacional guardado (+)</option>
            }
          </select>
        </label>
```

La referencia `#titleInput` permite enfocar el campo de título desde TypeScript al editar una fila de la tabla.

Enseguida agregamos teléfono, descripción, categoría, punto de atención y profesional:

```html
        <label>Teléfono de contacto
          <input type="tel" inputmode="numeric" autocomplete="tel-national"
            formControlName="phone" required (input)="keepPhoneDigits($event)">
        </label>
        <label class="wide">Descripción <textarea formControlName="description" required maxlength="300" rows="3"></textarea></label>
        <label>Categoría
          <select formControlName="category" required>
            <option value="" disabled>Selecciona una categoría</option>
            @for (category of categories(); track category.id) {
              <option [value]="category.id">{{ category.name }}</option>
            }
          </select>
        </label>
        <label>Punto de atención
          <select formControlName="location" required>
            <option value="" disabled>Selecciona un punto</option>
            @for (location of locations(); track location.id) {
              <option [value]="location.id">{{ location.name }}</option>
            }
          </select>
        </label>
        <label>Profesional
          <select formControlName="professional">
            <option value="">Sin asignar</option>
            @for (professional of professionals(); track professional.id) {
              <option [value]="professional.id">{{ professional.fullName }}</option>
            }
          </select>
        </label>
```

Categoría y punto de atención son obligatorios, mientras que la asignación de profesional es opcional (`Sin asignar`).

A continuación agregamos los selectores de estado y prioridad:

```html
        <label>Estado
          <select formControlName="status">
            @for (status of statusOptions; track status) {
              <option [value]="status">{{ statuses[status] }}</option>
            }
          </select>
        </label>
        <label>Prioridad
          <select formControlName="priority">
            @for (priority of priorityOptions; track priority) {
              <option [value]="priority">{{ priorities[priority] }}</option>
            }
          </select>
        </label>
        @if (!loading() && (!categories().length || !locations().length)) {
          <p class="wide">Para registrar una solicitud debe existir al menos una categoría y un punto de atención.</p>
        }
```

Y cerramos el formulario del editor con los mensajes de validación y los botones **Crear/Guardar** y **Cancelar**:

```html
        @if (editor.touched && editor.invalid) {
          <ul class="wide alert" aria-label="Campos por corregir">
            @if (editor.controls.title.invalid) { <li>Título de 4 a 90 caracteres.</li> }
            @if (editor.controls.description.invalid) { <li>Descripción de 10 a 300 caracteres.</li> }
            @if (editor.controls.contactName.invalid) { <li>Nombre de contacto de 3 a 80 caracteres.</li> }
            @if (editor.controls.phone.invalid) {
              <li>Escribe el teléfono de contacto usando solo dígitos.</li>
            } @else if (editor.hasError('phoneLength')) {
              <li>El teléfono completo debe tener entre 10 y 15 caracteres, incluida la lada y el signo + si corresponde.</li>
            }
            @if (editor.controls.category.invalid) { <li>Selecciona una categoría.</li> }
            @if (editor.controls.location.invalid) { <li>Selecciona un punto de atención.</li> }
          </ul>
        }
        <div class="wide actions">
          <button type="submit" [disabled]="!categories().length || !locations().length">
            {{ editingId() ? 'Guardar cambios' : 'Crear solicitud' }}
          </button>
          @if (editingId()) {
            <button class="secondary" type="button" (click)="reset()">Cancelar</button>
          }
        </div>
      </fieldset>
    </form>
  </section>
```

Al estar editando (`editingId()`), se muestra el botón **Cancelar** para limpiar el formulario y volver al modo de nueva solicitud.

Debajo abrimos la sección **Solicitudes registradas** con el formulario de filtros combinados (búsqueda, estado, prioridad, categoría y punto de atención):

```html
  <section class="panel" aria-labelledby="request-list">
    <h2 id="request-list">Solicitudes registradas</h2>
    <form [formGroup]="filters" (ngSubmit)="applyFilters()">
      <fieldset [disabled]="loading() || busy()">
        <label class="wide">Buscar <input type="search" formControlName="search" placeholder="Folio, título, descripción o contacto"></label>
        <label>Estado
          <select formControlName="status">
            <option value="">Todos</option>
            @for (status of statusOptions; track status) {
              <option [value]="status">{{ statuses[status] }}</option>
            }
          </select>
        </label>
        <label>Prioridad
          <select formControlName="priority">
            <option value="">Todas</option>
            @for (priority of priorityOptions; track priority) {
              <option [value]="priority">{{ priorities[priority] }}</option>
            }
          </select>
        </label>
```

```html
        <label>Categoría
          <select formControlName="category">
            <option value="">Todas</option>
            @for (category of categories(); track category.id) {
              <option [value]="category.id">{{ category.name }}</option>
            }
          </select>
        </label>
        <label>Punto de atención
          <select formControlName="location">
            <option value="">Todos</option>
            @for (location of locations(); track location.id) {
              <option [value]="location.id">{{ location.name }}</option>
            }
          </select>
        </label>
        <div class="wide actions">
          <button type="submit">Aplicar filtros</button>
          <button class="secondary" type="button" (click)="clearFilters()">Limpiar filtros</button>
        </div>
      </fieldset>
    </form>
```

Finalmente renderizamos los estados de carga/error y la tabla responsiva de solicitudes:

```html
    @if (loading()) {
      <p role="status">Cargando solicitudes…</p>
    } @else if (listFailed()) {
      <p role="alert">No se pudo cargar la lista de solicitudes.</p>
      <button type="button" [disabled]="busy()" (click)="loadRequests()">Reintentar</button>
    } @else if (requests().length) {
      <div class="table-scroll" tabindex="0" role="region" aria-labelledby="request-list">
        <table aria-labelledby="request-list">
          <thead>
            <tr><th>Solicitud</th><th>Categoría</th><th>Punto de atención</th><th>Profesional</th>
              <th>Solicitante</th><th>Estado</th><th>Prioridad</th><th>Acciones</th></tr>
          </thead>
          <tbody>
            @for (request of requests(); track request.id) {
              <tr>
                <th scope="row">{{ request.title }}<small>{{ request.folio }}</small></th>
                <td>{{ request.category?.name ?? 'Sin categoría' }}</td>
                <td>{{ request.location?.name ?? 'Sin punto asignado' }}</td>
                <td>{{ request.professional?.fullName ?? 'Sin asignar' }}</td>
                <td>{{ request.requestedBy?.name ?? 'Usuario no disponible' }}</td>
                <td>{{ statuses[request.status] }}</td>
                <td>{{ priorities[request.priority] }}</td>
                <td><div class="actions">
                  <button class="secondary" type="button" [disabled]="busy()" (click)="edit(request, titleInput)">Editar</button>
                  <button class="danger" type="button" [disabled]="busy()" (click)="remove(request)">Eliminar</button>
                </div></td>
              </tr>
            }
          </tbody>
        </table>
      </div>
    } @else {
      <p role="status">No hay solicitudes para los filtros seleccionados.</p>
    }
  </section>
}
```

Cada fila muestra el título acompañado del folio generado por el servidor, todas sus relaciones, estado, prioridad y los botones **Editar** y **Eliminar**.

#### `requests-admin-page.component.css`

Primero definimos la estructura de paneles y la rejilla adaptable de los formularios:

```css
h1 { margin: 0 0 1rem; }
h2 { margin: 0 0 1rem; font-size: 1.2rem; }
.panel + .panel, .table-scroll { margin-top: 1rem; }
fieldset {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: .85rem;
  border: 0;
  padding: 0;
  margin: 0;
  min-inline-size: 0;
}
.wide { grid-column: 1 / -1; }
label { display: grid; gap: .25rem; align-content: start; min-width: 0; }
```

Y cerramos con los estilos de entradas, estados inválidos, botones de acción y tabla responsiva:

```css
input, select, textarea {
  width: 100%;
  min-height: 2.5rem;
  padding: .4rem .55rem;
  border: 1px solid var(--input-border);
  border-radius: .5rem;
  background: var(--background);
  color: var(--text);
  font: inherit;
}
.ng-invalid.ng-touched:is(input, select, textarea) { border-color: var(--alert); }
textarea { resize: vertical; }
.actions { display: flex; flex-wrap: wrap; gap: .5rem; }
.secondary, .danger { background: var(--background); border: 1px solid var(--border); }
.danger, .alert { color: color-mix(in srgb, var(--alert) 75%, var(--text)); }
.table-scroll { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; text-align: left; }
th, td { padding: .65rem; border-bottom: 1px solid var(--border); vertical-align: top; }
thead { background: var(--background); }
td:last-child { min-width: 11rem; }
small { display: block; font-weight: normal; }
```

La hoja de estilos mantiene coherencia visual con Directorio: utiliza un grid responsivo para los campos del editor y de los filtros, resalta errores de validación en bordes con `.ng-invalid.ng-touched` y encapsula la tabla en `.table-scroll`.

---

### 3.9 Componente Auxiliar (`features/pending-page.component.ts`)

Comando de Angular CLI para generar el componente:

```bash
ng generate component features/pending-page --inline-template --inline-style --flat --skip-tests
```

```ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  template: `
    <section class="panel">
      <h1>{{ heading }}</h1>
      <p>{{ description }}</p>
      <p>Vista en desarrollo.</p>
    </section>
  `,
})
export class PendingPageComponent {
  private readonly data = inject(ActivatedRoute).snapshot.data;
  protected readonly heading = this.data['heading'];
  protected readonly description = this.data['description'];
}
```

`PendingPageComponent` es una vista genérica de marcador de posición (*placeholder*) que lee `heading` y `description` desde los metadatos `data` de `ActivatedRoute`, útil durante el desarrollo incremental para reservar futuras rutas en `app.routes.ts`.

---

## 4. EJECUCIÓN DEL PROYECTO

Una vez creados todos los archivos dentro de la carpeta `frontend/`, verificamos que las dependencias estén instaladas y ejecutamos el servidor de desarrollo o la compilación de producción.

### Comandos de arranque

Desde la raíz de `frontend/` (donde se ubica `package.json`):

```bash
# Instalar dependencias (si se clonó el repositorio)
npm install

# Modo de desarrollo con recarga automática en http://localhost:4200
npm start
# (equivalente a: ng serve)

# Compilación optimizada para producción en dist/sos-geo/
npm run build
# (equivalente a: ng build)
```

Al ejecutar `npm start`, Angular CLI aplica `environment.development.ts` (conectando contra `http://localhost:3000/api`) y levanta la aplicación en `http://localhost:4200/`. Al ejecutar `npm run build`, genera el paquete estático listo para desplegar en producción (como en `https://sosgeo.neotechmo.top/`) apuntando a `/api`.

---

## 5. RESULTADOS

A continuación presentamos evidencia visual de las pruebas funcionales realizadas sobre el despliegue en `https://sosgeo.neotechmo.top/`, correspondientes a cada módulo documentado:

### Pantalla principal e Inicio de sesión (`/auth`)
![Redirección inicial a login](./Pantalla%20principal/Redireccion%20inicial%20a%20login.png)
![Validación de campos vacíos en login](./Pantalla%20principal/Validacion%20campos%20vacios%20login.png)
![Vista de registro y validación](./Pantalla%20principal/Registro%20vista%20y%20validacion%20campos%20vacios.png)
![Inicio de sesión exitoso](./Pantalla%20principal/Inicio%20de%20sesion%20exitoso.png)

### Mapa Interactivo y Zonas (`/map`)
![Vista inicial del mapa y tabla de ubicaciones](./Mapa/Vista%20inicial%20mapa%20y%20tabla%20ubicaciones.png)
![Filtros de búsqueda y categoría](./Mapa/Filtros%20de%20busqueda%20y%20categoria.png)
![Formulario de nueva ubicación en el mapa](./Mapa/Apertura%20formulario%20nueva%20ubicacion.png)
![Cierre de polígono y formulario de nueva zona](./Mapa/Cierre%20de%20poligono%20y%20formulario%20nueva%20zona.png)

### Directorio — Categorías y Profesionales (`/directory`)
![Vista inicial de categorías](./Directorio%20-%20Categorias/Vista%20inicial%20directorio%20categorias.png)
![Modal de nueva categoría](./Directorio%20-%20Categorias/Modal%20nueva%20categoria.png)
![Vista de profesionales](./Directorio%20-%20Profesionales/Vista%20pestana%20profesionales.png)
![Modal de nuevo profesional](./Directorio%20-%20Profesionales/Modal%20nuevo%20profesional.png)

### Solicitudes de servicio (`/requests`)
![Vista inicial de solicitudes](./Solicitudes/Vista%20inicial%20solicitudes.png)
![Filtros combinados en solicitudes](./Solicitudes/Filtros%20combinados%20en%20solicitudes.png)

### Cierre de sesión y seguridad de rutas
![Cierre de sesión y redirección a login](./Cierre%20de%20sesion/Cerrar%20sesion%20redireccion%20a%20login.png)

---

## 6. CONCLUSIONES

Con el desarrollo y documentación del frontend de **S.O.S. Geo** logramos consolidar una aplicación web georreferenciada moderna, modular y totalmente reactiva sobre **Angular 21**. La adopción de componentes *standalone*, detección de cambios *zoneless* y **Signals** nos permitió mantener sincronizados en tiempo real los marcadores de Leaflet, los filtros de búsqueda, el cálculo de servicios cercanos al GPS del usuario y la tabla de ubicaciones sin recargas innecesarias.

Separar la arquitectura en `core/` (autenticación, guardia de rutas, interceptor HTTP y notificaciones globales), `shared/` (navegación, *toasts* y utilidades telefónicas internacionales) y `features/` (autenticación, mapa/zonas, directorio y solicitudes) garantiza que el código sea fácil de mantener, escalar y replicar paso a paso. Asimismo, la integración de **Leaflet** con **Leaflet-Geoman** y el estándar **GeoJSON** asegura una comunicación limpia y precisa con el backend para el ciclo completo CRUD tanto de puntos de atención como de polígonos de cobertura.
