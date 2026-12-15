# Persistencia segura — contexto para seguir trabajando

Este archivo lo carga Claude Code al abrir la carpeta. Es el contexto de desarrollo; el patrón
en sí, con el post-mortem que lo originó, está en `README.md` (léelo: es la documentación real
del repositorio y lo que se publica hacia afuera).

## Qué es y para quién

Patrón y módulo de referencia para que las herramientas de **un solo archivo HTML** no destruyan
el trabajo del usuario al autoguardar. Nació de un incidente real: 183 KB de un archivo de
trabajo reemplazados por 32 KB de estado inicial, porque la app arrancó en blanco —`localStorage`
se pierde al cambiar de ruta un HTML servido desde `file://`— con el archivo todavía vinculado.

Las tres guardas: (1) en un flujo leer→decidir→escribir, la ruta de error de la lectura **sale**,
nunca continúa a la escritura; (2) nunca escribir un estado vacío sobre un destino con contenido,
y **desvincular** en vez de insistir; (3) una sola pestaña a la vez. Más respaldo rotativo previo
a cada escritura y aviso al cerrar con cambios pendientes.

## Archivos

| Archivo | Qué es |
|---|---|
| `README.md` | El post-mortem y el patrón: las tres guardas, las medidas complementarias, el checklist y la referencia de la API |
| `persistencia-segura.js` | Implementación de referencia, sin dependencias, que no toca el DOM |
| `demo.html` | Lista de notas con las guardas puestas, para probarlas a mano |
| `pruebas.html` | Los casos del apartado 7 contra un `FileSystemFileHandle` simulado |
| `CLAUDE.md` | Este archivo |

## Cómo se prueba

`demo.html` y `pruebas.html` **necesitan un origen propio**: desde `file://` el módulo no tiene
`localStorage` ni IndexedDB utilizables y el `<script src>` ni siquiera carga.

```bash
python -m http.server 8899 --bind 127.0.0.1
# http://127.0.0.1:8899/pruebas.html   → tabla de casos, deben pasar todos
# http://127.0.0.1:8899/demo.html      → prueba a mano; para la guarda 3, ábrela en dos pestañas
```

La guarda 2 se prueba a mano así: vincular un archivo, escribir algo, esperar a «Guardado en …»,
borrar el almacenamiento del sitio en las herramientas del navegador y recargar. La pantalla
arranca vacía y el archivo **no** debe sobrescribirse: aparece el aviso y se desvincula.

## Estado (15 de diciembre de 2026)

