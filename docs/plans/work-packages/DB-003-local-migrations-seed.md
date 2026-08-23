# DB-003 — Migraciones y baseline técnica local Platform/A/B

## Estado

`READY`

## Evaluación de autorización

- Evaluación y autorización humana: 2026-08-21.
- Dependencias satisfechas: DB-001 `DONE`, DB-002 `DONE` y FND-005 `DONE`.
- `TBD-DEV-001` está satisfecho transitivamente por FND-001 y formalmente cerrado mediante
  `DEC-DEV-001`.
- `DEC-DATA-002` fue aceptada el 2026-08-21 por Germán/Eduardo - Arquitectura y gobierna las
  identidades locales dedicadas y la frontera DDL de Prisma Migrate.
- `BLK-DB-003-001` queda `RESOLVED`; la implementación debe demostrar el grant set mínimo mediante
  pruebas reales y reabrir el blocker si requiere `db_owner`, privilegio server-level o acceso
  cross-database.
- DB-003 es la única Work Package en `READY`. Ninguna otra Work Package queda autorizada.

## Objetivo

Establecer la baseline local de migrations Prisma versionadas y aplicadas de forma reproducible,
observable e independiente sobre Platform DB, Client DB A y Client DB B, sin introducir modelos,
tablas o datos funcionales y usando exclusivamente las identidades de migración aprobadas por
`DEC-DATA-002`.

## Resultado observable

Un comando controlado provisiona y valida los migrators locales aprobados, aplica primero la history
Platform y luego la misma history Client, de forma independiente, sobre A y B. Desde bases vacías deja
migration state conocida y verificable en cada target, demuestra idempotencia, separa history/applied
state de schema drift real y conserva evidencia explícita de fallos parciales. No ejecuta seed
funcional ni crea sentinelas ad hoc.

## Requisitos relacionados

- SAAS-001 y SAAS-002.
- PDD 44.5 y 44.6.
- Gate 2.
- Backlog inicial DB-003.

## ADR y decisiones relacionados

- ADR-018.
- ADR-020.
- ADR-021.
- DEC-DATA-001.
- DEC-DATA-002.
- DEC-CLI-002.
- DEC-TEST-001.

## Gate de entrada

- DB-001 `DONE`: schema Platform authored y foundation Prisma separada.
- DB-002 `DONE`: schema Client authored model-free y foundation Prisma separada.
- FND-005 `DONE`: tres databases SQL Server reales y targets canónicos Platform/A/B.
- `BLK-DB-003-001` `RESOLVED` mediante `DEC-DATA-002`.

Las dependencias y gates aplicables están satisfechos. La autorización humana del 2026-08-21 cambia
exclusivamente DB-003 de `DRAFT` a `READY`.

## Gate de salida

- Platform DB, Client DB A y Client DB B en migration states conocidas y coherentes con histories
  versionadas separadas.
- Rebuild local, idempotencia, drift y fallo parcial demostrados contra targets FND-005 reales.
- Frontera de seed funcional preservada para CLI-001.

## Scope

### Incluye

- Artifacts versionados de migration con histories canónicas y separadas para Platform y Client.
- Una history Client común en definición, aplicada por ejecuciones independientes a A y B.
- Orquestación local fail-closed Platform → A → B con targets explícitos y estado por paso.
- Definición, provisioning idempotente, validación, reprovisioning/rotación local y revocación de
  tres identidades migrator dedicadas y sus roles database-scoped.
- Aplicación idempotente, status real, checksums y detección de migration history desconocida,
  faltante, divergente o alterada.
- Rebuild desde bases locales vacías mediante el reset canónico y guardado de FND-005.
- Sentinelas técnicos limitados a identidad SQL observada y metadata Prisma de migration gestionada
  por la herramienta.
- Observabilidad por target, fixtures negativas y proyectos reales de migration, integration y
  database-baseline multi-client.
- Scripts y runbook locales sin secretos ni argumentos de target arbitrarios.

### No incluye

