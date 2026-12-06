# GimnasioAdmin

## Practica 24

### ¿Cuáles son los tres requisitos de una PWA y qué hace cada uno?

El manifiesto, el service worker y HTTPS. El manifiesto es un JSON con el nombre, los íconos y los colores, y le dice al navegador cómo mostrar la app al instalarla. El service worker guarda archivos en caché para que la app abra sin internet, y HTTPS es necesario porque sin conexión segura el navegador no registra el service worker, aunque en `localhost` sí deja probarlo.

### ¿Qué archivos generó vite-plugin-pwa en dist/ y para qué sirve cada uno?

`manifest.webmanifest` es el bloque `manifest` del `vite.config.ts` convertido en JSON. `sw.js` es el service worker con la lista de archivos que se guardan al instalar y las reglas de caché para la API, y `registerSW.js` es el que registra el service worker cuando abre la página.

### ¿Por qué las clases usan NetworkFirst y las imágenes CacheFirst?

Porque las clases cambian, por ejemplo los lugares disponibles, entonces primero se piden a la red y solo si no hay conexión se usa lo guardado. Las imágenes casi nunca cambian, entonces conviene tomarlas de la caché y no volver a descargarlas, así cargan más rápido y se ahorran datos.

### ¿Qué diferencia hay entre una PWA y una aplicación híbrida?

Una PWA es una página web que se instala desde el navegador, sin tienda de aplicaciones, y corre en el mismo navegador. Una aplicación híbrida también se hace con tecnologías web, pero se empaqueta como app nativa, con herramientas como Capacitor, y se publica en la tienda. Por eso la híbrida tiene más acceso al teléfono, y la PWA solo usa lo que el navegador permite, como compartir y vibrar.

### ¿Por qué en npm run dev no hay service worker?

Porque el service worker guarda los archivos en caché, y mientras se programa eso estorba: los cambios en el código no se verían hasta borrar la caché. Por eso `vite-plugin-pwa` solo lo genera en `npm run build`, y para probarlo se usa `npm run preview`.

## Practica 23

### ¿Qué diferencia hay entre un signal y un Observable?

Un signal siempre tiene un valor y se puede leer cuando sea con paréntesis, por ejemplo `cargando()`. Un Observable no guarda un valor, va mandando valores con el tiempo y para recibirlos hay que suscribirse. Por eso uso `toSignal`, para convertir el resultado de la búsqueda en signal y poder leerlo en la plantilla.

### ¿Qué problema evita switchMap y qué pasaría con mergeMap?

`switchMap` cancela la petición anterior cuando llega una búsqueda nueva, entonces solo se queda con la respuesta del último texto. Con `mergeMap` todas las peticiones seguirían vivas y las respuestas podrían llegar en desorden, por ejemplo la de `f` después de la de `fuerza`, y en pantalla se quedaría un resultado viejo.

### ¿Qué pasa si se quita catchError y la API se apaga?

El error llega hasta el tubo del `BehaviorSubject` y lo termina, porque un Observable que falla ya no manda más valores. La búsqueda dejaría de funcionar aunque la API vuelva a prenderse, y habría que recargar la página. Con `catchError` el error se convierte en un resultado normal con el mensaje y el tubo sigue funcionando.

## Practica 22

### Si el formulario ya valida, ¿por qué también valida el servidor?

Porque las validaciones del formulario solo corren en el navegador y se pueden saltar, por ejemplo mandando la petición directo sin usar la página. El servidor es el que protege los datos, entonces tiene que validar siempre. Las del formulario sirven para avisarle rápido al usuario sin hacer una petición.

### ¿Por qué httpResource para leer y HttpClient para crear, editar y eliminar?

`httpResource` pide los datos solo y los vuelve a pedir si cambia algo de lo que depende, por eso lo uso para leer el catálogo. Crear, editar y eliminar son acciones que pasan una vez cuando el usuario da clic, no datos que deba tener cargados, entonces ahí uso `HttpClient` y llamo `subscribe()` cuando quiero mandar la petición.

### ¿Qué pasa si se olvida el subscribe()?

La petición nunca se manda. Los observables de `HttpClient` no hacen nada hasta que alguien se suscribe, entonces el botón se vería normal pero el servidor no recibiría nada.

### ¿A qué pieza de React corresponden las rutas hijas (children), el interceptor y el guardia?

Las rutas hijas (`children`) corresponden a las rutas anidadas con `<Outlet />` de React Router, el panel es el layout y las páginas se pintan en su `router-outlet`. El interceptor corresponde al interceptor de Axios de la práctica 16, y el guardia a la ruta protegida (`<RutaProtegida>`) de la práctica 17.

### ¿Cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?

El guardia se ejecuta cada vez que el router intenta entrar a una ruta, no todo el tiempo. Por eso `salir()` tiene que navegar a `/login`: si solo borrara la sesión, la página se quedaría igual porque no hubo una navegación nueva y el guardia no se revisaría.

### ¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?

