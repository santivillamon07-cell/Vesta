# Vesta

PWA personal de escritorio y teléfono: alarmas, cronómetro, presupuesto, calendario,
armario inteligente y rutinas de gym. Todo en JavaScript, CSS y HTML puros, sin
frameworks ni dependencias de red: una vez instalada funciona completa sin conexión.

Publicada con GitHub Pages desde la raíz del repositorio:
**https://santivillamon07-cell.github.io/Vesta/**

Lighthouse (móvil): **100** rendimiento · **100** accesibilidad · **100** prácticas
recomendadas · **100** SEO.

---

## Qué hace

| Pestaña | Funciones |
|---|---|
| **Alarmas** | Alarmas por día de la semana con tu propio audio o video como tono y un **color** que pinta el borde de la tarjeta |
| **Tiempo** | Cronómetro con vueltas y temporizador con ruedas de duración y timbre propio |
| **Presupuesto** | Pago **mensual o quincenal** (un bruto por quincena), descuento **CCSS 10,83 %** e **impuesto de renta** con los tramos de Hacienda (y créditos por hijos y cónyuge), neto exacto; **aguinaldo** estimado con cuenta regresiva al 20 de diciembre; **aviso el día de pago**; vista **Mes / 1ª / 2ª quincena** con *"Te quedan ₡X · ₡Y por día · faltan N días"*; gastos **fijos** o del mes, con quincena (1ª, 2ª o las dos) y **24 colores** para elegir; tocar un gasto lo **edita**; dona de proporciones; gráfico por mes o **por quincena**; **metas de ahorro**; exportar a **CSV** |
| **Calendario** | **Feriados de Costa Rica** marcados (con Semana Santa calculada), **días de rutina del gym** marcados, eventos de un día o de un rango, con hora o todo el día; tocar un evento lo **edita** (días, hora, texto, repetición y aviso); eventos que se **repiten cada semana o cada mes**; aviso el día antes, el mismo día y **1 hora antes**; pronóstico del día elegido; exportar a **.ics** (Google / Apple Calendar / Outlook) |
| **Armario** | Librería de prendas con foto (Muro o Cuadrícula), **ocasión** por prenda (Casual, Formal, Trabajo, Gym, Salida) y elegir para qué es antes de generar (o lo deduce de tus eventos de hoy), **En lavandería** para que no te la sugiera, generador de outfits por colores y clima, IA que describe la prenda y elige el mejor outfit; **historial** de lo que te pusiste: no repite el outfit de hoy ni el de ayer y muestra qué prendas no usás hace 30 días; **compartir** el outfit con el menú del teléfono |
| **Gym** | **Racha** de semanas seguidas con "Entrené hoy", rutina por día con series y repeticiones, **importar la rutina** desde foto, captura, PDF (con IA) o TXT/CSV (sin IA), **descanso entre series** (1:00, 1:30, 2:00) y cargas máximas con **gráfico de progreso** por ejercicio |

> Los avisos del calendario y las alarmas funcionan con Vesta abierta o en segundo
> plano. Una página web no puede despertarse sola con la app cerrada sin un servidor
> que le mande notificaciones push, y Vesta prefiere no mandar tus horarios afuera.

---

## Estructura

| Archivo | Qué es |
|---|---|
| `Vesta.html` | La aplicación completa: estilos, marcado y lógica en un solo archivo |
| `index.html` | Redirección a `Vesta.html` (lo que sirve GitHub Pages en la raíz) |
| `sw.js` | Service Worker: caché offline y notificaciones |
| `manifest.json` | Manifiesto PWA: nombre, colores, iconos, pantalla de inicio |
| `icon-192.png` / `icon-512.png` | Iconos de instalación |
| `.editorconfig` | Formato uniforme del código entre máquinas |
| `.gitignore` | Ignora `.vs/` y demás estado local del IDE |

`Vesta.html` está dividido internamente en secciones numeradas. Buscá el comentario
`ÍNDICE GENERAL DEL JAVASCRIPT` para ver el mapa completo, y dentro de cada módulo
(`ARMARIO INTELIGENTE`, `RUTINAS DE GYM`) hay un índice propio.

