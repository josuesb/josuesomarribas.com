---
slug: "atlassian-document-format-jira-ai-templates"
locale: "es"
title: "Qué es ADF y cómo crear tickets de Jira con IA que respeten el formato de tu empresa"
description: "Una guía de Atlassian Document Format para usar la plantilla de tu equipo en Jira Cloud, con un prompt reutilizable y un ejemplo que puedes probar."
date: "2026-12-03T11:51:08.430Z"
draft: false
type: "Blog"
cluster: "portfolio-projects-case-studies"
tags: ["Jira","Atlassian Document Format","IA"]
audio: ""
sourceImage: ""
imageAlt: "Una plantilla azul con llaves de JSON entre una ficha de papel vacía y un ticket que conserva las mismas secciones."
image: "/images/blog/atlassian-document-format-jira-ai-templates-1400.webp"
canonical: ""
featured: false
downloadUrl: ""
downloadText: ""
---

<p>Dos tickets pueden pedir exactamente lo mismo y obligarte a leerlos de forma distinta. En uno, el contexto va arriba, los criterios están en una lista y las dudas quedan al final. En el otro, una decisión pendiente se esconde en mitad de un párrafo. Cuando pido a una IA que redacte la descripción, quiero conservar esas convenciones de lectura aunque cambie el contenido.</p>

<p>Para conseguirlo, le doy una plantilla de la empresa en <strong>Atlassian Document Format (ADF)</strong> y marco qué partes puede rellenar. Así puedo revisar el resultado junto a una referencia concreta.</p>

<h2>Qué es ADF en Jira Cloud</h2>

<p>ADF es la representación en JSON que usa Jira Cloud para contenido enriquecido como la descripción de un ticket. Un documento empieza con un nodo <code>doc</code>, declara <code>version: 1</code> y contiene un array <code>content</code> con sus bloques en orden. Cada bloque tiene un <code>type</code>. Algunos llevan <code>attrs</code>, como <code>panelType</code> en un panel. Un nodo de texto puede llevar <code>marks</code>, como <code>strong</code> para negrita. <a href="https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/">Estructura de ADF</a> · <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/#version">Campos ADF en Jira REST API v3</a>.</p>

<p>En la práctica, el JSON permite reconocer si el borrador conserva un panel informativo o si la IA lo ha sustituido por un párrafo. El proyecto, el tipo de ticket y el resumen se eligen por separado al crear la incidencia.</p>

<h2>Prepara una plantilla por tipo de ticket</h2>

<p>Elige una descripción de referencia para una historia, un bug o el tipo de ticket que vayas a crear. Puedes consultar un ticket autorizado con <code>GET /rest/api/3/issue/{issueIdOrKey}?fields=description</code> y guardar el objeto <code>fields.description</code>. Sustituye el contenido real por marcadores. Si la plantilla va a circular, revisa también los enlaces, las menciones y los adjuntos que pueda contener. <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-issueidorkey-get">Get issue en Jira REST API v3</a>.</p>

<p>En esta plantilla ficticia, el equipo pide tres cosas: contexto en un panel informativo, criterios verificables en una lista y una pregunta abierta al final. Los títulos y el orden forman parte de la plantilla. Cada marcador ocupa su propio nodo de texto.</p>

<pre data-language="json"><code>{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [{
        "type": "paragraph",
        "content": [
          {"type":"text","text":"Contexto: ","marks":[{"type":"strong"}]},
          {"type":"text","text":"[CONTEXTO]"}
        ]
      }]
    },
    { "type": "paragraph", "content": [{"type":"text","text":"Criterios de aceptación","marks":[{"type":"strong"}]}] },
    {
      "type": "bulletList",
      "content": [
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"[CRITERIO_1]"}]
          }]
        },
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"[CRITERIO_2]"}]
          }]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type":"text","text":"Por confirmar: ","marks":[{"type":"strong"}]},
        {"type":"text","text":"[PREGUNTA]"}
      ]
    }
  ]
}</code></pre>

<h2>Dale a la IA la plantilla y el requerimiento</h2>

<p>Imagina que el equipo quiere añadir una exportación CSV al historial de actividad. El archivo debe incluir todos los registros que coincidan con los filtros activos, aunque estén en otras páginas. Si no hay resultados, debe mostrarse un aviso y no debe empezar la descarga. El requerimiento deja sin decidir la zona horaria de las fechas.</p>

