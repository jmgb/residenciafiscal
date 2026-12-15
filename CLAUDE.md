> **Acceso SSH desde el equipo de trabajo (2026-11-02).** En las sesiones locales (Ubuntu/WSL, usuario `ubuntu`), `ssh alfredo-admin` y `ssh finanzas-admin` entran como `prod-admin` con `sudo -n`, con acceso permanente: no pidas desbloqueos, `ssh-add` ni credenciales en `.env`. Comprobación sin cambios: `ssh -o BatchMode=yes -o ConnectTimeout=10 alfredo-admin 'sudo -n true'` (o `finanzas-admin`). En otros equipos cada colaborador necesita su propia cuenta y clave; las privadas no se comparten ni se copian a CI. Tener acceso no autoriza deploys, publicaciones ni reactivaciones: sigue el procedimiento vigente.

# CLAUDE.md

Guía para agentes en el proyecto Residencia Fiscal — [residenciafiscal.org](https://residenciafiscal.org). Este archivo trae solo lo que aplica a casi cualquier tarea; el detalle vive en su `.md`. Si el tema tiene línea disparadora aquí, sigue su enlace; si no, empieza por [`docs/README.md`](docs/README.md) o busca: `grep -ril "<tema>" docs/ CONTRIBUTING.md frontend/CLAUDE.md scripts/CLAUDE.md`. Arquitectura y ubicación de archivos: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) y [`docs/REPOSITORY_STRUCTURE.md`](docs/REPOSITORY_STRUCTURE.md).

## Dominio de producción

El dominio canónico es `https://residenciafiscal.org`: toda ruta, enlace, comprobación HTTP, canonical, sitemap, JSON-LD y referencia a producción usa ese origen. `www.residenciafiscal.org` solo redirige a él.

`residenciafiscal.netlify.app`, `main--residenciafiscal.netlify.app` y `deploy-preview-*--residenciafiscal.netlify.app` son direcciones técnicas de Netlify, no URLs de producción: no se presentan ni se enlazan como tales. Las dos primeras sirven solo para diagnosticar el origen, dejándolo explícito; los `deploy-preview-*` son previews privados. Si Cloudflare impide una comprobación automatizada del dominio canónico, informa del bloqueo en vez de sustituir las rutas de producción por el origen de Netlify.

## Qué es y cómo está organizado

Corpus verificable construido desde 106 sentencias judiciales españolas sobre residencia fiscal (Art. 9 LIRPF) para investigadores fiscales, abogados tributaristas y compliance. Representa criterios de residencia (183 días, centro de intereses, familia, CDI), pruebas aportadas, razonamiento judicial y resultado (catálogo canónico de 7 valores en `VALID_RESULTADO_FINAL`, `src/config.py`).

El corpus y el chat son dos contextos separados. Python extrae texto literal, calcula hashes, valida propuestas del agente y compila el corpus v3; solo el chat recupera evidencia y llama al gateway para redactar. Las sentencias se preparan offline con Python más un agente: el gateway solo responde preguntas del chat, y no se añade un analizador LLM de PDF ni un endpoint `/analizar`. Las 106 están procesadas como borrador interno `AGENT_REVIEWED_ONLY`: no las presentes como revisadas por una persona ni las conectes al chat sin una decisión posterior basada en sus evaluaciones. Arquitectura, capas de autoridad, comparador A/B y handoff: [`docs/jurisprudence/CHAT_SYSTEM_ARCHITECTURE.md`](docs/jurisprudence/CHAT_SYSTEM_ARCHITECTURE.md).

España es la primera instancia de una plantilla común por jurisdicción, no un caso especial:

```text
/<pais>
├── /fuentes
├── /normativa
│   └── /<precepto>
├── /convenios
│   └── /<otro-pais>
├── /sentencias
│   └── /<sentencia>
└── /doctrina
    └── /<tema>
```

El slug sale siempre de `src/jurisdiction_catalog.json` mediante los constructores compartidos; no se concatena `"/espana"` en código reutilizable. Norma, sentencia y doctrina pertenecen a su jurisdicción fuente (fuente oficial u órgano judicial), aunque mencionen otros países. La plantilla no crea thin content: una sección o ficha sin corpus, revisión o contenido diferencial suficiente no se materializa y devuelve 404. Contrato y fases: [`docs/product/INTERNATIONAL_ARCHITECTURE.md`](docs/product/INTERNATIONAL_ARCHITECTURE.md).

## Desarrollo

Se usa `uv` (no pip/venv a mano) y un `Makefile` como interfaz única: `make help` lista los comandos. Un comando suelto se lanza con `uv run` (p. ej. `uv run python src/export_jurisprudence_case.py --help`), sin activar el entorno. Dependencias: la fuente de verdad es `pyproject.toml`; `uv.lock` fija las versiones y se versiona; no hay `requirements.txt` (`make export-requirements` lo genera para consumidores externos).

- `make fast-check`: gate antes de commitear (lint + tipos + tests). `make test` no llama a ningún LLM ni necesita secrets; los experimentos conversacionales de pago exigen `CONFIRM_PAID=1` y no forman parte de pytest. Ruff, mypy y pytest se configuran en `pyproject.toml`.
- `make dev` levanta FastAPI en `127.0.0.1:8010` y Vite en `127.0.0.1:5174` (`make dev PORT=9000` si el puerto está ocupado); solo la API: `make dev-api`.
- `make migrate-pypdf`: tras subir el pin de pypdf y regenerar el lock, compara todas las páginas y regenera la procedencia en staging; aborta si cambia texto o contenido jurídico. Solo comprobación: `PYPDF_MIGRATION_ARGS=--check`. Dependabot puede actualizar el pin; CI ejecuta `make validate-verbatim-corpus` sobre los 106 PDF. Detalle: [`docs/jurisprudence/VERBATIM_CORPUS.md`](docs/jurisprudence/VERBATIM_CORPUS.md#migrar-el-extractor).
- `make ci-local` / `make ci-changed`: si GitHub Actions no tiene minutos, reproducen los checks bloqueantes de `ci.yml`, `frontend.yml` (lint + typecheck) y gitleaks (`scripts/ci-local.sh`; test: `bash scripts/tests/test-ci-local.sh`).
- Evaluación F0.3 (`make build-chat-f03-review`, `build-chat-f03-legal-bundle`, `validate-chat-f03-review`, `validate-chat-absences-candidate`, `compile-chat-f03-results`): [`docs/experiments/CHAT_STRATEGY_F03_LEGAL_REVIEW_PROTOCOL.md`](docs/experiments/CHAT_STRATEGY_F03_LEGAL_REVIEW_PROTOCOL.md#comandos-make-de-la-evaluación-f03-y-ausencias). Al abogado solo se le entrega el ZIP de `build-chat-f03-legal-bundle`, sin clave X/Y ni resultados previos.
- CI: tres workflows (`ci.yml`, `frontend.yml`, `gitleaks.yml`) en push y PR contra `main`. Ninguno usa secrets configurados, a propósito (un job con API real va en un workflow aparte con `workflow_dispatch`). `ci.yml` no ignora `frontend/**` porque hay tests de pytest que leen ficheros del frontend: no lo añadas a `paths-ignore`. Gate local del frontend: `npm run fast-check`, más `npm run build` si cambian build, prerender, Edge o Vite; Vitest corre sin `--passWithNoTests`. Detalle: [`CONTRIBUTING.md`](CONTRIBUTING.md#ci-workflows-secrets-y-gate-del-frontend). Trampas de biome: [`frontend/CLAUDE.md`](frontend/CLAUDE.md).
- Calidad: los `output/analisis_*.jsonl` y los perfiles OKF/2 proceden del analizador retirado; pueden alimentar verificadores y migraciones, pero no hay comando vigente que reprocese los PDF con una API LLM (Git conserva el código anterior).

## Contrato del corpus

Los catálogos compartidos de criterios, categorías y resultados viven en `src/config.py`; el modelo canónico del chat es `residenciafiscal-case/3` ([`docs/jurisprudence/JURISPRUDENCE_CASE_SCHEMA_V3.md`](docs/jurisprudence/JURISPRUDENCE_CASE_SCHEMA_V3.md)).

Invariante jurídico: el texto de una sentencia no se reescribe, corrige, completa ni parafrasea. Puede formatearse, pero una cita solo se publica desde una subcadena exacta del texto bruto extraído del PDF; la normalización y el matching fuzzy sirven para localizar candidatos, no para construir texto judicial. Toda corrección o interpretación vive en metadatos o sidecars separados.

- Llamadas a modelos del chat: la V1 de producción es la Netlify Function TypeScript autosuficiente (adaptadores Node directos a OpenAI Responses para A y Gemini Interactions + File Search para B); no hay fallback de modelo ni `gpt_request` en ese runtime, y los adaptadores no crecen con routing ni fallback. El prototipo Python usa `gpt_request` (`src/llm_gateway_facade.py`) sobre `neutral-llm-gateway`, sin tabla de precios ni enrutado local. Un coste no calculable no se presenta como cero. Regla de los dos consumidores, política de modelos, límites y tests: [`docs/development/LLM_GATEWAY.md`](docs/development/LLM_GATEWAY.md#llamadas-a-modelos-v1-node-y-prototipo-python).
- Extracción de texto de PDF: el corpus verbatim sale de `src/verbatim_extraction.py` (pypdf, determinista, sin LLM). No hay OCR: un PDF escaneado no se procesa y no se añade OCR antes de que exista el caso real. `src/pdf_page_extraction.py` no es fuente verbatim. Detalle: [`docs/jurisprudence/VERBATIM_CORPUS.md`](docs/jurisprudence/VERBATIM_CORPUS.md#extracción-de-texto-de-los-pdf-no-hay-ocr).
- Verificación de citas: las `frases_clave` se contrastan con los PDF mediante un pipeline determinista sin LLM que separa localización de evidencia y fidelidad literal. Comando `make verify-citations`; rollout, gates y umbral: [`docs/jurisprudence/CITATION_VERIFICATION.md`](docs/jurisprudence/CITATION_VERIFICATION.md#pipeline-de-verificación-de-citas-y-rollout).
- Exportación OKF y `knowledge/`: el agente propone y Python valida. `knowledge/jurisprudencia/` y `knowledge/jurisprudencia-muestra-5/` se regeneran con el pipeline, no se editan a mano; las revisiones viven en `knowledge/annotations/` y no alteran el texto legal; el bundle OKF/2 legado (`knowledge/jurisprudencia/`) no se mezcla con el caso v3 (`knowledge/jurisprudencia-v3/`). Contrato y comandos: [`docs/jurisprudence/OKF_PIPELINE.md`](docs/jurisprudence/OKF_PIPELINE.md#exportación-jurisprudencial-okf), [`docs/jurisprudence/OKF_MARKDOWN_CONTRACT.md`](docs/jurisprudence/OKF_MARKDOWN_CONTRACT.md) y [`docs/jurisprudence/VERBATIM_CORPUS.md`](docs/jurisprudence/VERBATIM_CORPUS.md).
- Corpus v3, fases C/D/E0/F0.2/F0.3 y chat A/B: no registres una aprobación humana inexistente ni conectes el corpus completo al chat (su holdout no lo justifica, y el holdout nunca ajusta el retriever). La revisión jurídica F0.3 es ciega: `make compile-chat-f03-results` exige `CONFIRM_REVEAL=1` solo tras cerrar y versionar esa revisión. Historial de fases, cifras y comandos `make export-*`/`evaluate-*`: [`docs/jurisprudence/JURISPRUDENCE_DATA_V3_ROADMAP.md`](docs/jurisprudence/JURISPRUDENCE_DATA_V3_ROADMAP.md#historial-de-fases-del-corpus-v3-y-comandos-de-exportación); rutas de lectura en [`docs/README.md`](docs/README.md#jurisprudencia).
- Jurisdicciones, convenios y publicación de sentencias: `src/jurisdiction_catalog.json` es la única clave de cruce; `judgment.countries` es texto libre y no cruza nada; el frontend no guarda copia (proyecciones con `make export-frontend-projections`); la publicación de sentencias es una allowlist y `LOTES_PUBLICADOS` solo se declara con aprobación humana. Detalle: [`docs/product/INTERNATIONAL_ARCHITECTURE.md`](docs/product/INTERNATIONAL_ARCHITECTURE.md#catálogo-de-jurisdicciones-relaciones-bilaterales-y-publicación-de-sentencias).
- `normativa/` y `knowledge/normativa/`: el articulado no se reescribe ni se normaliza a NFKC (convertiría `1.º` en `1.o`); no hay LLM en ese pipeline. Reglas, normas derogadas y comandos `make descargar-normativa`/`export-normativa`/`enlazar-normativa`: [`docs/normativa/NORMATIVA.md`](docs/normativa/NORMATIVA.md#corpus-normativo-reglas-y-comandos).
- Una propuesta que no compila se corrige en el sidecar del agente, no en el verbatim ni en el caso generado.

## API, privacidad y operación

- API HTTP: `POST /chat` falla cerrado salvo activación y autenticación explícitas y es un prototipo local, no el target de la V1 (que es la Netlify Function); la API no expone `/analizar`. El servidor reconstruye el hilo desde el ledger, no desde el cuerpo de la petición, y cada estrategia ve solo su propio hilo; el coste no decide la admisión y el navegador no accede directamente a Supabase. Producción conserva el stub hasta completar configuración, privacidad y Deploy Preview. Contrato: [`docs/operations/SUPABASE_CHAT.md`](docs/operations/SUPABASE_CHAT.md#api-http-y-runtime-del-chat); despliegue y rollback: [`docs/operations/CHAT_DEPLOYMENT.md`](docs/operations/CHAT_DEPLOYMENT.md).
- Privacidad: `/privacidad` es la única página legal y no se crea una de aviso legal separada. Cada afirmación de esa página corresponde a algo verificable en el código, así que si cambias `store: false` de la estrategia A, el rate limit, la región de Supabase, el plazo de retención o un proveedor, actualiza la página en el mismo cambio. No se designa representante en la UE (art. 27 RGPD): es decisión deliberada del 1 de agosto de 2026, no un pendiente; no publiques uno inexistente ni afirmes en la página que no hace falta. Detalle: [`docs/operations/PRIVACY_AND_LEGAL.md`](docs/operations/PRIVACY_AND_LEGAL.md#privacidad-y-marco-legal-reglas-del-sitio).
- Sentry: los tres runtimes (API FastAPI, SPA React y la Netlify Function del chat) mandan a Sentry, fallan cerrado (sin `*_ENABLED` y sin DSN no arrancan) y borran cabeceras, cookies y cuerpo antes de enviar: una pregunta del chat es dato fiscal y no debe llegar a Sentry. La Function no usa el SDK de Sentry, deliberadamente (envelope a mano). Todo `VITE_*` viaja público en el bundle; `SENTRY_TOKEN`/`SENTRY_ORG_SLUG` son solo del build de sourcemaps y no llevan ese prefijo. Un cuarto runtime se declara también en `.autofix.yml` y en el registro del control plane. Detalle: [`docs/operations/CHAT_OBSERVABILITY.md`](docs/operations/CHAT_OBSERVABILITY.md#errores-en-producción-sentry-y-costes-del-chat); autofix: [`docs/operations/AUTOFIX.md`](docs/operations/AUTOFIX.md); variables: [`README.md`](README.md#errores-en-producción-sentry).
- Costes del chat: cada respuesta real registra por separado tokens, modelo efectivo, coste marginal en USD, medición y latencia; el coste no se muestra en la interfaz (vive en el ledger de Supabase y en la consola local). Las cifras antiguas por PDF son históricas y no sirven para presupuestar.
- Supabase, tablas nuevas en `public`: la migración que cree una tabla usada por el backend incluye `GRANT SELECT, INSERT, UPDATE, DELETE ON public.<tabla> TO service_role;` (solo lo que use) y `GRANT USAGE ON SEQUENCE` si hay `serial`/`bigserial`; no uses `GRANT ... ON ALL TABLES` ni grants a `anon`/`authenticated` fuera de lo documentado. Hoy `public` no tiene tablas (los datos viven en `private`, vía RPC con `REVOKE ALL` + `GRANT EXECUTE`). Contexto: [`docs/operations/SUPABASE_CHAT.md`](docs/operations/SUPABASE_CHAT.md#tablas-nuevas-en-public-grant-a-service_role).
- Backups de Supabase en R2 (tres `systemd timer` del VPS `alfredo`, schema `private`, checkout que no se actualiza solo): [`scripts/backup/CLAUDE.md`](scripts/backup/CLAUDE.md) y [`docs/operations/BACKUPS.md`](docs/operations/BACKUPS.md).
- Informe semanal de tráfico a Telegram (una línea por analítica; GA4 y PostHog no se promedian): [`scripts/CLAUDE.md`](scripts/CLAUDE.md) y [`docs/operations/WEEKLY_TRAFFIC_REPORT.md`](docs/operations/WEEKLY_TRAFFIC_REPORT.md).
- Netlify por CLI (variables por contexto, redeploy desde git): [`docs/operations/NETLIFY.md`](docs/operations/NETLIFY.md). No uses `netlify deploy --prod` desde local; el despliegue sale de git.

## Frontend

SPA React en `frontend/`, desplegada en Netlify: chatbot que consulta el corpus de sentencias en lenguaje natural. Trampas del stack, marca, estado del motor de chat y despliegue: [`frontend/CLAUDE.md`](frontend/CLAUDE.md), que se carga al trabajar en ese directorio.

La disponibilidad la vigila UptimeRobot desde fuera: dos monitores de palabra clave cada 5 minutos, uno sobre la home y otro sobre `data/corpus.json`. El fallback devuelve 404, pero la palabra clave comprueba además que la home y el corpus contienen el artefacto esperado. Monitores, credenciales y la trampa de la API v2 (rechaza toda escritura en este plan): [`docs/operations/UPTIMEROBOT.md`](docs/operations/UPTIMEROBOT.md).

Un país, un corpus: solo España tiene corpus y abrir un país exige un especialista que valide. Al escribir copy, no afirmes que el corpus español esté revisado por expertos (las anotaciones están en `status: proposed`); el registro es profesional (un test impide «lo puede abrir cualquiera»). El recuento de países sale de `countryRoutes.json`, no se escribe en prosa. Canales y ruta en `frontend/src/lib/contribution.ts` (`/colaborar`); contrato en [`CONTRIBUTING.md`](CONTRIBUTING.md) y [`docs/product/COUNTRY_PAGES.md`](docs/product/COUNTRY_PAGES.md#un-país-un-corpus-copy-y-circuito-de-colaboración).

## Repositorio público

El repo es público desde el 1 de agosto de 2026, así que no se añade nada privado. Reglas que se rompen sin querer: `LICENSE` contiene el texto MIT y nada más (la salvedad de los corpus vive en [`NOTICE.md`](NOTICE.md)); si añades ficheros a `sentencias/` o `normativa/`, actualiza su inventario `readme.txt` y comprueba su `AVISO_LEGAL.md`; sin rutas absolutas (`/home/ubuntu/...`) en código ni documentación pública (excepción: units de systemd); ningún workflow usa secrets; el correo personal no aparece en ficheros versionados; antes de tocar la visibilidad o purgar historia, escanea con gitleaks todas las refs y declara excepciones con valor exacto en `.gitleaks.toml`. Detalle: [`docs/REPOSITORY_STRUCTURE.md`](docs/REPOSITORY_STRUCTURE.md#ficheros-públicos-del-repositorio).

`docs/superpowers/` (`plans/` y `specs/`) es scratch local en `.gitignore`: no se enlaza desde un fichero versionado ni se quita del `.gitignore`. Un documento que haya que enlazar se promociona antes a `docs/` (sin rutas absolutas, repos privados ni credenciales); los planes de ejecución no se promocionan. Regla completa: [`docs/REPOSITORY_STRUCTURE.md`](docs/REPOSITORY_STRUCTURE.md#planes-y-diseños-de-trabajo-superpowers).

## Flujo de trabajo

- Terminado: el cambio hace lo pedido, `make fast-check` en verde y commit local de los archivos de la tarea, sin pedir permiso. Push solo con autorización explícita del usuario.
- Varias sesiones de agentes pueden trabajar a la vez: comprueba `git status` y que el HEAD es tuyo antes de stagear, commitear o reescribir historia.
- KISS: la solución más pequeña que resuelva el caso actual.
- Revisión cruzada con Codex (`/codex:review --wait`): opcional, una sola vez al cerrar una feature nueva, un refactor multi-archivo, lógica de seguridad/auth, infra/deploy o migraciones DB, y antes de pedir push (`--scope branch --base main`); no para typos, comentarios, logging, formato ni cambios de una línea. Con hallazgos serios: `/codex:rescue --resume "aplica los fixes propuestos"` antes del commit de cierre.
- Secretos: verlos en una sesión no obliga a rotarlos. Se rotan cada 90 días, y en el momento si se exponen en un sitio público o a terceros o quedan invalidados.
