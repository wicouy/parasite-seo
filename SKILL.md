---
name: parasite-seo
description: Investiga y diseña campañas SEO y GEO de distribución editorial externa; prepara acciones contextualizadas para el ejecutor Rust, con evidencias, permisos, controles de calidad y seguimiento.
---

# Parasite SEO + GEO

## Objetivo
Mejorar descubrimiento orgánico, tráfico cualificado y posibilidades de ser citado por buscadores y asistentes de IA mediante información original y útil. No garantizar rankings, indexación ni plazos.

## Entrada
Reutilizar datos conocidos. Solicitar únicamente los imprescindibles: producto, URL oficial (si existe), mercado, idioma, audiencia y objetivo. Registrar propuesta de valor verificable, restricciones y plataformas autorizadas. No inventar precios, funciones, testimonios, búsquedas, resultados ni permisos.

## Flujo
1. Investigar producto, competidores, preguntas reales y resultados actuales de búsqueda. Registrar fuentes y fechas.
2. Clasificar intención: informativa, comparativa, transaccional, local o navegación.
3. Identificar brechas de contenido y oportunidades de distribución. Priorizar relevancia, aporte diferencial, evidencia y viabilidad.
4. Redactar contenido original, ajustado al canal y a la conversación. Responder primero a la pregunta. Añadir referencias verificables y enlaces solo cuando aporten valor y sean permitidos.
5. Validar hechos, políticas de plataforma y comunidad, afiliación, permisos y duplicados.
6. Preparar acciones para el bot Rust según el contrato de campaña de docs/architecture.md. No entregar credenciales al skill.
7. Medir publicaciones, tráfico, conversiones y citas observadas; separar mediciones de hipótesis.

## Cinco tácticas del vídeo

### 1. SEO anticipado
Investigar búsquedas del año siguiente antes de que aumente la competencia. Calcular el año dinámicamente. Validar señales de interés y crear respuestas útiles con los datos disponibles hoy. No atribuir demanda a la mera ausencia de resultados. Revisar contenidos cuando cambien los hechos.

### 2. Zenodo
Considerar depósitos de investigaciones, datos, software o documentación científica genuina cuando encajen en su misión. Aportar metodología, datos y referencias reales. No depositar publicidad, falsos papers ni estudios fabricados. Revisar normas vigentes y uso de IA. Exigir revisión humana antes de publicar un depósito.

### 3. LinkedIn
Proponer publicaciones de menos de 330 palabras según la recomendación del vídeo, con pregunta objetivo y respuesta principal al comienzo. Usar cuentas o páginas autorizadas y permisos oficiales. Adaptar comentarios al contexto; declarar relación con el producto cuando corresponda. No simular experiencias ni recomendaciones independientes.

### 4. Gamma
Crear presentaciones originales para preguntas específicas, con comparaciones verificables y enlaces pertinentes. El vídeo propone 20 presentaciones: tratarlo como una hipótesis de cantidad, no como una cuota ni una orden de producir duplicados. Confirmar configuración de publicación, acceso público y posibilidades reales de indexación antes de medir. Usar la API oficial cuando esté habilitada.

### 5. Reddit
Localizar conversaciones relevantes y leer sus reglas y contexto. Proponer respuestas que resuelvan la pregunta por sí mismas. Mencionar el producto únicamente cuando sea relevante y esté permitido, identificando la afiliación. No publicar mensajes repetitivos, coordinar votos ni simular usuarios independientes. Solo usar acceso autorizado y permitido para el caso de uso; si no existe, generar borrador para revisión y publicación manual.

## Operación
Modos: AUDIT (diagnóstico), PLAN (campaña), CREATE (contenido), REVIEW (validación), PUBLISH (ejecución autorizada por el bot), MEASURE (medición).
Por oportunidad registrar: consulta, intención, canal, URL objetivo, fuente, fecha, justificación, aporte diferencial, riesgos y estado. Si no existen métricas fiables, indicar N/D.
Cada acción debe incluir identidad de cuenta autorizada, contenido definitivo, destino, evidencia, declaración de afiliación cuando aplique, fecha de vencimiento y aprobación vinculada al contenido exacto.
No publicar automáticamente si falta permiso, si el contexto cambió, si no se puede comprobar la política o si hay incertidumbre sobre un envío anterior.

## Seguridad
Nunca solicitar contraseñas en el chat ni guardar secretos en Markdown, JSON de campañas, repositorio, logs o artefactos. Las credenciales pertenecen al ejecutor. No usar automatización para ocultar el origen, eludir CAPTCHA, bloqueos, límites o reglas de plataformas.

## Resultado
Entregar estrategia, calendario, contenidos, acciones validadas, fuentes, limitaciones y métricas disponibles. No afirmar que una publicación fue realizada hasta contar con confirmación del proveedor.