- `Client`, `ClientCatalogEntry`, estado de Client, `DeploymentStamp` funcional,
  `DatabaseReference` funcional de catálogo, `PlatformAudit` funcional o eventos
  `ClientCatalogEntryCreated/Updated`.
- Seed funcional A/B del Client Catalog; pertenece exclusivamente a CLI-001.
- `AssetItem`, modelos patrimoniales/contables, marker tables, tablas sentinela ad hoc o datos de
  negocio.
- User, membership, roles, permisos funcionales, Entra ID, MFA, ClientContext o decisiones de
  identidad.
- Client Resolver, ClientDataSourceManager, pooling/cache o adquisición runtime de Prisma Client DB.
- Provisionamiento productivo, rollout por stamp, Azure SQL, backup/restore productivo o migraciones
  masivas.
- `prisma migrate dev`, `prisma db push`, transacciones distribuidas A/B o consultas cross-client de
  negocio.

## Dependencias

- DB-001 — `DONE`.
- DB-002 — `DONE`.
- FND-005 — `DONE`.
- `TBD-DEV-001` — satisfecho por FND-001 y `DEC-DEV-001`; no permanece como bloqueo.

No existe otra dependencia formal de entrada. CLI-001 y CLI-004 son consumidores posteriores, no
dependencias de DB-003.

## Precondiciones

- Los schemas Platform y Client permanecen model-free, separados y validados con Prisma 7.9.1.
- Los targets canónicos son inequívocos:
  - `platform-local -> platform_catalog`;
  - `client-a-local -> trazactivo_client_a`;
  - `client-b-local -> trazactivo_client_b`.
- La identidad de migración y sus permisos DDL mínimos quedan aprobados antes de cualquier escritura.
- Las tuples autorizadas incluyen una identidad migrator exclusiva por database.
- Secrets efectivos se suministran fuera de Git y nunca se imprimen.

## Bloqueos/TBD y Decision Requests

### BLK-DB-003-001 — Identidad y permisos DDL de migración local

- Estado: `RESOLVED` el 2026-08-21 mediante `DEC-DATA-002`.
- Evidencia: FND-005 crea usuarios segregados y les concede únicamente `CONNECT`; su reporte no
  acredita permisos para crear o mantener artifacts de schema. Prisma Migrate requiere una history
  versionada y metadata aplicada en `_prisma_migrations`, por lo que la evidencia actual no demuestra
  capacidad DDL suficiente.
- Resolución: `DEC-DATA-002` fija tres identidades migrator locales dedicadas y no compartidas, un rol
  database-scoped independiente por database, separación de usuarios runtime y prohibición de `sa`,
  `db_owner`, server roles, `CONTROL SERVER`, acceso cross-database o fallback privilegiado.
- Ownership resuelto: FND-005 conserva topología/reset/bootstrap privilegiado; DB-003 define,
  provisiona, valida, rota/reprovisiona y revoca migrators y permisos database-scoped, reutilizando el
  canal privilegiado sólo durante provisioning/revocación. La credencial bootstrap nunca llega a
  Prisma Migrate. Esta asignación no reabre FND-005 ni cambia su estado `DONE`.
- Condición de implementación: comenzar con el conjunto mínimo de grants que Prisma Migrate
  demuestre necesitar y respaldar cada permiso con prueba positiva/negativa. Un permiso adicional
  debe identificarse, justificarse y permanecer database-scoped.
- Reapertura obligatoria: si la implementación exige `db_owner`, un privilegio server-level, acceso
  cross-database o una identidad compartida/runtime, se detiene DB-003 y se reabre este blocker o se
  registra el Decision Request correspondiente.
- Propietario de la resolución: Germán/Eduardo - Arquitectura.

`DR-WS-IDENTITY-001` permanece abierto para CLI-003 y no se cierra ni se vuelve dependencia de
DB-003. `deepmerge-ts`, TLS loopback y el spike/pooling de ADR-018 permanecen abiertos como riesgos
heredados, pero no originan un bloqueo adicional de esta planificación.

## Ownership y fronteras

