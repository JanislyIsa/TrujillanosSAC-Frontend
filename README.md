# TrujillanosSAC — Frontend SPA

**Angular 22.2.4** · **TypeScript 6.0.3** · **RxJS 7.8.2**

Aplicación web de El Trujillano. Los clientes consultan el catálogo y hacen pedidos en la tienda. El personal gestiona inventario y compras desde la intranet. Los proveedores tienen un portal para consultar solicitudes, enviar cotizaciones y cargar facturas. Las tres áreas comparten el inicio de sesión y consumen la [API REST de TrujillanosSAC](https://github.com/JanislyIsa/TrujillanosSAC).

| Dato | Información |
| --- | --- |
| Equipo | E13. Nómina oficial pendiente. El historial de Git registra aportes de JanislyIsa y Jesus Quezada en inventario, Ruben Orlando en compras y EstebanHub07 en tienda, autenticación e integración. |
| Curso | Lenguaje de Programación II · Ciclo IV · 2026-2 |
| Docente | Benjamin David Reyna Barreto |
| Versión | `1.0.0`, declarada en [package.json](package.json). |

## Capturas

Pantallas del build local del 24/11/2026. Los productos y precios del catálogo se simularon para la comprobación de interfaz.

| Inicio de sesión | Catálogo de prueba |
| --- | --- |
| ![Formulario de inicio de sesión](docs/capturas/login.png) | ![Listado de productos con filtros por categoría](docs/capturas/catalogo-prueba.png) |

La revisión de inventario del 03/11/2026 también dejó estas capturas en el repositorio del backend.

| Pantalla | Evidencia |
| --- | --- |
| Edición de un producto en escritorio | [Ver captura](https://github.com/JanislyIsa/TrujillanosSAC/blob/main/docs/inventario/capturas/editar-producto.jpg) |
| Registro de un producto en móvil | [Ver captura](https://github.com/JanislyIsa/TrujillanosSAC/blob/main/docs/inventario/capturas/registro-movil.jpg) |
| Consulta de stock | [Ver captura](https://github.com/JanislyIsa/TrujillanosSAC/blob/main/docs/inventario/stock-revisado.png) |
| Panel de inventario | [Ver captura](https://github.com/JanislyIsa/TrujillanosSAC/blob/main/docs/inventario/dashboard-revisado.png) |

## Tecnologías

| Componente | Versión | Uso |
| --- | --- | --- |
| Angular | 22.2.4 | Componentes standalone, signals, formularios y enrutamiento. |
| Angular CLI y builder | 22.2.5 | Servidor de desarrollo y compilación. |
| TypeScript | 6.0.3 | Modelos, servicios y verificación de tipos. |
| RxJS | 7.8.2 | Peticiones HTTP y flujos asíncronos. |
| Playwright | 1.65.1 | Pruebas de navegador contra Spring. |
| Vitest | 5.1.2 | Pruebas unitarias y cobertura LCOV. |
| Node.js y npm | 24.21.0 y 11.19.0 | Versiones usadas en la verificación local. |
| HTML y CSS | Estilos propios | Diseños de tienda, intranet y portal de proveedores. |

Las versiones instaladas están fijadas en [package-lock.json](package-lock.json).

## Estructura

```text
src/
├── app/
│   ├── core/        Sesión, guards, interceptor JWT, modelos y utilidades
│   │   └── api.ts   Cliente HTTP de inventario
│   ├── shared/      Diálogo, paginación, iconos y ticket
│   ├── layout/      Encabezado, distribución de la tienda y menú de intranet
│   ├── features/
│   │   ├── auth/        Login, registro, recuperación de contraseña y cuenta
│   │   ├── inicio/      Inicio de intranet
│   │   ├── inventario/  Catálogo, stock, movimientos, alertas y solicitudes
│   │   ├── compras/     Carrito de solicitudes, cotizaciones y órdenes
│   │   ├── proveedor/   Solicitudes, cotizaciones, órdenes y facturas del proveedor
│   │   └── ventas/      Tienda, carrito, pedidos, pagos y comprobantes
│   └── app.routes.ts  Rutas principales y carga diferida de módulos
└── environments/      Configuración de desarrollo y producción

public/                Archivos estáticos del frontend
```

Las páginas usan `HttpClient` a través de [InventarioApi](src/app/core/api.ts), [ComprasApi](src/app/features/compras/compras-api.ts) y los [servicios de ventas](src/app/features/ventas/services). La tienda carga sus estilos en [MainLayout](src/app/layout/main-layout/main-layout.ts) y la intranet en [IntranetLayout](src/app/layout/intranet-layout/intranet-layout.ts).

En inventario, los saldos cambian al registrar movimientos. La baja de un artículo lo deja inactivo y conserva su historial. Las solicitudes automáticas muestran las cantidades sugeridas para que el personal pueda revisarlas antes de guardar.

## Ejecución en desarrollo

Se necesita Node.js compatible con Angular 22. La versión verificada es `24.21.0`. Inicia el backend en `http://localhost:8080`. Para preparar Oracle e iniciar Spring Boot, sigue la [guía del backend](https://github.com/JanislyIsa/TrujillanosSAC).

Desde la raíz de este repositorio:

```powershell
npm ci
npm start
```

Abre [http://localhost:4200](http://localhost:4200). Angular usa [environment.development.ts](src/environments/environment.development.ts) para llamar directamente a `http://localhost:8080/api/v1`. Si cambias la dirección o el puerto de Spring, actualiza en ese archivo `apiUrl` y `backendUrl`. El backend debe autorizar el origen del navegador en `API_CORS_ORIGENES`.

| Comando | Uso |
| --- | --- |
| `npm start` | Servir el frontend con la configuración de desarrollo. |
| `npm run watch` | Recompilar cuando cambian los archivos en modo desarrollo. |
| `npm run check` | Revisar TypeScript sin emitir archivos compilados. |
| `npm run build` | Generar el build de producción. |
| `npm run test:coverage` | Ejecutar Vitest y guardar la cobertura en `dist/coverage/lcov.info`. |
| `npm run test:e2e` | Compilar el frontend y ejecutar Playwright contra Spring. |

## Seguridad en la SPA

- [AuthService](src/app/core/auth/auth-service.ts) gestiona la sesión con signals y conserva el JWT en `sessionStorage`. El inicio de sesión llama a `POST /api/v1/auth/login`.
- El [interceptor de autenticación](src/app/core/auth/auth-interceptor.ts) agrega `Authorization: Bearer <token>` a las peticiones con sesión que requieren la cabecera. Si una petición autenticada recibe `401`, limpia la sesión. Las páginas muestran errores mediante el [formateador común](src/app/core/utils/https-errors.ts) y sus mensajes de validación.
- Las [guardas de navegación](src/app/core/auth/auth-guard.ts) comprueban sesión y rol. La intranet requiere `EMPLEADO` y comprueba los indicadores `inventario` y `compras` que devuelve el login. El menú usa esos indicadores. El portal requiere `PROVEEDOR`. El backend vuelve a validar el acceso a cada operación.

| Ruta | Módulo | Acceso |
| --- | --- | --- |
| `/login`, `/registro`, `/recuperar-clave`, `/restablecer-clave` | Autenticación | Público |
| `/catalogo`, `/producto/:id`, `/carrito` | Tienda | Público. El inicio `/` dirige al catálogo. |
| `/cuenta`, `/pedidos`, `/pedidos/:id`, `/pedidos/:id/pago-completado` | Cuenta y pedidos | Sesión. La API valida los recursos permitidos. |
| `/intranet` | Inicio de intranet | `EMPLEADO` |
| `/intranet/inventario/catalogo`, `/intranet/inventario/movimientos` | Catálogo interno y movimientos | `EMPLEADO` con indicador `inventario`. |
| `/intranet/inventario/stock`, `/intranet/inventario/alertas` | Stock y alertas | `EMPLEADO` con `inventario` o `compras`. |
| `/intranet/inventario/solicitudes` | Solicitudes de compra | `EMPLEADO` con indicador `compras`. |
| `/intranet/compras/carrito`, `/intranet/compras/cotizaciones`, `/intranet/compras/ordenes` | Compras | `EMPLEADO` con indicador `compras`. |
| `/proveedor`, `/proveedor/solicitudes`, `/proveedor/solicitudes/:id/cotizar`, `/proveedor/cotizaciones` | Portal de proveedores | `PROVEEDOR` |

Las rutas del frontend usan URLs como `/intranet/inventario/stock`. El backend corregido redirige los accesos históricos de inventario a esas rutas.

## Build y despliegue

```powershell
npm ci
npm run build
```

Publica el contenido de `dist/inventario/browser/` en un servidor de archivos estáticos. [angular.json](angular.json) activa la configuración de producción y agrega un hash a los paquetes generados. La configuración de producción usa `/api/v1` en el mismo origen por defecto.

1. Para rutas de la SPA como `/intranet` o `/proveedor`, configura el servidor para devolver `index.html` cuando la ruta solicitada corresponda a Angular.
2. Para un despliegue con el mismo origen, envía `/api/v1/**` y `/uploads/**` al backend. En `/img/**`, sirve primero los archivos propios del frontend, como `img/logo-payaso.png`, y dirige a Spring las imágenes de catálogo que devuelve su API.
3. Para publicar frontend y backend en orígenes distintos, ajusta `apiUrl` y `backendUrl` en [environment.ts](src/environments/environment.ts) antes de compilar y agrega la URL del frontend a `API_CORS_ORIGENES` en Spring.
4. Sirve `index.html` con revalidación de caché. Los archivos con hash pueden usar una caché larga. Para Culqi, configura la llave pública en el frontend y la llave secreta en el backend.

| Indicador | Build local del 26/11/2026 |
| --- | --- |
| Paquete inicial sin comprimir | 350,91 kB |
| Transferencia inicial estimada por Angular CLI | 96,67 kB |
| Presupuesto inicial configurado | Aviso a 800 kB y error a 1 MB |

## Pruebas end-to-end

La [evidencia de Playwright](docs/evidencias/e2e.md) registra las pruebas del 25/11/2026 y su repetición del 26/11/2026 con el build de producción de Angular y el backend corregido.

| Entorno de Spring | Resultado | Alcance |
| --- | --- | --- |
| Oracle | 3 aprobadas y 3 omitidas | Catálogo real, redirección desde la intranet y respuesta 401 del stock sin sesión. Dos casos requieren cuentas de aplicación. La prueba de escritura se ejecuta en H2. |
| H2 aislado | 6 aprobadas | Incluye login, permisos de compras y una salida de inventario con comprobante y saldo actualizado. |

Con Spring iniciado y Chromium instalado para Playwright, ejecuta:

```powershell
npx playwright install chromium --only-shell
npm run test:e2e
```

La guía enlazada indica cómo habilitar los casos autenticados y la vista previa H2. El backend contiene los [datos de demostración de Oracle](https://github.com/JanislyIsa/TrujillanosSAC/blob/main/database/oracle/README.md) y el [contrato OpenAPI de inventario](https://github.com/JanislyIsa/TrujillanosSAC/blob/main/docs/inventario/openapi.json).

## Calidad del código

### Verificación local de `main`

```powershell
npm run check
npm run build
npm run test:coverage
```

| Verificación | Resultado local del 26/11/2026 |
| --- | --- |
| TypeScript | Pasó con Node.js 24.21.0. |
| Compilación de producción | Pasó y generó `dist/inventario/browser/`. |
| Vitest | 82 pruebas aprobadas en 5 archivos y 21,80 % de cobertura de líneas en `main`. Se verificaron sesiones, carrito, contratos HTTP y páginas de inventario. |

Estos resultados corresponden al árbol de trabajo local de `main`, con las correcciones y la configuración de pruebas incorporadas.

### Línea base E13 en `optimizacion-yactayo`

La medición del 24/11/2026 corresponde a la rama `optimizacion-yactayo`, con HEAD `f21780b` y cambios locales pendientes de commit. El informe `Equipo-LP2-E13-SonarQube.docx` documenta esta línea base.

| Indicador | Resultado de la línea base |
| --- | --- |
| Vitest | 40 pruebas pasaron en 16 archivos. |
| Cobertura de líneas de Vitest (LCOV local) | 21,01 % |
| Cobertura reportada por SonarQube | 21,7 % |
| Duplicación | 1,2 % |
| Incidencias | 21 en total, con 7 de confiabilidad y 14 de mantenibilidad. |
| Vulnerabilidades y hotspots de seguridad | 0 vulnerabilidades y 0 hotspots. |
| Calificaciones de SonarQube | Confiabilidad E, seguridad A y mantenibilidad A. |
| Puerta de calidad Sonar Way | OK |
| Puerta de calidad LP2-Curso | Sin configurar. |

### Segunda medición de E13

SonarQube Community Build `26.11.0.134175` analizó la rama local `codex/e13-quality-frontend` en el commit `e2ac1f3` el **26/11/2026**. `LP2-Curso` obtuvo **OK**, con **22,4 % de cobertura de líneas**, **1,0 % de duplicación**, calificaciones **A · A · A** y cero hallazgos abiertos. En esa rama pasaron **82 de 82 pruebas de Vitest**.

Los commits registran los ajustes en el ciclo de vida de Angular, el acceso, el autocompletado de teléfono, los encabezados de tablas y la impresión del ticket. La comparación con la primera medición, las capturas y la relación de commits se conservan en `docs/evidencias/u3-calidad/` del repositorio del backend.

## Versiones

| Referencia | Fecha | Descripción |
| --- | --- | --- |
| `635e971` | 22/11/2026 | Inicio y acceso a la intranet. |
| `d8c0176` | 22/11/2026 | Integración del ajuste de filtros de movimientos. |
| `2a42193` | 22/11/2026 | Inicio del portal de proveedores. |
| `1.0.0` | Versión de desarrollo | Versión declarada por npm. |
