<p>Regla única: <strong>un documento vive en un solo lado.</strong> En el otro, solo el link.</p>
<h2>Qué vive en el wiki</h2>
<p>Todo lo que cambia seguido y lo consulta el equipo mientras trabaja:</p>
<ul>
<li>Convenciones de trabajo, DoD, modelo de datos</li>
<li>Estado de sprints, decisiones abiertas y ADR</li>
<li>Especificación funcional de los módulos en desarrollo</li>
</ul>
<h2>Qué vive en Drive</h2>
<p>Los entregables formales que van a la cátedra en formato Word, con firma y versión:</p>

Documento | Link
-- | --
Pliego de Condiciones Técnicas | Drive
Pliego con correcciones de cátedra | Drive
Alcance Funcional del Sistema | Drive
Proyecto Integral de Informatización | Drive
Product Backlog v2 | Drive
Product Backlog v1 (histórico) | Drive
Documento de SPRINTS | Drive
Planilla HISTORIAS DE USUARIO | Drive
Stock — pantallas, flujo y entidades | Drive
Quiénes somos | Drive

</body></html># Fuentes de Verdad

Regla única: **un documento vive en un solo lado.** En el otro, solo el link.

## Qué vive en el wiki

Todo lo que cambia seguido y lo consulta el equipo mientras trabaja:

- Convenciones de trabajo, DoD, modelo de datos
- Estado de sprints, decisiones abiertas y ADR
- Especificación funcional de los módulos en desarrollo

## Qué vive en Drive

Los entregables formales que van a la cátedra en formato Word, con firma y versión:

| Documento | Link |
|---|---|
| Pliego de Condiciones Técnicas | [[Drive](https://drive.google.com/file/d/1iCeGWXlDUTcTGfravWQxGVKiJK9wiMcV/view)](https://drive.google.com/file/d/1iCeGWXlDUTcTGfravWQxGVKiJK9wiMcV/view) |
| Pliego con correcciones de cátedra | [[Drive](https://drive.google.com/file/d/1XtWEyouUqgYzoCz2rMczgSf3JXuO3Wo7/view)](https://drive.google.com/file/d/1XtWEyouUqgYzoCz2rMczgSf3JXuO3Wo7/view) |
| Alcance Funcional del Sistema | [[Drive](https://drive.google.com/file/d/11d5YuUn_jyKazcxvgqjpSlYpWHjud0Lp/view)](https://drive.google.com/file/d/11d5YuUn_jyKazcxvgqjpSlYpWHjud0Lp/view) |
| Proyecto Integral de Informatización | [[Drive](https://drive.google.com/file/d/1zlvVmDLLWj7Z9aKRWBIAZNVJ5OO9kr7R/view)](https://drive.google.com/file/d/1zlvVmDLLWj7Z9aKRWBIAZNVJ5OO9kr7R/view) |
| Product Backlog v2 | [[Drive](https://drive.google.com/file/d/1-GifDuMNMhbLuCFfVwaKcBTG-uPn-ynd/view)](https://drive.google.com/file/d/1-GifDuMNMhbLuCFfVwaKcBTG-uPn-ynd/view) |
| Product Backlog v1 (histórico) | [[Drive](https://drive.google.com/file/d/1lVSb3ULTEv5E7n4IzDi9oDvLpfMxhU37/view)](https://drive.google.com/file/d/1lVSb3ULTEv5E7n4IzDi9oDvLpfMxhU37/view) |
| Documento de SPRINTS | [[Drive](https://docs.google.com/document/d/1xXcV2t_zwHSWlbMQ429Y4y0JUXgDCbdEja1OFbUZ9YU/edit)](https://docs.google.com/document/d/1xXcV2t_zwHSWlbMQ429Y4y0JUXgDCbdEja1OFbUZ9YU/edit) |
| Planilla HISTORIAS DE USUARIO | [[Drive](https://docs.google.com/spreadsheets/d/1sZlALgua3AOPKL19f5GCh9-eoCKW2pFhN-kv53i588I/edit)](https://docs.google.com/spreadsheets/d/1sZlALgua3AOPKL19f5GCh9-eoCKW2pFhN-kv53i588I/edit) |
| Stock — pantallas, flujo y entidades | [[Drive](https://docs.google.com/document/d/1OpHghrLh5vWFbtE4L8AWbRUSD9lO4aDnHPlw8-T-hAc/edit)](https://docs.google.com/document/d/1OpHghrLh5vWFbtE4L8AWbRUSD9lO4aDnHPlw8-T-hAc/edit) |
| Quiénes somos | [[Drive](https://drive.google.com/file/d/1lAbqdcTQhbBNRxvQGRVd9LwxVUePC7Bh/view)](https://drive.google.com/file/d/1lAbqdcTQhbBNRxvQGRVd9LwxVUePC7Bh/view) |

## Qué vive en el repositorio

- Código fuente y migraciones SQL
- Especificación OpenAPI/Swagger (se genera desde el código, no se escribe a mano en el wiki)
- Diagramas ER y UML en formato editable, versionados junto al esquema que describen

> El DoD pide que el modelo entidad-relación se actualice con el código. Mantené el archivo fuente del diagrama en `/docs` del repo y desde el wiki linkealo. Si lo copiás acá, en tres sprints van a estar desincronizados.

## Tabla de decisión rápida

| Pregunta | Respuesta |
|---|---|
| ¿Lo va a leer un profesor con formato de entrega? | Drive |
| ¿Lo consulta el equipo mientras programa? | Wiki |
| ¿Tiene que cambiar en el mismo PR que el código? | Repositorio |
| ¿Se está copiando en dos lugares? | Elegí uno y borrá el otro |