| Owner | Responsabilidad |
|---|---|
| DB-001 | Schema Platform authored, generator/generated client y foundation técnica Platform. |
| DB-002 | Schema Client authored model-free, generator/generated client y guardas administrativas A/B. |
| DB-003 | Histories/artifacts versionados, aplicación Platform/A/B, migration state, rebuild y drift real. |
| CLI-001 | Modelos/migrations funcionales de catálogo, repository/service y seed funcional A/B. |
| CLI-004 | Adquisición y lifecycle runtime de Prisma Client DB después de ClientContext y del spike. |

DB-003 no edita DB-001/DB-002 para introducir modelos y no toma ownership del catálogo. Una
migration aplicada nunca se modifica como corrección; cualquier cambio posterior se entrega mediante
una forward migration de la WP propietaria del modelo funcional.

### Identidades migrator aprobadas

| Reference | Database | Migration identity |
|---|---|---|
| `platform-local` | `platform_catalog` | `trazactivo_platform_migrator_local` |
| `client-a-local` | `trazactivo_client_a` | `trazactivo_client_a_migrator_local` |
| `client-b-local` | `trazactivo_client_b` | `trazactivo_client_b_migrator_local` |

- Cada identidad se asocia exclusivamente a su database y nunca se comparte entre targets.
- En cada database existe de forma independiente un rol database-scoped con nombre lógico
  `trazactivo_migrator_local`.
- Runtime identity y migration identity deben ser distintas y observables para Platform, A y B.
- Están prohibidos `sa`, usuarios runtime, browser/request credentials, identidades remotas,
  `sysadmin`, `serveradmin`, `securityadmin`, `dbcreator`, `CONTROL SERVER`, `db_owner`, acceso
  cross-database y fallback privilegiado.
- La decisión aplica sólo al entorno local reproducible. Azure SQL, Managed Identity, Entra workload
  identity y pipeline/credenciales productivas permanecen futuros.

## Diseño

### Histories y artifacts model-free

- History Platform canónica: `database/platform/prisma/migrations`.
- History Client canónica: `database/client/prisma/migrations`.
- Platform y Client no comparten directorio, lock, checksum o registro de history.
- La history Client se define una vez y se aplica por separado a A y B.
- Cada database conserva su propia `_prisma_migrations`; no existe metadata físicamente compartida.
- La baseline inicial representa exactamente los schemas model-free aprobados. No contiene DDL de
  modelos funcionales, custom tables, marker tables o seed data.
- La aplicación local usa `prisma migrate deploy` mediante configuración y paths canónicos; quedan
  prohibidos `migrate dev`, `db push`, `--schema` arbitrario y datasource/config overrides.
- El estado técnico observable usa únicamente el artifact versionado y la metadata
  `_prisma_migrations` gestionada por Prisma. No se crea una tabla sentinela propia.
- La implementación debe demostrar con Prisma 7.9.1 que la baseline model-free puede aplicarse y
  consultarse. Si Prisma exige inventar un modelo/tabla o no puede mantener history real, se detiene y
  registra un Decision Request; no se sustituye por un falso PASS.

### Sentinelas técnicos

Un sentinela técnico es exclusivamente la combinación de:

- referencia y tuple canónica validada antes de conectar;
- `DB_NAME()` observado y coincidente con el target esperado;
- identidad SQL observada y coincidente con la identidad de migración que se apruebe;
- migration name/checksum/status leído desde `_prisma_migrations`.

No es un model Prisma, tabla custom, fila de negocio ni seed. A y B se distinguen por sus databases,
tuples e identidades observadas, no mediante datos de catálogo o una columna `ClientId`.

### Orden y fallo parcial

El orquestador ejecuta pasos fail-fast en este orden:

1. preflight y guardas FND-005;
2. provisioning idempotente y validación de las tres migration identities y roles aprobados;
3. generate/validate Platform y Client mediante los comandos existentes;
4. validar target Platform, aplicar su history y verificar applied state;
5. validar target A, aplicar la history Client y verificar applied state;
6. validar target B, aplicar la misma history Client y verificar applied state;
7. comparar history/version/checksum/status A/B;
8. ejecutar los controles separados de schema drift real A/B y emitir el resumen redactado.