---

## Abrirlo en Visual Studio 2026

No hay `.sln` ni `.csproj` a propósito: es un sitio estático, así que el modo
correcto es abrir la carpeta, no un proyecto.

1. **Archivo → Abrir → Carpeta** y elegí la carpeta del repositorio (`Vesta-github`).
2. En el Explorador de soluciones vas a ver los archivos tal cual están en disco.
3. Para probar: clic derecho sobre `Vesta.html` → **Ver en el explorador**
   (`Ctrl+Shift+W`).

> El Service Worker y la instalación como PWA solo funcionan sobre `http(s)://`,
> con `sw.js` al lado del HTML. Para probar eso, levantá un servidor local en la
> carpeta (`python -m http.server 5500`) y entrá a `http://localhost:5500`.
> En GitHub Pages funciona directo.
>
> Si abrís el archivo suelto o lo ves en una vista previa que lo sirve desde otro
> dominio, el navegador busca `sw.js`, no lo encuentra y antes tiraba un warning rojo
> que parecía un error de Vesta. No lo era: ahora la app lo explica en la consola con
> un mensaje informativo y sigue funcionando, solo que sin caché offline.

> **Antes de subir cualquier cambio, probalo con F12 → Consola abierta.** El
> contador de errores de Visual Studio no detecta todo (por ejemplo, una línea
> cortada que deja una llave sin cerrar), y si el script principal falla, la app
> publicada queda en blanco. `node --check` sobre el JavaScript también lo detecta.
>
> Visual Studio reformatea el código al pegar. Conviene apagarlo en
> **Herramientas → Opciones → Editor de texto → JavaScript/TypeScript → Formato**
> (*Dar formato al pegar*).

### Flujo de trabajo con Git

```
cd "C:\Users\AsusVivobook\Desktop\Python proy\Vesta\Vesta-github"
git status                 # tiene que decir "working tree clean" antes de empezar
git pull                   # trae lo que se haya subido desde la web
# … editar y probar en http://localhost:5500 …
git add Vesta.html
git commit -m "Qué cambió"
git push
```

Si `git pull` avisa *"local changes would be overwritten"* y esos cambios no sirven
(reformateos de Visual Studio, por ejemplo), descartalos con
`git checkout -- Vesta.html` y repetí el `pull`.

### Ponerlo bajo Git desde Visual Studio

Si arrancás un repositorio nuevo:

1. **Git → Crear repositorio Git**.
2. Elegí *GitHub*, cuenta `santivillamon07-cell`, nombre `Vesta`.
3. Crear y subir.

Si ya tenés clonado `santivillamon07-cell/Vesta` (que es el caso), no crees uno
nuevo: copiá estos archivos dentro de la carpeta clonada, revisá los cambios en
**Git → Cambios de Git** y hacé commit ahí. Así conservás el historial y GitHub
Pages sigue publicando sin tocar nada.

### Publicar los cambios

GitHub Pages sirve la rama configurada. Con hacer commit y push alcanza.
El `sw.js` usa estrategia *network-first* para el HTML, así que la versión nueva
se ve en la siguiente carga, sin tener que borrar la caché a mano.
Cada vez que cambie algo estructural, subí el número en `CACHE_NAME`
(va en `vesta-cache-v30`).

---

## Qué subir a Git

Estos nueve, todos en la raíz del repositorio:

```
Vesta.html        la app entera
index.html        redirección (lo que sirve GitHub Pages en la raíz)
sw.js             caché offline y notificaciones
manifest.json     manifiesto PWA
icon-192.png      icono de instalación
icon-512.png      icono de instalación
README.md         esto
.gitignore        qué NO se sube
.editorconfig     formato uniforme del código
```

**Lo que nunca va al repositorio** (ya está en `.gitignore`):

- `.vs/` — estado local de Visual Studio: índices, posición de ventanas, puntos de
  interrupción. Es por máquina y pesa bastante.
