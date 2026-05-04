# Sistema de Novedades Operativas - Barrio Privado

Proyecto de automatización para la gestión de novedades detectadas por
controllers durante recorridas operativas en barrio privado de 600 UF
con complejo deportivo.

## Estado actual: Semana 1 - MVP del clasificador

Workflow básico que recibe mensajes vía webhook y devuelve respuesta
estructurada. Próximos pasos: integración con OpenAI (día 4-5) y
WhatsApp Cloud API (semana 2).

## Stack tecnológico

- **n8n** (orquestador, self-hosted con Docker)
- **OpenAI GPT-4o-mini** (clasificación con IA, próximamente)
- **Airtable** (base de datos, próximamente)
- **WhatsApp Cloud API** (canal de captura, próximamente)

## Cómo levantar el entorno

### Requisitos previos
- Docker Desktop instalado y corriendo
- Git instalado
- VS Code (recomendado)

### Pasos
1. Cloná el repositorio.
2. Levantá n8n: docker compose up -d
3. Accedé a http://localhost:5678 y creá usuario admin.
4. Importá el workflow desde `workflows/Clasificador_de_novedades_v0.json`.

### Comandos útiles
- Ver estado: `docker compose ps`
- Ver logs: `docker compose logs -f n8n`
- Apagar: `docker compose stop`
- Levantar de nuevo: `docker compose start`

## Estructura del proyecto
barrio-novedades/
├── docker-compose.yml    # Configuración de n8n con Docker
├── .gitignore            # Archivos excluidos del repo
├── README.md             # Este archivo
├── workflows/            # Workflows exportados de n8n
│   └── Clasificador_de_novedades_v0.json
└── n8n-data/             # Datos de n8n (excluido de Git)

## Métricas semana 1

- Mensajes de prueba: 4
- Respuestas exitosas: 4
- Tasa de éxito: 100%
- Próxima meta: clasificación con IA (semana 1 día 4-5)

## Autor

Estudiante de Ingeniería Informática - Proyecto ad honorem.