Por el `id`. La ruta `clases/:id/editar` le pasa el `id` al formulario como input y la de `clases/nueva` no le pasa nada. En `guardar()` reviso si hay `id`: si existe llamo a `actualizar()` (PATCH) y si no a `crear()` (POST), y lo demás del código es igual.

### ¿Por qué el estado del formulario no se puede observar con un computed()?

Porque un `computed()` solo se vuelve a calcular cuando cambia un signal que usa, y el estado del formulario (`dirty`, `valid`, `touched`) no es un signal, es una propiedad que Angular cambia por dentro. Entonces el `computed` no se enteraría de los cambios y se quedaría con el primer valor.

### ¿Qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?

`canActivate` se revisa al entrar a una ruta y `canDeactivate` al salir de ella. La guarda de salida solo funciona cuando el router navega dentro de la aplicación, entonces no cubre cerrar la pestaña, recargar la página ni escribir otra dirección en el navegador.

## Practica 21

### ¿Qué pieza de React Router corresponde a router-outlet, a routerLink y a routerLinkActive?

`router-outlet` corresponde a `<Outlet />`, `routerLink` a `<Link>` y `routerLinkActive` a `<NavLink>`.

### ¿Por qué la ruta comodín (**) va al final y la ruta vacía necesita pathMatch: 'full'?

Porque Angular usa la primera ruta que coincide, en el orden en que las escribí. `**` coincide con cualquier URL, entonces si va antes tapa a las demás. La ruta vacía necesita `pathMatch: 'full'` porque por defecto compara solo el principio de la URL, y una ruta vacía es el principio de todas, entonces redirigiría todas las páginas a `/clases`.

### ¿Dónde vive el valor de un campo en un formulario reactivo y en qué se diferencia del useState de React?

Vive en el `FormControl` de cada campo, por ejemplo `f.nombre.value`. A diferencia de `useState`, no tengo que crear la variable ni actualizarla con un `onChange`, porque Angular la actualiza solo cuando se escribe en el campo.

### ¿Qué regresa un validador propio cuando el valor es válido y cuando no, y cómo se relaciona con hasError?

Regresa `null` si el valor es válido y un objeto con el nombre del error si no lo es, en mi caso `{ multiploDe: { n, valor } }`. `hasError('multiploDe')` busca ese nombre en los errores del control, por eso tiene que ser el mismo que puse en el validador.

### ¿Qué cambió en el servicio del catálogo y por qué ningún componente se enteró?

Las clases dejaron de ser un `signal` con los datos del archivo local y ahora salen de un `httpResource` que pide `GET /clases`. Ningún componente se enteró porque el servicio sigue dando `visibles`, `minutosTotales`, `clasesLargas`, `filtrar` y `seleccionar` igual que antes.

### ¿Por qué no hizo falta iniciar sesión para leer el catálogo?

Porque `GET /clases` tiene el decorador `@Publico()` en el backend, entonces cualquiera puede ver el catálogo sin cuenta.

## Practica 20

### ¿Qué diferencia hay entre un signal y un computed, y cuál se parece a useState y cuál a useMemo?

Un `signal` guarda un valor que se puede cambiar con `set()` o `update()`, como `categoria` y `seleccionada` en mi servicio. Un `computed` se calcula a partir de otros signals y no se puede modificar a mano, solo se vuelve a calcular cuando cambia alguno de los que usa. `signal` equivale a `useState` y `computed` a `useMemo`, solo que en Angular no se escribe el arreglo de dependencias porque las detecta solo.

### ¿Qué pasa si el filtro hace new Catalogo() en lugar de inject(Catalogo)?

Se crea una copia nueva del servicio solo para el filtro. Los botones cambian la categoría de esa copia, pero el tablero sigue leyendo el `Catalogo` que le da Angular con `inject()`, entonces la lista no se filtra. Con `inject(Catalogo)` los dos componentes usan la misma instancia, por eso comparten el estado.

## Practica 19

### ¿Qué archivo de Angular hace el papel de main.tsx, de App.tsx y de vite.config.ts?

`main.tsx` equivale a `src/main.ts`, porque ahí se inicia la aplicación con `bootstrapApplication(App, appConfig)`. `App.tsx` equivale a `src/app/app.ts`, que es el componente raíz y junto con `app.html` y `app.css` forma lo que se ve en pantalla. `vite.config.ts` equivale a `angular.json`, donde se configuran el build, los estilos globales y la carpeta `public`.

### ¿Por qué clase() lleva paréntesis y para qué sirve track?

`clase` se crea con `input.required<Clase>()`, y eso devuelve un signal, no la clase directamente, sin paréntesis estaría usando el signal y no la clase, entonces `nombre` no existiría.

`track` le dice a Angular cómo identificar cada elemento del `@for`, en mi caso con `track clase.id`. Así, cuando la lista cambia, reutiliza las tarjetas que ya existen en lugar de crearlas todas de nuevo. 

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 22.2.6.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
