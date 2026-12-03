---
slug: "how-i-write-jira-tickets-with-ai-and-adf"
locale: "es"
title: "Cómo preparo tickets de Jira sin rehacer el formato"
description: "Cómo reutilizo una plantilla de Jira Cloud con IA y Atlassian Document Format, desde la API hasta la revisión del ticket pegado."
date: "2026-12-03T00:00:00.000Z"
draft: false
type: "Blog"
cluster: "portfolio-projects-case-studies"
tags: ["Jira", "Atlassian Document Format", "IA"]
audio: ""
sourceImage: ""
imageAlt: "Un bloque JSON se divide en nodos de documento y se convierte en un ticket con casillas."
image: "/images/blog/how-i-write-jira-tickets-with-ai-and-adf-1400.webp"
canonical: ""
featured: false
downloadUrl: ""
downloadText: ""
---

<p>Empecé a usar ChatGPT para redactar historias de usuario, documentar bugs y ordenar criterios de aceptación. A veces el texto ya estaba listo para revisar y, aun así, al llevarlo a Jira me tocaba volver a montar los paneles de color, convertir listas en casillas y rehacer alguna tabla. Era en ese último traslado donde perdía la estructura de la plantilla del equipo.</p>

<p>El Markdown me servía para títulos, negritas, enlaces y listas. Jira Cloud admite pegar Markdown, pero una lista con casillas puede acabar como una lista de texto y los paneles de Jira requieren su propia estructura. Si copio desde una página renderizada, el navegador puede llevar HTML al portapapeles. Eso ayuda con el formato común, incluidas algunas tablas, según lo que copie la app de origen y cómo lo interprete el editor de destino. El pegado como texto sin formato usa la versión de texto del portapapeles. <a href="https://support.atlassian.com/jira-software-cloud/docs/markdown-and-keyboard-shortcuts/">Markdown y atajos en Jira Cloud</a>.</p>

<h2>La descripción de Jira tiene estructura propia</h2>

<p>Para entender qué se perdía, fui a ver cómo representaba Jira la descripción. Ahí encontré Atlassian Document Format (ADF), un formato JSON que describe el contenido enriquecido como un árbol. Cada bloque tiene un tipo, puede tener atributos y puede contener otros nodos. Este panel de ejemplo abre una historia sobre la descarga de facturas. <a href="https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/">Estructura de ADF</a>.</p>

<pre data-language="json"><code>{
  "type": "panel",
  "attrs": { "panelType": "info" },
  "content": [
    {
      "type": "paragraph",
      "content": [{ "type": "text", "text": "Descargar una factura en PDF" }]
    }
  ]
}</code></pre>

<p><code>type</code> identifica el nodo como panel, <code>attrs.panelType</code> indica su variante y <code>content</code> contiene el párrafo con el texto. En un documento completo, este bloque va dentro del <code>content</code> del nodo raíz <code>doc</code>, con <code>version: 1</code>. <a href="https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/panel/">Nodo panel de ADF</a>.</p>

<h2>Cómo saco una plantilla de Jira Cloud</h2>

<p>Empiezo con un ticket de pruebas que puedo consultar y cuya descripción ya tiene la estructura que quiero. En este ejemplo, <code>DEMO-123</code> contiene un panel informativo, una lista de criterios con casillas y un párrafo para preguntas abiertas. La operación <strong>Get issue</strong> de Jira REST API v3 acepta el ID o la clave del ticket. Pido solo <code>description</code> y extraigo <code>fields.description</code> de la respuesta. <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-issueidorkey-get">Get issue en Jira REST API v3</a>.</p>

<pre data-language="bash"><code>curl --fail --silent --show-error \
  --user "$JIRA_EMAIL" \
  --header 'Accept: application/json' \
  'https://tu-sitio.atlassian.net/rest/api/3/issue/DEMO-123?fields=description' \
  | jq -e '.fields.description | select(.type == "doc" and .version == 1)' \
  &gt; plantilla.adf.json</code></pre>

<p>El dominio y el ticket son ficticios. El ejemplo usa HTTP Basic con la variable <code>JIRA_EMAIL</code> ya configurada y un token de API sin ámbitos, que se introduce cuando <code>curl</code> pide la contraseña. Si usas un token con ámbitos, utiliza la base <code>https://api.atlassian.com/ex/jira/{cloudId}</code> y los ámbitos requeridos por la operación. La cuenta necesita el permiso <strong>Browse projects</strong> y acceso al ticket si hay restricciones a nivel de incidencia. Si la descripción está vacía, el filtro no devuelve una plantilla. Si empiezas sin un ticket de referencia, puedes usar el documento completo de abajo como plantilla y sustituir sus textos por marcadores. Antes de pasarle el ADF a la IA, sustituyo los textos e identificadores internos por valores ficticios. <a href="https://developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/">Autenticación básica</a> · <a href="https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/">Tokens y ámbitos</a>.</p>

<h2>El prompt que uso para rellenar la plantilla</h2>

<p>El requerimiento ficticio es este. Una persona con sesión iniciada puede descargar en PDF una factura de su cuenta desde el historial de facturación. Si el PDF aún no está disponible, ve un aviso y la descarga no comienza. Queda por decidir qué ocurre si la sesión caduca justo al pulsar el botón.</p>

<pre data-language="text"><code>Redacta en español la descripción de un ticket de Jira a partir de
la plantilla ADF y el requerimiento al final de este mensaje.

Conserva el orden de las secciones, los tipos de nodos, su anidación
y los atributos relevantes, incluido panelType. Usa localId únicos
para la lista de tareas y sus elementos. Deja en TODO los criterios
que aún deben comprobarse.