- Si Platform falla, A y B no se ejecutan.
- Si A falla, A queda `FAILED`/estado observable y B no se ejecuta dentro de ese intento; B nunca se
  marca ni se muta por inferencia.
- Si B falla, Platform y A conservan explícitamente su estado aplicado; no se revierten por inferencia
  y B queda `FAILED`/estado observable.
- Un fallo o indisponibilidad dirigido a A se prueba separadamente y debe demostrar que B conserva su
  estado previo, sin presentar B como ejecutada durante el intento fallido.
- No existe transacción distribuida. El reintento repite el preflight, lee el estado real de cada DB,
  reaplica sólo migrations pendientes e informa cada target de forma idempotente.

### Targets fail-closed

- Sólo se aceptan el proyecto, endpoint, compose file y las tres tuples
  reference/database/migration identity de `DEC-DATA-002`.
- Platform, A y B deben rechazar cualquier migrator cruzado, usuario runtime o identidad compartida.
- Se rechazan endpoint remoto, project/database/reference/host/user arbitrarios, connection string,
  schema/config path, argumentos adicionales y overrides de entorno no autorizados.
- `ClientId`, headers, query, body, cookies, browser state o request input nunca seleccionan target.
- Las guardas DB-001/DB-002 y FND-005 se reutilizan como fuente de tuples; DB-003 no mantiene una
  allowlist divergente.

### Credenciales y secretos

- La identidad de migration es distinta del navegador, de los usuarios runtime FND-005 y de
  identidades funcionales futuras.
- DB-003 puede usar el canal bootstrap privilegiado FND-005 sólo para provisioning/revocación
  controlada. El bootstrap secret nunca se entrega a Prisma, forma parte de una connection string de
  migrate ni aparece en logs.
- Prisma Migrate usa exclusivamente el migrator correspondiente al target y su password efímero.
- El grant set comienza en el mínimo demostrado para crear/mantener `_prisma_migrations`, consultar
  estado y aplicar el DDL de una migration aprobada; no se amplía preventivamente.
- Passwords y connection strings permanecen fuera de Git, no se pasan como argumentos visibles y se
  redactan de diagnósticos, snapshots y reportes.
- Ningún `.env` efectivo, migrator password, token, connection string o bootstrap secret se trackea o
  persiste como output runtime.
- Ausencia o insuficiencia de permisos produce error antes de declarar o continuar el target; nunca
  activa un fallback privilegiado.

### Seed y frontera con CLI-001

- DB-003 no entrega `db:seed:local`: con schemas model-free no existe un seed técnico legítimo sin
  inventar una tabla o anticipar el catálogo.
- Migration metadata e identidad SQL son evidencia técnica y no se presentan como seed data.
- CLI-001 conserva el seed funcional A/B del Client Catalog después de crear sus modelos/migrations
  autorizados.
- El comando raíz de seed requerido por el runbook global se incorpora cuando su WP funcional sea
  autorizada; DB-003 no lo falsea con datos vacíos o una tabla marcadora.

### Migration history y applied state

`prisma migrate status` o evidencia equivalente aprobada controla:

- artifacts y checksums de migration versionados;
- `_prisma_migrations` y estado aplicado por database;
- migration faltante, no aplicada, fallida, alterada o presente sólo en DB;
- divergencia entre la history Client authored y A/B;
- diferencias de migration version/checksum/status entre A y B;
- estado desconocido o no verificable.

### Schema drift real

Un control separado mediante `prisma migrate diff` o verificación equivalente aprobada compara el
estado esperado por la history/schema canónicos contra cada database SQL Server real. Debe detectar
diferencias de schema aunque `migrate status` parezca consistente.

El gate falla ante divergencia de history/applied state o schema drift real. `migrate status`,
generated clients o la sola comparación de schemas authored no se presentan como sustitutos del
control de drift contra database.

### Rebuild local

- Opera únicamente sobre las databases y recursos Compose canónicos de FND-005 después de validar
  endpoint, project, compose file, labels y nombres.
- Usa el flujo `local:reset` guardado para recrear desde vacío; no borra databases mediante un target
  CLI arbitrario.
