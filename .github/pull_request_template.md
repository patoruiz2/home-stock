<!--
Guía (no aparece en el PR renderizado):
- Rellená con evidencia real de esta sesión: comandos y resultados concretos.
  No dejes placeholders ni tildes sin evidencia (ver Verificación).
- Si una sección condicional no aplica, borrala. Si el buscador/lista no
  aplica por no ser UI, dejá constancia en Evidencia visual.
- Capturas: NO van en el cuerpo. Van en el comentario "Evidencia visual".
- Referenciá el ticket/spec local de `.scratch/` por nombre cuando exista.
-->

## Qué se trabajó

- …
- Changelog: entrada en `[Unreleased]` agregada / sin entrada registrable: …

## Decisiones tomadas

- … → por qué. Alternativa descartada o deuda aceptada, si aplica.

## Verificación

- [ ] Tests: `pnpm test` — …
- [ ] Build: `pnpm build` — …
- [ ] Lint/Prettier: `pnpm lint` / `prettier --check` — …
- [ ] Playwright (`playwright-cli`): flujo ejercido …
- [ ] react-doctor (`--scope changed`): …
- [ ] code-review: …

## Riesgos y rollback

- Riesgo/impacto: … (ej. merge a `main` dispara deploy a Pages)
- Rollback: …

## Evidencia visual

- Con capturas: ver comentario «Evidencia visual» en este PR.
- Sin capturas (no-UI): indicarlo acá con el motivo.

<!--
Secciones condicionales: descomentar solo si aplica y borrar el resto.

## Migración de datos

- Snapshot v→v: … · `migrateSnapshot`/`hydrate` probado con literal legacy: …

## Deploy e infraestructura

- Job/workflow afectado: … · qué corre en PR vs. qué corre recién en `main`: …
-->
