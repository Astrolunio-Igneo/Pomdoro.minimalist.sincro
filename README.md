# Pomodoro sincronizado
## Vista previa

![Funcionamiento de Pomodoro sincronizado](IMG-20261225-WA0032.jpg)

Un temporizador Pomodoro visual, adaptable a computadora y celular, con registro de sesiones, jardín de progreso y sincronización entre dispositivos.

## Contenido

- [1. Cómo usar el Pomodoro](#1-cómo-usar-el-pomodoro)
- [2. Funciones](#2-funciones)
- [3. Registro y estadísticas](#3-registro-y-estadísticas)
- [4. Sincronizar dos dispositivos](#4-sincronizar-dos-dispositivos)
- [5. Descargar y restaurar el registro](#5-descargar-y-restaurar-el-registro)
- [6. Publicar tu propia copia en GitHub Pages](#6-publicar-tu-propia-copia-en-github-pages)
- [7. Preguntas frecuentes y limitaciones](#7-preguntas-frecuentes-y-limitaciones)

---

## 1. Cómo usar el Pomodoro

1. Abrí la página en tu navegador.
2. Elegí uno de los tres modos: **Enfoque**, **Descanso corto** o **Descanso largo**.
3. Si lo necesitás, abrí **Ajustar minutos** y cambiá la duración de cada modo.
4. Presioná **Iniciar** para comenzar.
5. Presioná **Pausar** cuando quieras detener temporalmente la cuenta regresiva.
6. Presioná **Reiniciar** para volver al tiempo completo del modo seleccionado.

### Ciclo automático

Al terminar un período de enfoque, el temporizador registra un Pomodoro y pasa automáticamente al descanso correspondiente:

- Después de los primeros tres Pomodoros del ciclo: descanso corto.
- Después del cuarto Pomodoro: descanso largo.
- Al terminar un descanso: vuelve al modo Enfoque.

El ciclo continúa automáticamente. Podés cambiar de modo manualmente en cualquier momento.

### Duraciones

Los valores iniciales son:

| Modo | Duración inicial |
|---|---:|
| Enfoque | 25 minutos |
| Descanso corto | 5 minutos |
| Descanso largo | 15 minutos |

Los minutos se pueden personalizar desde **Ajustar minutos**. El enfoque admite de 1 a 180 minutos; el descanso corto, de 1 a 60; y el largo, de 1 a 90.

## 2. Funciones

### Temporizador y apariencia

- Interfaz adaptable a pantallas de celular y computadora.
- Indicador circular del tiempo restante.
- Cambio visual entre enfoque y descanso.
- Ocultamiento automático de controles tras unos segundos de inactividad mientras el temporizador está funcionando.
- Botón **⛶** para pantalla completa, cuando el navegador lo permite.

### Sonidos y notificaciones

La primera vez puede aparecer una ventana para elegir si querés activar las campanadas.

Desde el menú **⋮**, en la sección **Sonido y avisos**, podés:

- Activar o desactivar el sonido.
- Probar las campanadas.
- Ajustar el volumen.
- Solicitar permiso para las notificaciones del navegador.

**Importante:** las notificaciones dependen del permiso del navegador y de sus políticas. El sonido también puede requerir una primera interacción del usuario para que el navegador permita reproducirlo.

### Música propia

El botón **♫** permite seleccionar archivos de audio de tu dispositivo. Podés elegir varios archivos y usar los controles para reproducir, pausar y pasar a la pista anterior o siguiente.

La música se reproduce desde los archivos que seleccionaste; no incluye una biblioteca musical en línea.

### Jardín Zen 🌿

El Jardín Zen convierte el progreso acumulado en árboles:

- Cada Pomodoro de enfoque completado suma un árbol al total.
- Se desbloquean distintas especies al alcanzar determinados hitos.
- El jardín muestra el progreso acumulado y los próximos desbloqueos.

El jardín utiliza gráficos 3D. Si el navegador o el dispositivo no admite WebGL, esta visualización puede no estar disponible.

### Guardado automático

El estado del temporizador, las duraciones y el registro se guardan en el almacenamiento local del navegador (`localStorage`).

Esto permite conservar los datos en el mismo navegador y dispositivo entre visitas. **No equivale a una copia de seguridad:** si borrás los datos del sitio, cambiás de navegador o dispositivo, o usás navegación privada, podés perderlos.

## 3. Registro y estadísticas

Abrí el menú **⋮** para consultar el registro.

Se muestran:

- Pomodoros y minutos acumulados hoy.
- Resumen de la semana.
- Resumen del mes.
- Calendario mensual con la actividad diaria.

El registro cuenta los períodos de **Enfoque** completados. Los descansos no suman Pomodoros.

## 4. Sincronizar dos dispositivos

La función **Conectar dispositivos** permite compartir el estado del temporizador entre dos navegadores mediante un código común.

1. Abrí el Pomodoro en el primer dispositivo.
2. Entrá al menú **⋮**.
3. En **Conectar dispositivos**, escribí un código fácil de reproducir, usando letras o números.
4. Presioná **Conectar**.
5. Abrí la misma página en el segundo dispositivo.
6. Escribí exactamente el mismo código y presioná **Conectar**.
7. Esperá a que aparezca el estado de conexión.

Cuando se conectan, se comparte el estado del temporizador y las acciones de control. La música seleccionada en un dispositivo no transfiere el archivo de audio al otro: el otro dispositivo necesita tener sus propios archivos si quiere reproducir música.

**Privacidad del código:** usá un código poco predecible y no lo publiques. El código identifica la sala de conexión, pero no debe considerarse una contraseña ni un sistema de seguridad para información sensible.

**Requisitos:** hace falta conexión a Internet para la sincronización. La función utiliza PeerJS y su infraestructura de conexión; si el servicio externo no está disponible, la conexión puede fallar. La sincronización no es un servidor privado propio.

## 5. Descargar y restaurar el registro

Desde el menú **⋮**, sección **Registro**:

### Descargar JSON

Presioná **Descargar JSON**. Se guardará un archivo con nombre similar a `pomodoro-AAAA-MM-DD.json`.

Este archivo contiene el registro de actividad, no una copia completa de la aplicación ni de todos los ajustes.

### Cargar JSON

1. Presioná **Cargar JSON**.
2. Elegí un archivo JSON exportado por este Pomodoro.
3. Si el archivo es válido, se incorporará su registro al actual.

La importación combina los datos por fecha conservando el mayor valor registrado para cada día; no suma duplicados como si fueran sesiones nuevas. Guardá una copia del JSON en un lugar seguro.

---

## 6. Publicar tu propia copia en GitHub Pages

Esta guía crea una **página independiente**, alojada desde otro repositorio de GitHub. No modifica el repositorio ni la página original.

### Resultado esperado

Vas a tener:

- La página original, sin cambios.
- Un segundo repositorio, con tu propia copia del HTML.
- Una dirección independiente de GitHub Pages, por ejemplo:

`https://TU-USUARIO.github.io/MI-POMODORO/`

### Paso 1. Descargar el HTML de GitHub

1. Abrí el repositorio original en GitHub.
2. Entrá al archivo `index.html`.
3. Presioná **Raw** para abrir el código sin formato, o usá el botón **Download raw file** si aparece.
4. Guardá el archivo en tu dispositivo con el nombre exacto `index.html`.

También podés descargar el repositorio completo desde **Code → Download ZIP**. En ese caso, descomprimí el ZIP y localizá el `index.html`.

> Para esta aplicación, el archivo principal es `index.html`. No necesitás copiar el repositorio entero si solo querés publicar esa página.

### Paso 2. Crear un repositorio nuevo

1. Iniciá sesión en GitHub.
2. Abrí [https://github.com/new](https://github.com/new).
3. Elegí un nombre, por ejemplo `mi-pomodoro`.
4. Seleccioná **Public** si querés publicarlo gratuitamente con GitHub Pages en la configuración habitual.
5. Podés marcar **Add a README file**.
6. Presioná **Create repository**.

Asegurate de crear un repositorio nuevo, no de editar ni reemplazar archivos del original.

### Paso 3. Subir tu HTML

1. Dentro del repositorio nuevo, presioná **Add file → Upload files**.
2. Seleccioná tu archivo `index.html`.
3. Esperá a que termine la carga.
4. Presioná **Commit changes** para guardar los archivos.

La estructura debe quedar así:

```text
mi-pomodoro/
├── index.html
└── README.md
```

El archivo `index.html` tiene que estar en la raíz del repositorio, no dentro de una carpeta adicional.

### Paso 4. Activar GitHub Pages

1. Entrá en **Settings** del repositorio nuevo.
2. En el menú lateral, abrí **Pages**.
3. En **Build and deployment**, elegí **Deploy from a branch**.
4. En **Branch**, seleccioná `main`.
5. En la carpeta, seleccioná `/(root)`.
6. Presioná **Save**.

GitHub va a publicar el sitio. Esperá unos minutos y volvé a **Settings → Pages** para consultar la dirección que te asignó.

### Paso 5. Comprobar que funciona

Abrí la URL publicada y probá:

- Cambiar entre Enfoque y descansos.
- Iniciar, pausar y reiniciar.
- Ajustar las duraciones.
- Abrir el menú de estadísticas.
- Exportar el registro JSON.
- Probar el Jardín Zen.
- Conectar dos dispositivos, si necesitás esa función.

Si no aparece la página, comprobá que `index.html` esté en la raíz, que Pages esté configurado en `main` y `/(root)`, y esperá unos minutos más.

### Paso 6. Actualizar tu copia en el futuro

Cuando quieras incorporar una versión nueva:

1. Descargá el nuevo `index.html` desde el repositorio original.
2. Abrí tu repositorio independiente.
3. Subí el archivo nuevo con **Add file → Upload files**.
4. Confirmá el reemplazo y presioná **Commit changes**.

Esto actualiza solamente tu copia. La página original no se modifica.

---

## 7. Preguntas frecuentes y limitaciones

### ¿Mi copia puede tumbar el servidor o la página original?

No. GitHub Pages publica tu sitio desde el repositorio que configuraste. Tu copia tiene su propio repositorio y URL; subir cambios a ese repositorio no modifica el original.

### ¿La aplicación funciona sin Internet?

El HTML contiene la lógica y los estilos, pero esta versión carga recursos externos:

- Three.js desde cdnjs, para las escenas 3D.
- PeerJS desde jsDelivr, para la sincronización entre dispositivos.
- Quicksand desde Google Fonts, para la tipografía.

Por eso, **no es completamente autónoma ni 100 % offline** tal como está. Si no hay Internet, las funciones que dependen de esos recursos pueden no funcionar. El temporizador y parte de la interfaz pueden seguir funcionando, pero no se garantiza toda la experiencia.

### ¿Publicar una copia duplica el registro?

No. Cada navegador y origen web tiene su propio almacenamiento local. La página original y tu copia independiente no comparten automáticamente el `localStorage`. Si querés trasladar el registro, exportalo desde una página e importalo en la otra mediante JSON.

### ¿Puedo cambiar el nombre o el diseño?

Sí. Podés editar el título, los estilos y el código de tu propio `index.html`. Hacé esos cambios únicamente en tu repositorio independiente para mantener intacta la versión original.

---

**Proyecto:** Pomodoro sincronizado  
**Archivo principal:** `index.html`  
**Publicación recomendada:** GitHub Pages desde un repositorio independiente.