- `*.user`, `*.suo` — configuración personal del IDE.
- `node_modules/`, `bin/`, `obj/` — no aplican hoy, pero quedan cubiertos por si más
  adelante se agrega alguna herramienta.
- Archivos del sistema: `Thumbs.db`, `.DS_Store`, `Desktop.ini`.

Si Visual Studio te ofrece subir `.vs/`, decile que no: `.gitignore` ya lo cubre, pero
si la carpeta quedó rastreada de antes hay que sacarla a mano con
`git rm -r --cached .vs`.

Antes de cada push conviene mirar la pestaña **Cambios de Git** y confirmar que solo
aparecen archivos de esa lista. Un repositorio limpio es lo primero que mira alguien
que llega al proyecto.

---

## Sistema de movimiento

Toda la animación sale de los mismos tokens, definidos en `:root` dentro de
`Vesta.html` (buscá `TANDA 3 — Movimiento fluido`):

```css
--ease-glide    /* expo-out: entra rápido y frena suave  */
--ease-spring   /* muelle corto, sobrepasa apenas        */
--ease-emph     /* énfasis: arranque decidido            */
--ease-exit     /* salidas                               */
--dur-1 … --dur-4
--stag          /* separación entre ítems de una cascada */
```

Reglas de la casa:

- Lo que se mueve lo hace con `transform` y `opacity`. Nada de animar `width`,
  `top` o `left`: eso obliga al navegador a recalcular el layout en cada cuadro.
- Duraciones y curvas salen de tokens, nunca de números sueltos.
- Nada se anima en bucle infinito salvo que comunique estado vivo: una alarma
  sonando, el cronómetro corriendo.
- Todo respeta `prefers-reduced-motion`.

### Piezas y de dónde salen

| Pieza | Referencia | Dónde se ve |
|---|---|---|
| Indicador que se desliza entre pestañas | Barra de iOS, navegación de Linear | Barra inferior |
| Transición direccional entre secciones | *Shared axis X* de Material | Al cambiar de pestaña |
| Onda que nace en el punto del toque | Ripple de Material | Botones de acción |
| Cifras que recorren la diferencia | Importes de Stripe | Monto disponible del presupuesto |
| Anillo que se dibuja desde cero | Anillos de Apple Fitness | Donut del presupuesto |
| Hoja con muelle y contenido escalonado | Diálogos de Vercel, hojas de iOS | Modales y hoja del armario |
| Aviso que entra con muelle y se retira | Toasts de Linear | Banner superior |
| Encabezado que cede al hacer scroll | Títulos grandes de iOS | Rótulo de cada sección |
| Botón flotante que gira a "×" | FAB de Material | Armario |
| Engranajes que aceleran con el trabajo | Relojería real: relación 24:12 | Fondo de toda la app |
| Salida de lo eliminado | Listas de iOS / Gmail | Cualquier tarjeta que se borra |

### Agregar una lista nueva con cascada

No hace falta escribir CSS: poné la clase `stagger` en el contenedor y sus hijos
entran en secuencia. Con `stagger pop` entran con escala en vez de deslizamiento.

```html
<div id="miLista" class="stagger"></div>
```

---

## El mecanismo (fondo)

El fondo de Vesta no es una textura: es una máquina. Tres engranajes dibujados con
geometría real —dientes trapezoidales, radios, cubo— giran detrás del contenido a un
5,5 % de opacidad. No se miran, se sienten.

El engranaje grande y el chico **están engranados de verdad**: 24 y 12 dientes con el
mismo módulo, centros a la distancia exacta de sus radios primitivos. Por eso el chico
gira al doble de velocidad y en sentido contrario — 72 s contra 36 s. Si girara a
cualquier otra velocidad, el ojo notaría que los dientes "patinan" sin poder explicar
por qué.

**Calibración.** La primera versión giraba a 240 s por vuelta: 1,5°/s. Matemáticamente
se mueve, pero el ojo no registra algo tan lento — parecía una calcomanía. A 5°/s y
10°/s se lee como una máquina andando, sin robar atención.

