# Estándar de catalogación e indización · v1.0

## Alcance
Who's Who in the Cuban Exile es un repertorio bibliográfico y documental de personalidades cubanas en el exterior de todas las épocas. La selección inicial no es un ranking ni un censo exhaustivo. Recupera referencias existentes y añade resúmenes informativos originales para evitar dispersión, duplicación y búsquedas innecesarias.

## Campos normalizados
La unidad documental de este repertorio es la ficha de persona. Cada ficha Markdown tiene YAML como fuente canónica y una presentación legible regenerable. No crear campos públicos vacíos. Todos los campos son ampliables, y no se altera un identificador una vez asignado.

| Campo YAML | Tipo | Obligatorio | Uso |
|---|---|---|---|
| id | texto | Sí | Identificador permanente, WW-0001… |
| nombre | texto | Sí | Nombre preferido de presentación |
| entrada | texto | Sí | Encabezamiento alfabético de nombre |
| nombre_alternativo | lista | No | Variantes y seudónimos comprobados |
| nacimiento / fallecimiento | texto ISO | No | Año, fecha completa cuando se conoce |
| lugar_nacimiento / lugar_fallecimiento | texto | No | Lugar documentado |
| emigracion | texto | No | Fecha, país o contexto documentado |
| resumen | texto | Sí | Descripción informativa original, no elogio |
| profesiones | lista | Sí | Ocupaciones y funciones documentadas |
| formacion | lista | No | Estudios, títulos y entidades |
| trayectoria | lista | No | Principales etapas y cargos |
| reconocimientos | lista | No | Premios, distinciones y fechas |
| materias | lista | Sí | Términos temáticos normalizados |
| instituciones | lista | No | Entidades asociadas con la trayectoria |
| lugares | lista | No | Lugares relacionados, preferiblemente ciudad y país |
| sitio_web | URL | No | Sitio oficial o perfil del proyecto propio |
| redes_sociales | lista de objetos | No | plataforma, url, nota; enlaces públicos, sin contactos privados |
| obras | lista de objetos | No | Títulos, responsabilidades y referencias |
| fuentes | lista de objetos | Sí | Documentación consultada, enlaces y descripciones originales |
| relacionados | lista de ID | No | Personalidades vinculadas; IDs existentes |
| nota | texto | No | Discrepancias y límites, referencias sin comprobar, no datos inventados |
| fecha_revision | texto ISO | Sí | Fecha de revisión de fuentes |

## Obras
Campos: titulo, responsabilidad, fuente (ID local Fxx), tipo, anio, editorial, isbn, otros_responsables, resumen. Solo los tres primeros son necesarios por obra; consignar los otros si están documentados. Un ISBN debe corresponder a una edición determinada. No confundir la persona que es materia de un libro con su autor. El enlace puede remitir a ficha editorial, catálogo, índice, repositorio, texto completo, compra, reseña o fuente que acredita el título: describir la modalidad sin prometer acceso inexistente.

## Fuentes
Campos: id (F01, F02… en cada persona), titulo, entidad, url, tipo, resumen, ubicacion, signatura, identificador, acceso. Los seis primeros son necesarios. Modalidades distinguidas: acceso digital, inventario, registro de catálogo, compra, biografía, entrevista y búsqueda. La disponibilidad de préstamo o venta es variable. Una búsqueda no confirma una existencia; si el destino no se pudo abrir, anotarlo. No reproducir colecciones, índices, inventarios ni discografías públicas ya disponibles. El resumen explica el contenido y utilidad de la fuente. Añadir el enlace directo y el texto completo únicamente cuando esté disponible legalmente.

## Puntos de acceso
Personalidades, títulos, autores/responsables, materias, instituciones y lugares; profesión como acceso adicional. Los índices se generan a partir de los campos de las fichas. Una misma obra puede aparecer vinculada a varias personas; el índice de títulos agrupa encabezamientos iguales. La colección o inventario externo no se desglosa si ya lo hace la institución responsable.

## Control documental
1. Catalogar los datos comprobables disponibles, primero fuentes originales e institucionales.
2. Indizar por nombres, materias, instituciones, profesiones y geografía.
3. Enlazar primero los recursos originales y preferir registros estables. Cuando se localice una edición en varias instituciones o comercios, agregar referencias alternativas.
4. Registrar contradicciones relevantes en nota, no suponer fechas ni cargos actuales; evitar hacer público un campo vacío.
5. Enriquecer y corregir posteriormente sin modificar los identificadores asignados. No replicar los artículos originales ni utilizar imágenes sin derechos comprobados.

El índice público y el JSON comparten un único conjunto de fichas. No constituyen un catálogo de existencias en tiempo real.

## Ficha nominal provisional

Durante la captura de nombres puede crearse una ficha con `id`, `nombre`, `entrada` y `estado: pendiente`. No completar campos biográficos, materias, profesiones ni fuentes hasta investigar. Es una excepción temporal a los campos exigidos para una ficha documentada. El buscador permite localizarla por nombre o apellido y muestra que está pendiente. Al investigar se conserva el ID y se aplica el estándar completo.
