# Marketing Audit API

Backend de auditoría de marketing digital y presencia pública, desarrollado en Python con FastAPI. Reúne evidencias de sitios web y canales digitales, organiza hallazgos y genera entregables para análisis profesional.

## Capacidades presentes en el código

- Recolección de información pública de sitios web: metadatos, enlaces, contenido, robots.txt y sitemap.
- Auditoría visual mediante renderizado de navegador e integraciones opcionales.
- Análisis de señales públicas de redes sociales y enriquecimiento mediante proveedores de búsqueda.
- Informes de auditoría, evidencias y estado de los colectores.
- Generación de paquetes de entregables en HTML, PDF, Markdown y JSON.
- Integración opcional con Google Drive para guardar entregables.

## Tecnologías

Python, FastAPI, Pydantic, HTTPX, Uvicorn, Playwright y Browserbase (según configuración), ReportLab y Google Auth.

## Inicio local

Crear un entorno virtual e instalar las dependencias:

```bash
python -m venv .venv
python -m pip install -r requirements.txt
```

Ejecutar el servicio desde el entorno virtual:

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Consultar la documentación interactiva de FastAPI en `http://127.0.0.1:8000/docs` y el [esquema de integración](gpt_action_schema/marketing_auditor_openapi.json). Configurar las credenciales necesarias en variables de entorno antes de usar los proveedores externos.

## Rutas principales

| Ruta | Propósito |
|---|---|
| `GET /api/status` | Estado de la API |
| `POST /collect/public-presence` | Recolección de presencia pública |
| `POST /audit/visual-site` | Auditoría visual de sitio |
| `POST /audit/social-public` | Auditoría de redes sociales |
| `POST /deliverables/report-package-v4` | Generación de paquete de informe |

## Alcance y límites

La disponibilidad de datos depende de los permisos, proveedores, cuotas y restricciones de cada plataforma. Una señal no accesible no equivale a cero. Las integraciones pueden requerir servicios de terceros o credenciales. La presencia de una ruta no garantiza su funcionamiento en producción.

No versionar credenciales, sesiones autenticadas, datos de clientes ni entregables privados. Este README describe el alcance observado en el código; no certifica el despliegue ni la cobertura de las auditorías.