Si el fondo te resulta mucho o poco, **no toques los engranajes uno por uno**: en
`:root` hay una sola perilla.

```css
--mech-op: .09;   /* .04 apenas se intuye · .09 actual · .16 protagonista */
```

Lo que lo separa de un adorno: **el mecanismo responde a la app.**

| Estado | Qué hace la máquina |
|---|---|
| En reposo | 1 vuelta cada 72 s (≈5°/s) |
| Cronómetro corriendo | acelera a 5× |
| Guardar, generar, sellar | golpe de 8–11× por un segundo y el latón se enciende |
| Alarma sonando | 3× sostenido, con brillo ámbar |
| App en segundo plano | se detiene |

Los engranajes giran con la **Web Animations API**, no con CSS, y por un motivo concreto:
`playbackRate` cambia la velocidad **sin saltar de posición**. Con `animation-duration`
de CSS, pasar de 240 s a 40 s haría que el engranaje salte al ángulo que le tocaría —
se ve como un tirón. Así acelera desde donde está, como una máquina real. Si el navegador
no soporta WAAPI, queda la animación CSS de respaldo.

### Lo que se mueve

- **Péndulo regulador.** Los engranajes giran tan lento que casi no se los ve moverse;
  el péndulo sí. Cuelga del mismo mecanismo, así que también acelera cuando la app
  trabaja. Oscila ±6,5° desde su pivote cada 7,2 s.
- **Parallax.** Cada pieza se desplaza a distinta velocidad mientras scrolleás
  (`data-depth` en el HTML): la de atrás menos, la de adelante más y una al revés. Eso
  es lo que produce profundidad. Se escribe en la variable `--py` del *slot*, no en el
  `transform` del engranaje, porque ahí manda la rotación.
- **Empujón al cambiar de sección.** La máquina se reacomoda 7 px en el sentido del
  viaje y vuelve sola. Casi no se percibe, pero hace que el fondo se sienta parte del
  movimiento y no una calcomanía pegada atrás.
- **Vaho de caldera** que deriva cada 54 s y **seis pavesas** que suben y se apagan.
  Seis, no sesenta.

Cada engranaje vive dentro de un *slot*: el slot se desplaza, el SVG de adentro gira.
Separar las dos cosas evita que una transformación pise a la otra.

### La firma de cada pestaña

Cada sección saluda a su manera cada vez que se abre: la campana se sacude, el
cronómetro da una vuelta completa, la pesa hace una repetición, la hoja del calendario
pasa, la percha se balancea, el billete se voltea. Medio segundo, no se repite sola.

Para agregar la firma de una pestaña nueva alcanza con escribir su `@keyframes` en el
CSS (buscá *La firma de cada pestaña*). El JavaScript no hay que tocarlo: reinicia la
clase `.sig` sobre el botón y el CSS decide el gesto.

Para enganchar un proceso nuevo al mecanismo:

```js
wrapAfter('miFuncion', () => Mech.burst(8, 850));
```

---

## Fondo Topography

El fondo de la app es un mapa de curvas de nivel en 3D que la cámara sobrevuela
despacio: un port a JavaScript puro del componente *Topography* de React Bits, sin
React ni dependencias (WebGL2, buscá `9b) FONDO TOPOGRAPHY`).

- Todas las opciones del componente original están en el objeto `TOPO`.
- Líneas `#7fb38a` en modo oscuro y `#3d6e4a` (como tinta) en modo claro.
- Sin efectos al tocar (`mouseInteraction:false`, `clickEffect:'none'`).
- Se conecta al motor `Mech`: vuela más rápido con el cronómetro corriendo, destella
  al guardar y se aviva con una alarma sonando.
- Para ahorrar batería dibuja a 1,5× como máximo, se detiene con la app en segundo
  plano y queda quieto con *reducir movimiento*. Sin WebGL2 queda el fondo CSS (`#bg`).

## Modo claro