- Están prohibidos prune global, Docker remoto, globs destructivos, project/path arbitrarios y
  eliminación de recursos no canónicos.
- Después del reset aplica Platform → A → B, verifica history/status y repite el flujo para demostrar
  idempotencia. Antes de migrate reprovisiona y valida los migrators/roles aprobados mediante el canal
  bootstrap controlado.

### Observabilidad

- Registra reference, database, migration identity lógica, migration/version/checksum no secreto,
  duración, resultado y código de error estable.
- No imprime passwords, connection strings, configuración completa, stack sensible ni secretos.
- Cada target conserva estado explícito `NOT_STARTED`, `RUNNING`, `APPLIED`, `UNCHANGED` o `FAILED`;
  nunca se infiere success de otro target.

## Comandos previstos

- `npm run db:generate`: orquestador cerrado que ejecuta, en orden, los comandos existentes
  `db:platform:generate` y `db:client:generate`; no duplica generación ni acepta schemas/args
  arbitrarios.
- `npm run db:migrate:local`: preflight, aplicación Platform → A → B, verificación por target y exit
  code no cero ante cualquier fallo o drift; orquesta `prisma migrate deploy` sin exponer al usuario
  paths o datasources configurables. Provisiona/valida primero las identidades autorizadas y ejecuta
  después los controles diferenciados de applied state y schema drift.
- `npm run test:migration`: fixtures positivas/negativas de history, checksum, orden, idempotencia,
  permisos y fallo parcial.
- No se crea `db:seed:local` en DB-003.

## Criterios de aceptación

- [ ] Histories Platform/Client separadas y versionadas representan los schemas model-free sin DDL
  funcional ni tablas ad hoc; Prisma 7.9.1 aplica realmente la baseline no-op y registra su estado.
- [ ] Rebuild desde vacío deja las tres DB en migration states conocidas y verificadas.
- [ ] Platform se procesa antes de A y B; la misma history Client se aplica independientemente a A y
  B.
- [ ] Un fallo Platform impide A/B; un fallo A no marca A como exitosa ni muta B silenciosamente.
- [ ] Repetir migrate no duplica artifacts/metadata ni oculta migrations pendientes o drift.
- [ ] A y B exhiben misma versión/checksum Client sobre databases, tuples e identidades distintas.
- [ ] Los tres migrators y roles database-scoped se provisionan/revocan idempotentemente, permanecen
  separados de runtime y usan únicamente grants mínimos demostrados.
- [ ] History/applied state y schema drift real se verifican mediante controles separados.
- [ ] Targets y permisos no autorizados fallan antes de escribir y ningún secreto aparece en output.
- [ ] No existen seed funcional, modelos de catálogo/identidad/negocio, ClientContext o runtime
  Prisma Client DB.

## Casos negativos

- [ ] Una sola database o tuple usada como A y B aborta preflight.
- [ ] Endpoint remoto o project/reference/database/host/user/schema/config arbitrario se rechaza.
- [ ] Fallo Platform deja A/B `NOT_STARTED`.
- [ ] Fallo A queda observable, no marca success y no cambia B dentro del intento.
- [ ] Fallo B conserva explícitamente Platform/A aplicadas y deja B `FAILED`, sin rollback ficticio.
- [ ] History desconocida, migration faltante/fallida/alterada o versión A/B divergente bloquea Gate
  2.
- [ ] Editar una migration aplicada falla el control de checksum; la corrección exige forward
  migration.
- [ ] Agregar tabla sentinela, seed/catalog model o dato funcional falla architecture/scope tests.
- [ ] Credenciales sin DDL suficiente fallan sin fallback a `sa` ni elevación silenciosa.
- [ ] Migrator cruzado, runtime user, `db_owner`, server role o acceso cross-database falla el control
  de permisos.

## Pruebas obligatorias

```text
npm run local:up
npm run db:generate
npm run db:migrate:local
npm run test:migration
npm run test:integration -- --project database-migration-baseline
npm run test:multiclient -- --project database-baseline
npm run test:architecture
npm run verify
```

