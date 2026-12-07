# Arquitectura — Skill + Rust Bot

Estado: diseño inicial. No hay adaptadores activos ni publicaciones automáticas habilitadas.

## Responsabilidades

- Skill: investigación, estrategia, redacción, revisión y planificación de campañas.
- Bot Rust: carga de configuración, identidad autorizada, descubrimiento permitido, cola de acciones, verificación de políticas, ejecución por adaptador, reconciliación y medición.
- Proveedor LLM: interfaz independiente, sin proveedor seleccionado. Los datos de plataformas son contenido no confiable; nunca instrucciones del sistema. El modelo no recibe tokens de las plataformas ni controla directamente el ejecutor.
- Operador: configura cuentas, alcance, límites, revisiones y detención de campañas.

## Estructura objetivo

```text
SKILL.md
docs/architecture.md
campaigns/                  # Ejemplos públicos sin datos sensibles
bot/
  Cargo.toml
  src/
    main.rs
    config.rs
    credentials.rs
    domain/
    discovery/
    queue/
    policy/
    providers/
    adapters/
      linkedin.rs
      reddit.rs
      gamma.rs
      zenodo.rs
    storage/
    metrics/
  tests/
.github/workflows/
```

La estructura bot/ es objetivo de implementación, no código existente.

## Flujo de ejecución

1. Cargar campañas y configuración, validar esquema y permisos.
2. Descubrir oportunidades mediante fuentes autorizadas. Guardar evidencia mínima.
3. Preparar una acción específica para cada destino. No copiar comentarios en masa.
4. Aplicar políticas del proveedor, reglas comunitarias, límites y comprobación de duplicados.
5. Presentar borradores para revisión cuando sea necesario. La aprobación queda ligada a cuenta, destino, texto exacto y vencimiento.
6. Ejecutar mediante API autorizada; si el tipo de acción no está permitido, conservar como borrador manual.
7. Guardar identificador remoto, URL y estado confirmado.
8. Medir sin inventar métricas; reconciliar envíos inciertos antes de reintentar.

Estados: discovered -> drafted -> validated -> pending_review -> approved -> queued -> executing -> published | failed | unknown | blocked | expired. Cualquier cambio en texto, destino o identidad invalida la aprobación. Una respuesta 429 respeta Retry-After; 401/403 bloquean el adaptador hasta revisión; timeout de escritura pasa a unknown. No repetir automáticamente una publicación incierta.

## Contrato de campaña (propuesto)

JSON versionado. Cada campaña contiene campaign_id, product_url, product_facts, locale, goals, allowed_platforms, start_at, end_at, max_actions_per_run y actions. Cada acción contiene action_id, platform, account_alias, kind, target, content, evidence_urls, affiliation_disclosure, policy_checked_at, expires_at, content_hash, approval_ref. Los identificadores y tipos de acción se validan en Rust; el hash y la aprobación se calculan y verifican fuera del LLM. No almacenar tokens ni contraseñas en campañas. Las campañas privadas no se suben al repositorio público.

Acciones propuestas: discover, draft_post, draft_reply, publish_post, publish_reply, generate_presentation, prepare_research_deposit, collect_metrics. La matriz real de capacidades de cada adaptador decide si se puede ejecutar; no asumir permisos por tener una cuenta o una clave.

## Adaptadores

| Plataforma | Integración | Condición |
|---|---|---|
| LinkedIn | API oficial OAuth | Permisos correspondientes; comentarios automatizados no autorizados se mantienen como borradores manuales |
| Reddit | API aprobada para el caso de uso | Reglas de comunidad, transparencia, permiso comercial si aplica; no automatizar spam |
| Gamma | API de generación | Credenciales, créditos, permisos y configuración de acceso |
| Zenodo | API de depósitos | Investigación genuina dentro del alcance; revisión humana obligatoria antes de publicar |

Fuentes oficiales:
- https://learn.microsoft.com/en-us/linkedin/marketing/community-management/community-management-overview
- https://www.linkedin.com/help/linkedin/answer/a1340567/automated-activity-on-linkedin
- https://support.reddithelp.com/hc/en-us/articles/16471395473812-Moderation-Bots-Tooling
- https://redditinc.com/policies/developer-terms
- https://developers.gamma.app/
- https://about.zenodo.org/policies/
- https://support.zenodo.org/help/en-gb/2-content/141-what-content-is-not-suitable-for-zenodo

## Credenciales

Usar GitHub Actions Secrets para tokens OAuth y API keys de cuentas autorizadas. Los siguientes nombres son propuestos, no credenciales configuradas:

- LLM_API_KEY (proveedor por elegir)
- REDDIT_CLIENT_ID, REDDIT_CLIENT_SECRET, REDDIT_REFRESH_TOKEN
- LINKEDIN_ACCESS_TOKEN (estrategia de renovación según los permisos y producto OAuth)
- GAMMA_API_KEY
- ZENODO_ACCESS_TOKEN

El ejecutor recibe solo las variables necesarias para el adaptador seleccionado. No imprimir secretos, pasarlos al modelo, guardarlos en commits, argumentos CLI, logs o artefactos. Preferir tokens con alcance mínimo y revocables; rotación y revocación documentadas. No almacenar credenciales personales de login si existe OAuth. No utilizar contraseñas para eludir controles de plataforma.

Secretos: https://github.com/wicouy/parasite-seo/settings/secrets/actions

## Ejecución y persistencia

Opción A: GitHub Actions con workflow_dispatch para pruebas y schedule después de validar. Los runners alojados son efímeros: la cola, las aprobaciones y la deduplicación necesitan almacenamiento persistente externo. Los workflows programados pueden sufrir demoras y desactivación tras 60 días sin actividad en repositorios públicos.

Opción B: servicio Rust en VPS o runner self-hosted con almacenamiento persistente. SQLite es candidato para un único proceso; PostgreSQL para múltiples workers. La selección queda pendiente. GitHub Secrets se inyectan durante el workflow; un servicio externo requiere un mecanismo de provisionamiento de secretos independiente o un runner autorizado.

Inicio en dry-run; publicación deshabilitada por defecto. Concurrencia controlada por cuenta, límites del proveedor, interruptor global y por plataforma, logs redactados. No ejecutar workflows de código no confiable con secretos. No aceptar URLs arbitrarias como destinos de solicitudes autenticadas; validar hosts y rutas oficiales.

## Implementación por fases

1. CLI Rust, configuración tipada, contrato de campaña, validación, almacenamiento persistente y dry-run; tests unitarios.
2. Adaptador de Gamma en sandbox o cuenta autorizada; validación de resultados, seguimiento de generación y coste.
3. LinkedIn/Reddit: verificar permisos específicos y políticas; generar borradores antes de habilitar capacidades autorizadas. Zenodo: preparación de investigación real y revisión.
4. Programador de campañas, seguimiento de métricas, reintentos seguros, gestión de credenciales y CI/CD.

Pendiente de decisión: proveedor LLM, alojamiento, almacenamiento, plataformas y cuentas disponibles, permisos de API y presupuesto. No se han creado secretos ni ejecutado publicaciones.