- `main` está en **v1.0**, la versión publicada el 16 de septiembre de 2026 (8 casos de prueba).
- La rama `guardas-localstorage-y-reconexion` lleva **v1.1 y v1.2** y está abierta como
  [PR #1](https://github.com/marcespal/persistencia-segura-html/pull/1) desde el 26 de noviembre,
  **sin fusionar**. En esa rama hay 31 casos de prueba y todos pasan.
- Quien retome esto: la decisión pendiente es fusionar la PR #1. Nada la bloquea técnicamente;
  está esperando revisión.

## Bitácora de versiones

**v1.0 · 16-sep-2026.** Extraído de la calculadora de carga y dotación
([calculadora-carga-dotacion](https://github.com/marcespal/calculadora-carga-dotacion)), que es
donde ocurrió el incidente. Tres guardas, respaldo rotativo de 3 versiones en IndexedDB, avisos
en capa propia y `beforeunload` condicionado solo a `sucio`.

**v1.1 · 10-nov-2026 (en la PR #1).** Salió de aplicar el patrón en Organigrama Studio. Dos
huecos que la v1.0 no cubría:

- *La guarda 1, un piso más abajo.* Las guardas protegían el archivo, pero `guardarLocal()`
  escribía el estado en memoria sin comprobar nada y `beforeunload` la llamaba siempre. Si
  `restaurarLocal()` fallaba (contenido corrupto o de otra app), la pantalla arrancaba con el
  ejemplo y al cerrar lo escribía encima de lo que no se pudo leer. Arreglo: `ilegibleLocal`,
  `crudoIlegible()` para rescatar el texto crudo, `liberarLocal()` y autoguardado en pausa.
- *El archivo recordado que nadie reconecta.* Tras recargar, el manejador queda en `pendiente()`
  esperando un clic de permiso; si la interfaz no lo muestra, todo se guarda solo en el navegador
  y el usuario cree que escribe en su archivo. Arreglo: `reconectarPendiente()`, y una regla de
  interfaz: **«Guardar» significa escribir en el archivo** (o Reconectar, o crear uno),
  «Descargar copia» va aparte, y sin archivo vinculado la píldora no dice «Guardado» en verde.

**v1.2 · 26-nov-2026 (en la PR #1).** Salió de la revisión de Organigrama Studio.

- Al vincular un archivo distinto de lo que hay en pantalla hay **tres salidas** —cargar,
  sobrescribir, no vincular— mediante la opción `decidirVinculo`. Con un `confirm()` de dos
  botones, cerrar el cuadro equivalía a sobrescribir: cerrar nunca puede sobrescribir.
- Opción `confirmar` para usar la capa propia en lugar de `confirm()`.
- `guardarArchivo` fija el manejador y el texto **antes del primer `await`**, para que un cambio
  a mitad de escritura no mezcle versiones.
- `desvincular()` vuelca al archivo anterior lo que quedara en cola.
- La guarda 2 también en el navegador: `guardarLocal(forzar)` y `localProtegido()`.

## Dónde vive el patrón además de aquí

| Dónde | Qué variante |
|---|---|
| [calculadora-carga-dotacion](https://github.com/marcespal/calculadora-carga-dotacion) | El origen. Copia incrustada de la v1.0, dentro del HTML |
| [organigrama-studio](https://github.com/marcespal/organigrama-studio) | Copia incrustada, parcheada a mano con lo de v1.1/v1.2. **Ojo:** su valor por defecto de `decidirVinculo` todavía mapea Cancelar → sobrescribir. No se usa, porque la app pasa su propio modal, pero conviene alinearlo con el repo |
| [microciclos-uc](https://github.com/marcespal/microciclos-uc) `src/guardado.js` (privado) | La versión **más avanzada**, 26-oct-2026: porta el módulo a IndexedDB (localStorage se queda corto para documentos de ~2 MB), una copia por clave de documento, el caso de copia ilegible con rescate del texto crudo, y guarda 3 con **Web Locks** (`ifAvailable` / `steal`) en vez del latido. Pruebas en `pruebas/guardado.html` |

Las copias incrustadas se parchean a mano: no hay empaquetador. Cuando se arregla algo aquí, hay
que decidir explícitamente si se lleva a cada copia, y al revés.

## Pendientes

1. **Fusionar la PR #1** (v1.1 + v1.2). Es lo primero.
2. Llevar al repo la variante de IndexedDB + Web Locks de `microciclos-uc`: es la mejor base para
   una v2, porque el latido de la guarda 3 depende de que `localStorage` se comparta y Web Locks no.
3. Alinear el `decidirVinculo` por defecto de la copia incrustada en Organigrama Studio.

## Reglas que no se rompen

- El módulo **no toca el DOM**: los avisos, el repintado y la píldora de estado los pone la app
  que lo usa. Nada de `document.querySelector` dentro de `persistencia-segura.js`.
- Los avisos que evitan una pérdida de datos **nunca** son `alert()`: se cierran con Enter sin
  leerse. Capa propia, con un botón que hay que pulsar.
- Todo cambio en las guardas entra con su caso en `pruebas.html`, y los casos pasan antes de
  publicar.
- El README es la documentación de cara afuera: si cambia la API, cambia el apartado 9.
- Los commits terminan con la línea `Co-Authored-By: Claude …`; las PR, con la de Claude Code.