En la tuerquita (hoja **Mecanismo**) está el interruptor **Modo claro**. Se guarda en
`localStorage` (`vesta_theme`) y se aplica antes del primer pintado, así no hay
destello oscuro al abrir. Casi todo sale de redefinir los tokens bajo
`body.theme-light` (`--bg`, `--ink`, `--muted`, `--amber`, `--ember`, `--panel`…); el
bloque *Modo claro* al final del CSS cubre los pocos lugares con colores escritos a
mano. Si agregás un componente nuevo, usá los tokens y funciona en los dos modos.

## Privacidad

Vesta no tiene cuentas ni analítica, y todo se guarda dentro del dispositivo. Solo
hay dos conexiones, y el `<head>` tiene la prueba:

```
connect-src open-meteo + vesta-ia → clima y tu Worker de IA; cualquier otra conexión se bloquea
default-src 'self'                → nada de CDNs, fuentes o scripts externos
form-action 'none'                → ningún formulario puede enviarse a ningún lado
```

| Qué sale | A dónde | Cuándo |
|---|---|---|
| Coordenadas redondeadas a ~1 km | [Open-Meteo](https://open-meteo.com) | Para el clima |
| Foto de la prenda (512 px) | Worker `vesta-ia` → Gemini | Solo si usás la IA del Armario |
| Nombres y colores de los outfits + clima | Worker `vesta-ia` → Gemini | Al tocar *¿Cuál me pongo hoy?* |
| Foto o PDF de la rutina (fotos a 1280 px) | Worker `vesta-ia` → Gemini | Solo si importás una rutina desde imagen o PDF |

Los TXT y CSV de rutina, la exportación a CSV y a `.ics` y la imagen para compartir el
outfit se arman en el propio teléfono: no pasan por ningún servidor.

Al arrancar, Vesta pide `navigator.storage.persist()` para que el navegador no borre
los datos por falta de espacio. La placa *Mecanismo* muestra si quedó protegido.

Lo hace cumplir el navegador, no el código. Aunque una línea intentara mandar datos
afuera, la conexión no saldría. Las fotos del clóset y los audios de las alarmas viven
como Base64 dentro del dispositivo, por eso `img-src` y `media-src` permiten `data:`.

### IA del Armario (Cloudflare Worker)

`vesta-ia-worker.js` vive en Cloudflare, no en este repositorio. Es el intermediario
entre Vesta y Gemini:

- La API key está guardada **solo** como secreto `GEMINI_API_KEY` del Worker. Nunca va
  en `Vesta.html`, en GitHub ni en un chat.
- Los prompts los arma el Worker. Solo acepta tres acciones, pedidos `POST` de los
  orígenes de Vesta y como máximo 6 MB:

  | Acción | Qué hace | ¿Cuenta para el límite? |
  |---|---|---|
  | `tag` | Describe una prenda a partir de su foto | Sí |
  | `pick` | Elige el mejor outfit para el clima | Sí |
  | `routine` | Pasa una rutina (imagen o PDF) a una lista de ejercicios | Sí |

- Nada se guarda sin revisar: la rutina abre una pantalla para corregirla (lo dudoso
  sale marcado en brasa).
- **Límite diario** en el KV `RL`: 40 usos por persona (IP guardada como huella
  SHA-256) y 200 en total. Se cambian con las variables `LIMIT_IP` y `LIMIT_TOTAL`.
  Si el KV falla, niega el pedido.
- La key está restringida en Google Cloud a *Gemini API*.
- Si `IA_URL` queda vacía, la IA se apaga y Vesta funciona igual.

### Dónde se guarda cada cosa

| Dato | Dónde |
|---|---|
| Alarmas, sueldo, forma de pago, hijos, cónyuge y fecha de ingreso (`bat_pay`), vibración (`vesta_vibra`), última copia (`vesta_backup_last`), gastos, historial por mes (`bat_exp_hist`) y por quincena (`bat_exp_histq`), metas (`bat_goals`), calendario, clima | `localStorage` |
| Sonidos de alarmas (`alarm_audio_<id>`), sonido del temporizador, prendas (con ocasión y lavandería), outfits guardados, historial de uso (`aw_worn`, ~13 meses), rutina, cargas y días entrenados (`bat_gym_log`) | IndexedDB `VestaDB` |

Los sonidos de alarmas están en IndexedDB porque pesan megabytes: en `localStorage`
llenaban el límite de ~5 MB y congelaban la app al guardar. Los de versiones
anteriores se migran solos al abrir.

El engranaje de la cabecera de Alarmas abre la placa **Mecanismo**: qué guarda Vesta,
dónde lo guarda y cuánto espacio ocupa. El dato de espacio sale de
`navigator.storage.estimate()`, que es una lectura local del propio navegador.

Si algún día se agrega una función que sí necesite red, hay que abrir `connect-src` a
mano. Es a propósito: que cueste es la idea.

---

## Animaciones de proceso

Cada acción que cambia datos tiene su propio gesto, y ninguna reescribe la lógica del
módulo: el motor de movimiento envuelve las funciones existentes con `wrapAfter`.

| Proceso | Gesto |
|---|---|
| Eliminar cualquier cosa | la tarjeta se va hacia la derecha mientras la lista se cierra sobre el hueco |
| Actualizar una carga a hoy | sello de latón: baja, golpea y suelta un anillo de luz |
| Generar outfits | el lookbook entra ladeado, como una carta repartida |
| Guardar cualquier cosa | la máquina engrana un segundo |
| Alarma sonando | el punto de estado late y el fondo se enciende |

El borrado merece una nota. Todas las listas borran reescribiendo su HTML, así que el
ítem desaparecía de un cuadro al otro: la lista daba un salto y no quedaba claro qué se
fue. Ahora el borrado real corre **después** de la salida, y si el navegador pide menos
movimiento se ejecuta al instante como antes.

---

## Iconos

**Vesta no usa emojis en ninguna parte de la interfaz.** Cada símbolo es un SVG de
trazo 1.8 que hereda el color del elemento que lo contiene. El motivo es práctico:
los emojis los dibuja el sistema operativo, así que cambian de forma y de color
entre Android, iOS y Windows, y nunca combinan con la paleta verde.

Dos formas de usarlos:

```html
<!-- En el HTML: el icono se antepone sin borrar la etiqueta -->
<button data-icon="plus" data-icon-size="16">Agregar Registro</button>
```

```js
// En plantillas de JavaScript
`<button>${ICON.trash(18)}</button>`
```

Disponibles: `play` `pause` `stop` `plus` `trash` `refresh` `chart` `heart` `check`
`alert` `info` `bell` `clock` `calendar` `music` `video` `shirt` `jacket` `pants`
`shoe` `gear` `watch`.

Los avisos ya no llevan símbolo en el texto: el tono define color e icono.

```js
showBanner('Sueldo guardado', 3000, 'ok');
// tonos: info (por defecto) | ok | warn | danger | alarm | event
```

---

## Qué cambió en esta versión (diciembre 2026)

**Hecho para Costa Rica**

- **CCSS 10,83 %** (desde enero 2026 sube el IVM a 4,33 %). Antes decía 10,67 %.
- **Impuesto de renta** sobre el salario, por tramos mensuales del bruto:

  | Año | Exento hasta | 10 % | 15 % | 20 % | 25 % sobre | Crédito hijo / cónyuge |
  |---|---|---|---|---|---|---|
  | 2026 (Dec. 45333-H) | ₡918 000 | hasta ₡1 347 000 | hasta ₡2 364 000 | hasta ₡4 727 000 | ₡4 727 000 | ₡1 710 / ₡2 590 |
  | 2027 (Dec. 46032-H) | ₡923 000 | hasta ₡1 354 000 | hasta ₡2 377 000 | hasta ₡4 753 000 | ₡4 753 000 | ₡1 720 / ₡2 600 |

  Están en el objeto `TAX` de `Vesta.html`: cada diciembre se agrega el año nuevo.
  Con pago quincenal la renta se calcula sobre el mes y se reparte entre quincenas.
- **Aguinaldo**: salarios brutos del 1 de diciembre al 30 de noviembre ÷ 12, con la
  fecha en que empezaste en el trabajo. Sin CCSS ni renta. Cuenta regresiva al 20 de
  diciembre y, el resto del año, cuánto llevás acumulado.
- **Feriados** en el calendario (los 12 del Código de Trabajo, con el tipo de pago).
  Semana Santa se calcula sola. En 2026 y 2027 no hay traslados a lunes.
- **Aviso del día de pago** (15 y fin de mes si es quincenal; fin de mes si es mensual):
  cuánto te queda para el período y por día.

**Las pestañas hablan entre sí**

- Armario: si hoy tenés un evento como "Turno", "Reunión", "Gym", "Boda" o "Cena",
  sugiere la ocasión que corresponde (la podés cambiar).
- Calendario: los días con rutina en Gym llevan una rayita turquesa y el resumen del
  día dice cuántos ejercicios tenés.

**Armario**

- **Ocasión** por prenda: Casual, Formal, Trabajo, Gym, Salida (varias a la vez). Las
  prendas sin ocasión sirven para todo. Si ya no hay combinaciones nuevas, no repite.
- **En lavandería**: la prenda sale en gris y no se sugiere hasta que la desmarqués.
  Un botón "Ya está todo limpio" las libera todas.

**Gym**

- **Racha**: "Entrené hoy" anota el día; la racha cuenta semanas seguidas con al menos
  un entrenamiento, más la semana actual y tu mejor racha.

**Vibración, copia y Tu año**

- **Vibración** suave al cumplir una meta, anotar un entrenamiento, terminar el
  descanso y marcar el outfit, con **interruptor** en la tuerquita (apaga también la de
  los avisos; la alarma sonando sigue vibrando). La web no puede leer el modo
  silencio del teléfono, y en iPhone no hay vibración.
- **Copia de seguridad**: descarga un `.json` con todo y lo restaura en otro teléfono
  (reemplaza todo, con confirmación de dos toques).
- **Tu año en Vesta**: resumen del año (outfits, entrenamientos y racha, gastos, ahorro,
  eventos) y una imagen vertical para historias.

**Presupuesto quincenal y más exacto**

- Forma de pago mensual o **quincenal**, con un bruto distinto por quincena si hace falta.
- Vista **Mes / 1ª / 2ª**; arranca en la quincena de hoy. Tarjeta *"Te quedan ₡X esta
  quincena · ₡Y por día · faltan N días"*; la barra se pone brasa pasado el 80 %.
- Cada gasto sale de la 1ª, la 2ª o **las dos** (se reparte a la mitad). Los gastos de
  antes quedan en *Las dos*, así el mes da lo mismo que antes.
- **Editar** un gasto tocándolo.
- Paleta de colores de gastos ampliada de 16 a **24**.
- Gráfico **por quincena** (3 meses) cuando el pago es quincenal.
- **Metas de ahorro** con barra y abonos, y **exportar a CSV** (abre en Excel).

**Colores en todo**

- Alarmas: color que pinta el borde de la tarjeta.
- Armario Muro: fichas opacas y un marco sólido detrás (el fondo ya no se ve a través).

**Conexiones**

- Gym: **importar rutina** desde foto, captura, PDF (IA) o TXT/CSV (sin IA), con
  pantalla de revisión y *Agregar* o *Reemplazar*.
- Calendario: **editar eventos** tocándolos (los días y la hora se cambian en la Agenda) y exportar a **.ics**. Armario: **compartir** el outfit.
- Worker con la acción nueva `routine`.

**Arreglos**

- Modo claro: AM/PM, días de la alarma y "No repetir" elegidos se veían en blanco.
- Interruptor de las alarmas con nombre para lectores de pantalla.

**Identidad**

- Ícono nuevo: una V con una llama. La base es verde (el hogar) y el corazón de la
  llama es brasa (el fuego encendido de Vesta).
- Acento **brasa** `#e8b273` (variable `--ember` en `:root`). El verde sigue siendo el
  90 % de la interfaz; la brasa aparece solo en lo que tiene que saltar a la vista:
  la alarma o el temporizador sonando, la acción principal de cada pantalla, la
  opción que recomienda la IA, el mes actual del gráfico y los récords del gym.
- Barra de abajo con etiquetas más legibles y una pastilla detrás de la pestaña activa.
- Fondo nuevo **Topography** (curvas de nivel en 3D) en lugar del GridScan.
- **Modo claro** con interruptor en la tuerquita.

**Funciones nuevas**

- Presupuesto: gastos fijos o del mes, y gráfico de los últimos 6 meses con la
  comparación contra el mes anterior. Los gastos de antes entran como fijos.
- Calendario: eventos que se repiten cada semana o cada mes, y aviso 1 hora antes.
- Armario: "¿Cuál te pusiste hoy?", el generador no repite lo de hoy ni lo de ayer,
  y un resumen de la prenda más usada y las que no usás.
- Gym: gráfico de progreso por ejercicio (historial en kg, se muestra en tu unidad)
  y temporizador de descanso entre series con el timbre del temporizador.

**Datos y seguridad**

- `navigator.storage.persist()` para que el navegador no borre los datos solo.
- Sonidos de alarmas en IndexedDB. De paso se corrigió que, al quitarle el sonido a
  una alarma, volviera a aparecer al recargar.
- Worker de la IA con límite diario por persona y total.

**Lighthouse**

- La app entraba con una animación desde `opacity:0`. Chrome nunca registraba
  contenido pintado y Lighthouse no podía medir (`NO_FCP`). Ahora arranca en `.01`.
- Contraste de `--muted` y `--faint` subido a 4,5:1 o más.
- `<meta charset>` en los primeros 1024 bytes (el comentario de arriba lo empujaba).
- Se puede hacer zoom (sin `user-scalable=no`) y hay meta descripción.

---

## Versiones anteriores

**Errores corregidos**

- El botón *Agregar Ejercicio* vivía dentro del `<div>` del estado vacío del gym,
  que nunca se cerraba. Apenas cargabas un ejercicio, el estado vacío se ocultaba
  y se llevaba el botón con él: quedabas sin forma de agregar más.
- La notificación de alarma abría la pestaña `alarmas`, pero el identificador real
  es `alarms`. Tocar la notificación no hacía nada.
- Sobraba un icono duplicado en el estado vacío de la rutina.

**Rendimiento**

- `saveStorage` reescribía en `localStorage` el audio de *todas* las alarmas en cada
  guardado, aunque solo hubieras tocado un interruptor. Como son Base64 de varios
  megabytes y `localStorage` escribe de forma síncrona, eso congelaba la interfaz.
  Ahora solo se escribe el audio que realmente cambió.
- El cronómetro buscaba sus nodos con `getElementById` 60 veces por segundo. Ahora
  usa un caché (`EL`) y solo reescribe los minutos cuando cambian.
- La cascada de listas eran ~15 líneas de selectores repetidos, una por lista. Ahora
  es un sistema único (`.stagger`) que cualquier lista nueva hereda con una clase.
- Fuera los bucles infinitos de brillo en la pestaña activa y el botón flotante: el
  compositor repintaba para siempre sin que nadie estuviera mirando.
- Las animaciones se congelan cuando la app queda en segundo plano.
- Las fotos del clóset cargan con `loading="lazy"` y `decoding="async"`.
- Dato muerto eliminado: los iconos de categoría del armario ya no se usaban.

**Privacidad**

- Política de seguridad de contenido que bloquea toda conexión saliente.
- `referrer: no-referrer`.
- Placa *Mecanismo* con el inventario de lo que se guarda y cuánto ocupa.

**Accesibilidad**

- Foco visible al navegar con teclado.
- `aria-label` en los botones que solo tienen icono.
- Con `prefers-reduced-motion` la máquina sigue ahí, quieta: el fondo es parte de la
  identidad de Vesta, así que no se borra, solo deja de girar.
