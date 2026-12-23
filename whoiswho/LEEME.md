# Who's Who in the Cuban Exile

**Quién es quién en el exilio cubano** — Repertorio bibliográfico y documental de Cubanos Exitosos en el Mundo.

## Cómo consultar
1. Descomprimir el ZIP en una carpeta.
2. Abrir `index.html` en el navegador. Es una versión local autocontenida: el buscador no necesita conexión, aunque los enlaces externos sí.
3. La portada muestra el total, el buscador y las iniciales disponibles del apellido; no lista fichas. Escribir una consulta o pulsar una inicial para descubrir las fichas. Limpiar vuelve a ocultarlas. Buscar sin necesidad de escribir tildes. Se puede limitar la consulta a personalidad, título, autor, materia, institución, lugar o profesión. Pulsar una ficha para desplegar la información y consultar las fuentes.
4. Los enlaces de índices abren páginas HTML navegables en `indices/`. Cada nombre conduce a su ficha completa en el buscador. Los índices Markdown se conservan como fuente editorial.

## Cómo ampliar
- `personas/`: fichas originales en Markdown con metadatos YAML y un ID permanente.
- `INDICE.md`, `AUTORES.md`, `TITULOS.md`, `MATERIAS.md`, `INSTITUCIONES.md`, `LUGARES.md`, `PROFESIONES.md`, `FUENTES.md`: índices derivados.
- `ESTANDAR.md`: modelo y criterios.
- `indices/`: páginas HTML de los ocho índices, generadas automáticamente; no requieren complementos de Apache.
- `datos.json`: estructura destinada a integración en un buscador.
- `generar.py`: regeneración de los índices, cuerpo de fichas, JSON y página de consulta (Python 3 + PyYAML). Editar primero YAML; conservar ID y nomenclatura de fichas. Ejecutar desde la carpeta: `python3 generar.py`.

## Estado de esta entrega
Quinta entrega acumulativa: 370 fichas (66 investigadas anteriormente y 304 registros nominales pendientes); IDs WW-0001 a WW-0066 conservados. Las fichas nuevas no contienen información biográfica ni referencias; su elegibilidad y grafía se verificarán después. Bibliografías selectivas, no exhaustivas. Se enlazan registros de biblioteca, perfiles, editoriales, entrevistas e inventarios ya localizados. Algunas plataformas impidieron comprobar el contenido directo; las limitaciones quedan anotadas en las fichas. No se certifican existencias en biblioteca o disponibilidad comercial. No se han añadido fotos ni transcrito masivamente los índices externos.

- `CONTROL_VIDEOS.md`: control interno de los doce episodios de la playlist recibidos desde YouTube Studio. No publicar el control interno. Los enlaces individuales todavía no fueron facilitados.

- `CONTROL_CUBANS_EPIC_JOURNEY.md`: control bibliográfico interno de 31 colaboradores del libro, con referencias a páginas iniciales, fichas existentes y pendientes. Se distingue autoría de pertenencia al exilio. No publicar los controles editoriales.

- `CONTROL_CUBANS_IN_AMERICA.md`: control de Academia (20 nuevas fichas, 2 existentes y 6 nombres visibles pendientes); no publicar.

- `CONTROL_INCORPORACION_NOMINAL.md`: control de incorporación de la lista general facilitada por el editor; no publicar.