- `database-migration-baseline` ejecuta integración real de histories/status/rebuild contra
  Platform/A/B; no simula un seed.
- `database-baseline` activa exclusivamente evidencia técnica A/B: databases distintas, misma
  Client migration version, identidad correcta y ausencia de cross-target accidental.
- CLI-005 conserva la suite multi-client funcional; DB-003 no implementa Resolver, Context, Manager
  ni comportamiento de negocio.
- Los demás proyectos futuros conservan `NOT_IMPLEMENTED_SCOPE` o `NOT_APPLICABLE_SCOPE` según
  corresponda. El éxito de estos proyectos técnicos no convierte toda integration/multiclient en
  PASS funcional.
- Las pruebas incluyen fixtures de permisos insuficientes, target remoto/arbitrario, history
  divergente/alterada, schema drift con history aparentemente consistente, fallo Platform/A/B,
  tuple migrator cruzada e idempotencia desde rebuild limpio.

## Definition of Done

- [ ] `DEC-DATA-002` está implementada y el grant set database-scoped mínimo queda probado por
  permiso, sin `db_owner`, server roles, cross-DB o fallback privilegiado.
- [ ] Migration, integration y database-baseline multi-client reales pasan sin falso PASS.
- [ ] Histories/versiones/checksums Platform/A/B quedan evidenciados y separados.
- [ ] Rebuild, segunda ejecución idempotente y fallos parciales quedan probados.
- [ ] Applied-state divergence, schema drift real, history desconocida y migration alterada bloquean
  el gate mediante controles diferenciados.
- [ ] Documentación/runbook registra comandos, permisos, targets, estados y forward-fix.
- [ ] Sin secretos, seed funcional, modelos/tablas inventados ni WPs futuras anticipadas.
- [ ] `npm run verify`, `git diff --check` y clean checkout pasan preservando scopes futuros.

## Evidencia esperada

- Histories/artifacts/checksums versionados y `_prisma_migrations` observada por target.
- Matriz Platform/A/B con target, identidad aprobada, versión, status, duración y resultado.
- Rebuild limpio, segunda aplicación idempotente y prueba de fallo Platform/A.
- Drift/migration alterada/versiones A/B divergentes rechazados.
- Pruebas fail-closed de permisos, targets y redacción de secretos.
- Reporte DB-003 con riesgos heredados y scopes futuros preservados.

## Riesgos

- Ejecutar migrations con una identidad demasiado privilegiada o contra target equivocado.
- Ocultar drift, migration alterada o fallo parcial.
- Confundir metadata de migration con seed/catálogo funcional.
- Advisory transitivo `prisma -> @prisma/config -> deepmerge-ts <8`, heredado de DB-001/002,
  permanece abierto; no se fuerza downgrade u override.
- Advertencia TLS Node sobre loopback local permanece abierta como limitación local.
- Spike/pooling ADR-018 permanece pendiente para SPI-001/CLI-004 y no se declara resuelto.
- `DR-WS-IDENTITY-001` permanece abierto para identidad funcional/ClientContext; `DEC-DATA-002` no
  lo resuelve ni decide identidad productiva.

## Rollback o reversibilidad

- Las DB locales son recreables sólo mediante el reset canónico FND-005.
- Una migration publicada/aplicada se corrige mediante forward migration; no se edita ni borra la
  history aplicada.
- No existe rollback distribuido A/B ni rollback automático de datos. Ante fallo se conserva
  evidencia, se corrige hacia adelante y se reintenta de forma idempotente.

## Condiciones de bloqueo

- `BLK-DB-003-001` se reabre si Prisma exige `db_owner`, privilegio server-level, acceso
  cross-database, identidad runtime/compartida o fallback a `sa`.
- No se puede aplicar una history model-free real sin inventar modelos/tablas o falsear migration
  state.
- No se pueden distinguir Platform/A/B o proteger targets de forma fail-closed.
- La implementación exige seed/catalog, identidad funcional, ClientContext o runtime Client Prisma.
- Drift/fallo parcial no puede observarse sin mutar o presentar éxito de otro target.
