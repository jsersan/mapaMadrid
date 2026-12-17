# 🗺️ Mapa Madrid

Aplicación web que muestra sobre un mapa de Google los centros educativos de la Comunidad de Madrid, con filtros por tipo de centro.

[![GitHub](https://img.shields.io/badge/GitHub-jsersan%2FmapaMadrid-181717?logo=github)](https://github.com/jsersan/mapaMadrid)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Google Maps](https://img.shields.io/badge/Google%20Maps-API-4285F4?logo=googlemaps&logoColor=white)](https://developers.google.com/maps)

## 📋 Descripción

**Mapa Madrid** es una aplicación web estática que representa en un mapa interactivo los centros educativos de la Comunidad de Madrid. La aplicación carga un fichero JSON con los datos de los centros y coloca un marcador por cada uno de los que coinciden con el tipo seleccionado.

El proyecto nace como un ejercicio práctico de integración de Google Maps con datos abiertos. No utiliza backend, base de datos ni frameworks: toda la lógica se ejecuta en el navegador mediante HTML, CSS y JavaScript.

Por defecto, la aplicación muestra los **Institutos de Educación Secundaria (IES)**, aunque el filtro puede modificarse fácilmente para visualizar otros tipos de centros educativos.

## ✨ Características

- 🗺️ Mapa interactivo centrado en la Comunidad de Madrid.
- 🎓 Visualización de centros educativos geolocalizados.
- 🔎 Filtrado por tipo de centro mediante una cadena de texto.
- 📍 Un marcador por cada centro que coincide con el filtro.
- 🪟 Ventana emergente con el nombre del centro.
- 📦 Datos cargados desde un fichero JSON local.
- 🚀 Sin dependencias, sin instalación de paquetes y sin build.
- 🧩 Código sencillo y fácil de adaptar a otros conjuntos de datos.

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página y contenedor del mapa |
| CSS3 | Estilos del mapa y diseño a pantalla completa |
| JavaScript (ES6+) | Carga de datos, creación del mapa y gestión de marcadores |
| Google Maps JavaScript API | Renderizado del mapa, marcadores y ventanas de información |
| JSON | Almacenamiento local de los centros educativos |
| XMLHttpRequest | Lectura del fichero `centrosEduacionMadrid.json` |

## 📁 Estructura del proyecto

```text
mapaMadrid/
├── centrosEduacionMadrid.json   # Datos de los centros educativos
├── css/
│   └── styles.css               # Estilos del mapa y de la página
├── script/
│   └── app.js                   # Lógica del mapa, filtro y marcadores
├── index.html                   # Página principal y carga de Google Maps
├── LICENSE                      # Licencia GPL-3.0
└── README.md                    # Documentación del proyecto
```

## 🚀 Puesta en marcha

### Requisitos previos

- Un navegador web moderno (Chrome, Firefox, Edge o Safari).
- Una clave válida de Google Maps JavaScript API.
- Python 3, Node.js o cualquier servidor HTTP local para servir los archivos.

> No es necesario instalar dependencias ni ejecutar `npm install`.

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/mapaMadrid.git
cd mapaMadrid
```

### 2. Configurar la clave de Google Maps

Abre `index.html` y sustituye `APIKEY` por tu clave real:

```html
<script
  type="text/javascript"
  src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY">
</script>
```

Es recomendable restringir la clave en Google Cloud Console por:

- Dominios o direcciones IP desde las que se va a utilizar.
- API de Maps JavaScript.
- Cuotas y alertas de facturación.

No publiques una clave sin restricciones en un repositorio público.

### 3. Arrancar un servidor local

La aplicación carga el JSON mediante `XMLHttpRequest`, por lo que conviene servir los archivos por HTTP en lugar de abrir `index.html` directamente con el protocolo `file://`.

Con Python:

```bash
python3 -m http.server 8000
```

Con Node.js:

```bash
npx serve .
```

Después abre:

```text
http://localhost:8000
```

## 🔧 Cómo funciona

1. `index.html` carga la API de Google Maps, la hoja de estilos y el script `script/app.js`.
2. Al cargar la página, `app.js` inicializa el mapa centrado en la Comunidad de Madrid.
3. Se solicita el fichero `centrosEduacionMadrid.json` mediante `XMLHttpRequest`.
4. Al recibir los datos, se recorren todos los centros del array.
5. Se comprueba que el centro tenga coordenadas y que su título empiece por el patrón seleccionado.
6. Las coordenadas se convierten a formato numérico y se crea un marcador por centro.
7. Cada marcador se asocia a una ventana de información con el nombre del centro.
8. Al pulsar un marcador, se muestra el nombre del centro seleccionado.

## 🔎 Filtro de centros educativos

El tipo de centro que se muestra se controla con la variable `patron` de `app.js`:

```javascript
let patron = "Instituto de Educación Secundaria";
```

La comparación no distingue entre mayúsculas y minúsculas y se realiza sobre el inicio del título del centro. Algunos valores que pueden utilizarse son:

```javascript
let patron = "Centro integrado";
let patron = "Centro de estudios";
let patron = "Centro de enseñanza";
let patron = "Centro privado de Educación de Adultos";
let patron = "Centro Privado de Formación Profesional";
let patron = "Centro de Formación Profesional";
let patron = "Escuela Infantil Pública";
let patron = "Instituto de Educación Secundaria";
let patron = "Centro de Educación de Personas Adultas (CEPA)";
let patron = "Escuela Infantil";
let patron = "Centro de Educación Especial";
```

Para mostrar varios tipos de centros a la vez, sería necesario adaptar la condición para aceptar una lista de patrones en lugar de una única cadena.

## 📊 Origen y formato de los datos

Los datos proceden de los conjuntos de datos abiertos de centros educativos de la Comunidad de Madrid. El repositorio incluye una instantánea local en el fichero `centrosEduacionMadrid.json`.

Cada elemento del array utiliza una estructura similar a esta:

```json
{
  "title": "Instituto de Educación Secundaria ...",
  "location": {
    "latitude": 40.4165,
    "longitude": -3.70256
  }
}
```

Los campos utilizados por la aplicación son:

| Campo | Descripción |
|---|---|
| `title` | Nombre y tipo del centro educativo |
| `location.latitude` | Latitud de la ubicación |
| `location.longitude` | Longitud de la ubicación |

> La exactitud, cobertura y actualización de los datos dependen de la fuente original. El fichero incluido es una copia estática y no se actualiza automáticamente.

## 🗺️ Configuración del mapa

El mapa se inicializa en `script/app.js` con las siguientes coordenadas y nivel de zoom:

```javascript
const LatLong = {
    lat: 40.4165,
    lng: -3.70256
};

this.mapa = new google.maps.Map(document.getElementById('mapa'), {
    center: LatLong,
    zoom: 12
});
```

Puedes modificar `lat`, `lng` y `zoom` para centrar la vista en otra zona o ampliar el área visible.

## 🎨 Personalización

### Cambiar el tipo de centro mostrado

Modifica la variable `patron` al principio de `colocarPines`:

```javascript
let patron = "Centro de Formación Profesional";
```

El valor debe coincidir con el inicio del campo `title` de los centros que quieras mostrar.

### Cambiar el icono de los marcadores

En `script/app.js`:

```javascript
var iconBase = 'https://maps.google.com/mapfiles/kml/shapes/';
var icons = {
    capital: {
        name: 'capital',
        icon: iconBase + 'capital_big_highlight.png'
    }
};
```

Puedes sustituir la URL por un icono propio, un marcador SVG o una imagen alojada en el proyecto.

### Cambiar el fichero de datos

Modifica la variable `fichero` al principio de `script/app.js`:

```javascript
let fichero = 'centrosEduacionMadrid.json';
```

El nuevo fichero debe mantener la estructura de `title` y `location` que espera la aplicación, o adaptar la función `colocarPines` al nuevo formato.

### Mostrar más información en la ventana

Actualmente la ventana solo muestra el nombre del centro. Puedes ampliar `crearInfoWindow` para incluir dirección, teléfono, correo electrónico, sitio web o cualquier otro campo disponible en el JSON.

## 🌐 Despliegue

Al tratarse de una web estática, puede publicarse en cualquier servicio de alojamiento de archivos estáticos:

- GitHub Pages.
- Netlify.
- Vercel.
- Cloudflare Pages.
- Un servidor web propio con Nginx o Apache.

Pasos generales para GitHub Pages:

1. Sube los cambios a la rama principal.
2. Entra en **Settings → Pages** del repositorio.
3. Selecciona la rama y la carpeta raíz.
4. Guarda la configuración y espera a que se publique el sitio.
5. Restringe la clave de Google Maps al dominio de GitHub Pages.

## ⚠️ Limitaciones y notas técnicas

- La aplicación depende completamente de Google Maps JavaScript API.
- La clave incluida en el código debe sustituirse antes de usar el proyecto.
- El fichero JSON es una instantánea estática: los centros no se actualizan solos.
- El filtro solo comprueba el inicio del título y distingue entre tipos de centro con nombres similares.
- La aplicación únicamente muestra el nombre del centro en la ventana de información.
- El proyecto no incluye pruebas automatizadas ni proceso de compilación.
- Algunos centros pueden no aparecer si no tienen coordenadas o si su título no coincide exactamente con el patrón.

## 🧭 Posibles mejoras

- [ ] Añadir un selector visual para elegir el tipo de centro.
- [ ] Permitir mostrar varios tipos de centros simultáneamente.
- [ ] Incluir dirección, teléfono, web y correo en la ventana de información.
- [ ] Añadir búsqueda por nombre o municipio.
- [ ] Incorporar filtros por distrito o código postal.
- [ ] Mostrar el número total de centros encontrados.
- [ ] Agrupar marcadores para mejorar el rendimiento.
- [ ] Añadir geolocalización del usuario.
- [ ] Calcular la ruta hasta un centro seleccionado.
- [ ] Sustituir `XMLHttpRequest` por `fetch`.
- [ ] Gestionar errores de red y respuestas vacías.
- [ ] Externalizar la clave de API y la configuración.
- [ ] Añadir pruebas y validación del JSON.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama con un nombre descriptivo:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza los cambios y prueba la aplicación en local.
4. Haz commit de tus cambios:

```bash
git commit -m "Añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre una pull request describiendo el cambio.

También puedes abrir una issue para reportar errores, sugerir mejoras o comentar cualquier aspecto del proyecto.

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0**. Consulta el fichero [LICENSE](LICENSE) para obtener el texto completo.

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [jsersan/mapaMadrid](https://github.com/jsersan/mapaMadrid)

## ⚖️ Aviso legal

Este proyecto es una herramienta independiente y no está afiliado a la Comunidad de Madrid ni a Google. Los datos de centros educativos pertenecen a sus organismos emisores y deben verificarse siempre en la fuente oficial antes de tomar cualquier decisión basada en ellos.

---

Hecho con ❤️ para explorar los centros educativos de la Comunidad de Madrid.