Sustituye los textos de ejemplo por contenido basado en el requerimiento.
Escribe criterios observables. Si faltan datos, formula una pregunta
en la sección de preguntas abiertas. Omite las reglas de negocio,
dependencias y estados que no estén confirmados.

Devuelve solo un objeto JSON ADF v1 válido, con type "doc", version 1
y content. Omite el bloque de código Markdown.

Plantilla ADF
[pega aquí el contenido de plantilla.adf.json]

Requerimiento
Desde el historial de facturación, una persona con sesión iniciada
puede descargar en PDF una factura de su cuenta. Si el PDF aún no
está disponible, se muestra un aviso y la descarga no comienza.
Queda por decidir qué ocurre si la sesión caduca al pulsar el botón.</code></pre>

<p>Este es un resultado de ejemplo reducido que se puede importar como documento completo. El panel del principio sigue arriba y los criterios conservan sus casillas.</p>

<pre data-language="json"><code>{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [{
        "type": "paragraph",
        "content": [{ "type": "text", "text": "Descargar una factura en PDF" }]
      }]
    },
    {
      "type": "taskList",
      "attrs": { "localId": "invoice-checks" },
      "content": [
        {
          "type": "taskItem",
          "attrs": { "localId": "invoice-ready", "state": "TODO" },
          "content": [{ "type": "text", "text": "Con sesión iniciada y el PDF disponible, descargar una factura propia desde el historial inicia la descarga del PDF." }]
        },
        {
          "type": "taskItem",
          "attrs": { "localId": "invoice-pending", "state": "TODO" },
          "content": [{ "type": "text", "text": "Si el PDF aún no está disponible, se muestra un aviso y la descarga no comienza." }]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [{ "type": "text", "text": "Pregunta abierta: ¿qué ocurre si la sesión caduca al pulsar Descargar?" }]
    }
  ]
}</code></pre>

<h2>Cómo lo llevo a Jira</h2>

<p>Hasta aquí puedo trabajar con un cliente REST, <code>jq</code> y mi editor de JSON habitual. Construí Jira ADF Editor para revisar el documento enriquecido y llevarlo al editor de Jira. Es una app web independiente que procesa el JSON en el navegador. La consulta del ticket se hace por separado y el guardado se hace en Jira. <a href="https://adf.josuesomarribas.com/">Jira ADF Editor</a>.</p>

<ol>
  <li>Pego el resultado en <strong>JSON ADF</strong> o cargo un archivo con <strong>Abrir JSON</strong>. El editor también puede extraer la descripción de la respuesta REST original.</li>
  <li>Reviso los avisos y la <strong>Vista previa</strong>. Busco el panel informativo, las dos casillas sin marcar y la pregunta abierta.</li>
  <li>Pulso <strong>Copiar para Jira</strong> y pego con <kbd>⌘V</kbd> o <kbd>Ctrl+V</kbd> en la descripción de un ticket de pruebas. Compruebo cómo quedó el contenido, guardo desde Jira y vuelvo a abrir el ticket.</li>
</ol>

<p>Para el pegado, la app convierte el ADF a nodos de ProseMirror con el esquema publicado por Atlassian y serializa esos nodos a HTML. El HTML lleva atributos como <code>data-panel-type</code> para la variante del panel y <code>data-task-state</code> para el estado de cada casilla. También escribe una versión de texto en el portapapeles. Si la app detecta cambios al volver a interpretar el HTML localmente, avisa antes de copiar.</p>

<p>Las pruebas locales pegaron HTML en ProseMirror con ese esquema y comprobaron que, al reabrir el documento allí, se conservaban un panel y los estados <code>TODO</code> y <code>DONE</code> de las casillas. El navegador y los plugins del editor de la instancia de Jira intervienen en el pegado real. Por eso compruebo el resultado tras guardar y reabrir el ticket en esa instancia.</p>

<h2>Lo que comparto con el equipo y lo que revisamos</h2>

<p>Compartiría un ADF de referencia con contexto, criterios y preguntas. Cada ticket puede añadir escenarios o una tabla si los necesita. La app guarda plantillas en el navegador y permite exportar e importar el banco para compartirlas. El JSON conserva el documento ADF. El Markdown sirve para compartir una versión legible y la app indica qué elementos de formato cambian al exportarlo.</p>

<ul>
  <li><strong>Producto y negocio</strong> confirman qué facturas entran en el alcance y quién puede descargarlas.</li>
  <li><strong>Análisis funcional</strong> define qué significa que un PDF aún no esté disponible y concreta la regla para una sesión caducada.</li>
  <li><strong>UX</strong> revisa dónde aparece la acción Descargar y si el aviso explica qué puede hacer la persona a continuación.</li>
  <li><strong>QA</strong> comprueba el PDF disponible, el pendiente, los permisos de otra cuenta y la caducidad justo al pulsar.</li>
  <li><strong>Desarrollo</strong> confirma qué servicio entrega el PDF, cómo se comprueba la autorización y qué estados o errores devuelve.</li>
</ul>

<p>Hago tres comprobaciones distintas. Valido el JSON y la estructura ADF. Compruebo el panel, las casillas y el texto en Jira después de guardar. Y reviso con el equipo si los criterios cubren los casos límite y si las dependencias están confirmadas. La descripción de las facturas puede superar las dos primeras comprobaciones con la sesión caducada aún por resolver. Me interesa que la plantilla deje esa decisión a la vista para que podamos cerrarla antes de dar el ticket por listo.</p>
