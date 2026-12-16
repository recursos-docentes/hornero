<p align="center">
  <img src="hornero-icono.svg" alt="Hornero" width="120">
</p>

<h1 align="center">Hornero</h1>

**Hornero** es una herramienta web para armar los horarios de los docentes y controlar el uso de los salones y espacios de un centro educativo, de modo que nunca se asigne dos veces el mismo lugar, grupo o docente en el mismo momento.

🌐 **Usar la aplicación:** https://recursos-docentes.github.io/hornero/

No necesita instalación, registro ni servidor: es una única página (`index.html`) que funciona en el navegador. Los datos se guardan en el propio navegador del equipo y no se envían a ningún sitio.

---

## ¿Qué permite hacer?

- **Docentes:** cargar cada docente con todos sus horarios (grupo, materia, día, hora, cantidad de horas), tanto **horas de clase** como **horas de coordinación**. Muestra el total de horas de clase + coordinación.
- **Grupos:** registrar la cantidad aproximada de alumnos y el salón habitual de cada grupo.
- **Salones y espacios:** cargar todos los lugares (salones, sala de informática, cocina, laboratorio, etc.) con su **capacidad** y su **cantidad de ambientes iguales** (por ejemplo, la sala de informática con 2 ambientes).
- **Disponibilidad:** elegir día y hora y ver al instante qué salones están libres, ocupados o completos, y a cuáles les entra un grupo de determinado tamaño.
- **Horarios:** ver la grilla **por día** (todos los grupos, con docente y lugar en cada celda), **por docente** (para comprobar que no tiene el mismo día y hora asignado dos veces) y como lista completa.
- **Salones:** ver la ocupación semanal de cada salón o espacio, por turno.
- **Conflictos:** detección automática de
  - más grupos a la vez en un espacio que ambientes disponibles,
  - un docente en dos lugares al mismo tiempo,
  - un grupo con dos clases superpuestas,
  - grupos con más alumnos que la capacidad del salón.
- **Turnos:** matutino, vespertino y vespertino-nocturno. Los choques se calculan sobre los horarios reales, por lo que los turnos que se superponen se controlan correctamente.

## Cómo empezar

1. Abrir https://recursos-docentes.github.io/hornero/
2. En **Configuración y datos**, cargar los **salones y espacios** (con capacidad y cantidad de ambientes).
3. Opcional: **Importar Excel de horarios** para traer las clases ya armadas (se crean los grupos automáticamente; los docentes se asignan después con *Editar*). Requiere conexión a internet para cargar el lector de Excel.
4. En **Docentes**, agregar cada docente y cargar sus horarios y grupos.
5. En **Grupos**, completar alumnos aproximados y salón habitual.
6. Consultar **Disponibilidad**, **Horarios**, **Salones** y **Conflictos** cuando haga falta.

## Sus datos y las copias de respaldo

- La información queda guardada **en el navegador** del equipo donde se usa. Si se cambia de equipo, de navegador o de dirección web, esos datos no se trasladan solos.
- Usar **Guardar archivo** (genera `hornero.json`) para hacer una copia de respaldo y **Abrir archivo** para recuperarla en otro equipo o navegador.
- **Exportar CSV** (`hornero.csv`) genera una tabla para leer o imprimir en Excel; no sirve para restaurar datos.
- **Vaciar todo** borra docentes, grupos y clases: conviene guardar un archivo antes.

## Publicación en GitHub Pages

1. Subir `index.html` (este mismo archivo, con ese nombre) a la raíz del repositorio.
2. En el repositorio: **Settings → Pages**, elegir la rama principal y la carpeta raíz (`/`).
3. La página queda disponible en https://recursos-docentes.github.io/hornero/
4. Para actualizar la aplicación, reemplazar `index.html` por la versión nueva.

## Detalles técnicos

- Una sola página HTML con CSS y JavaScript propios, sin frameworks ni dependencias que instalar.
- Almacenamiento local con `localStorage`.
- Importación de Excel con la librería SheetJS, cargada desde internet solo cuando se usa esa función.

---

<p align="center">
  Recurso diseñado por Prof. Elizabeth Izquierdo · 2026<br>
  Para sugerencias, aportes, etc., escribir a <a href="mailto:eliza17.info@gmail.com">eliza17.info@gmail.com</a>
</p>