<pre data-language="text"><code>Redacta en español la descripción de un ticket de Jira Cloud.
Usa la plantilla ADF aprobada y el requerimiento al final.

Sustituye solo [CONTEXTO], [CRITERIO_1], [CRITERIO_2] y [PREGUNTA].
Conserva el panel, los títulos, las negritas, la lista y su orden.
Redacta dos criterios con resultados observables.
Si falta una decisión relevante, escríbela como pregunta en [PREGUNTA].
Si no falta ninguna, escribe «Sin preguntas abiertas».
Usa solo hechos del requerimiento. Devuelve únicamente el objeto JSON.

Plantilla ADF
[Pega aquí el documento de referencia]

Requerimiento
Un administrador puede exportar a CSV el historial de actividad para
revisarlo fuera de Jira. El CSV incluye todas las filas que coinciden con
los filtros activos, incluidas las de otras páginas. Si no hay resultados,
se muestra un aviso y la descarga no comienza. La zona horaria de las
fechas está pendiente de decidir.</code></pre>

<p>Un resultado coherente con la plantilla sería este. Fíjate en que la zona horaria sigue siendo una pregunta que el equipo tiene que cerrar.</p>

<pre data-language="json"><code>{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [{
        "type": "paragraph",
        "content": [
          {"type":"text","text":"Contexto: ","marks":[{"type":"strong"}]},
          {"type":"text","text":"El administrador necesita exportar el historial de actividad para revisarlo fuera de Jira."}
        ]
      }]
    },
    { "type": "paragraph", "content": [{"type":"text","text":"Criterios de aceptación","marks":[{"type":"strong"}]}] },
    {
      "type": "bulletList",
      "content": [
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"Al pulsar Exportar, se descarga un CSV con las filas que coinciden con los filtros activos, incluidas las de otras páginas."}]
          }]
        },
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"Si ningún registro coincide con los filtros, se muestra un aviso y no se inicia la descarga."}]
          }]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type":"text","text":"Por confirmar: ","marks":[{"type":"strong"}]},
        {"type":"text","text":"¿En qué zona horaria se exportan las fechas?"}
      ]
    }
  ]
}</code></pre>

<h2>Crea el ticket y comprueba el resultado</h2>

<ol>
  <li><strong>Revisa la estructura.</strong> Comprueba que el resultado es un documento ADF y compáralo con la referencia. Busca el mismo panel, los mismos rótulos y la misma lista. En este ejemplo solo deberían cambiar los cuatro textos marcados.</li>
  <li><strong>Revisa lo que pide el ticket.</strong> El primer criterio debe cubrir las filas que se quedan fuera de la página visible. El segundo debe explicar qué pasa si no hay resultados. La zona horaria sigue pendiente.</li>
  <li><strong>Pásalo a Jira.</strong> Pega el JSON en Jira ADF Editor y revisa la vista previa. Pulsa <strong>Copiar para Jira</strong>, abre un ticket nuevo en el proyecto adecuado y pega en <strong>Description</strong>. Completa el resto de los campos, guarda desde Jira y vuelve a abrir el ticket para comprobar el formato. <a href="https://adf.josuesomarribas.com/">Jira ADF Editor</a>.</li>
</ol>

<p>Si tu equipo ya crea tickets mediante una integración autorizada, la alternativa es enviar el objeto ADF directamente en <code>fields.description</code> mediante <code>POST /rest/api/3/issue</code>. Inclúyelo como objeto JSON dentro de la solicitud. El proyecto y el tipo de ticket determinan qué otros campos debes enviar. La cuenta necesita los permisos <strong>Browse projects</strong> y <strong>Create issues</strong>. <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-post">Create issue en Jira REST API v3</a>.</p>

<h2>Qué merece la pena guardar en equipo</h2>

<p>Guardaría el ADF de referencia junto al prompt y un ejemplo aprobado. En la plantilla dejaría como obligatorios los bloques que alguien necesita localizar en cada revisión. Las decisiones que dependen del trabajo concreto, como la zona horaria de una exportación, tendrían un lugar visible para discutirse. Así, cuando el equipo cambie su formato, puede actualizar la referencia una sola vez y probarla con el mismo ejemplo antes de usarla en tickets nuevos.</p>
