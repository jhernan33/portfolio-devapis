# Revisión del backend y del PR #28

20 de diciembre de 2026 · Linux x86-64 · Base de comparación `2244d0b`

## Decisión

El [PR #28](https://github.com/jhernan33/portfolio-devapis/pull/28) en
`7ade1b3` falla al construir la imagen. Cambia únicamente la etiqueta de
Python. Con 3.15, pip intenta compilar asyncpg 0.31.0 y la imagen slim carece
de `gcc`. [asyncpg 0.32.0](https://pypi.org/project/asyncpg/0.32.0/) publica
binarios para esta plataforma. La actualización debe incluir ese cambio.

Se verificó [Python 3.15.3](https://www.python.org/downloads/release/python-3153/)
con la [imagen oficial](https://hub.docker.com/_/python) `python:3.15-slim`,
digest `sha256:614f36057c9e5cc2d5e0f537d9e6986170e27bc010d05aefe969ab3e11da9f5f`.
La etiqueta puede cambiar con cada parche. El resultado corresponde a las
imágenes reconstruidas en esta revisión, sin acceso a producción.

## Resultados de seguridad

Trivy 0.77.0, con la misma base de avisos del 20 de diciembre en ambos casos.
Cada identificador se cuenta una vez por ecosistema, aunque afecte a varios paquetes.

| Componente | Antes, Python 3.12.16 | Después, Python 3.15.3 |
| --- | ---: | ---: |
| Starlette | 7 | 0 |
| pip y sus componentes internos | 6 | 0 |
| Debian 13.8 | 103 | 103 |

- FastAPI 0.115.0 limitaba Starlette a versiones anteriores a 0.39. Se
  actualizaron juntos. `pip-audit` 2.10.1 no encontró avisos en las 21
  distribuciones instaladas en la imagen final ni en el entorno de pruebas.
  Docker instala solo paquetes binarios, ejecuta `pip check` y desinstala
  pip antes de ejecutar la API.
- En `POST /api/track`, el límite de 512 bytes se comprobaba después de
  cargar el cuerpo completo. Ahora la lectura se corta al superar el límite
  y se conserva el contrato de registrar la visita sin página.
- En las pruebas de navegador, Playwright 1.49.1 estaba afectado por
  [CVE-2025-59288](https://github.com/advisories/GHSA-7mvr-c777-76hp).
  Tras actualizar a 1.66.1, `npm audit` devolvió cero avisos.

### Riesgo residual de Debian

Trivy clasificó 15 identificadores como altos, 42 como medios y 35 como
bajos. Otros 11 quedaron sin clasificación. No hubo críticos ni versiones
corregidas indicadas para los paquetes de esta imagen. Un aviso sobre un
paquete instalado no demuestra que sea explotable desde la API.

| Componente | Alertas altas |
| --- | --- |
| SQLite | CVE-2026-119373, [CVE-2026-119374](https://security-tracker.debian.org/tracker/CVE-2026-119374), CVE-2026-119379, CVE-2026-119586, CVE-2026-154739, CVE-2026-154740 |
| util-linux | CVE-2026-76642, [CVE-2026-78408](https://security-tracker.debian.org/tracker/CVE-2026-78408), CVE-2026-78409, CVE-2026-78410 |
| ncurses, systemd, ACL, dpkg y Perl | CVE-2025-69720, CVE-2026-16742, CVE-2026-54369, CVE-2026-91094, CVE-2026-9538 |

El servicio utiliza PostgreSQL. En las pruebas arrancó como usuario sin
privilegios, con raíz de solo lectura, sin capacidades de Linux y con
`no-new-privileges`. Conviene conservar esos controles y repetir el
análisis al reconstruir con una base actualizada.

## Validación

- 253 pruebas superadas tanto en 3.15.3 como en 3.12.16. Ruff validó estilo
  y formato. La CI ejecuta 3.15 y Ruff conserva 3.12 como mínimo de sintaxis.
- PostgreSQL 17 aislado, con cinco migraciones aplicadas y reinicio sin
  reaplicarlas. Se verificaron salud, escritura de una visita, consulta
  autenticada y respuesta 401 sin credenciales. Sin cambios de esquema.
- Chromium en escritorio y móvil. Pasaron 14 pruebas y se omitieron en
  escritorio las dos exclusivas de móvil.

Para repetir el análisis de la imagen desde la raíz del repositorio con
Docker y Trivy instalados, ejecutar los siguientes comandos.

```bash
docker build --pull -t cv-analytics:revision ./backend
trivy image --scanners vuln cv-analytics:revision
```
