## Cómo levantarlo

1. Copiá `.env.example` a `.env` y poné tu contraseña de n8n en `N8N_PASSWORD`.
2. `docker compose up -d`
3. Entrá a http://localhost:5678

## Workflows disponibles

| Workflow | Descripción | Costo aprox. | Cuándo usarlo |
|---|---|---|---|
| v0 | Prompt inicial básico | USD 0.0001/msg | Histórico |
| v1 | Prompt mejorado con jerga del barrio | USD 0.0001/msg | Mensajes solo texto |
| v2 - Vision | Texto + análisis de imagen | USD 0.005/msg | Cuando solo se necesita Vision |
| v3 - Inteligente | Ruteo condicional automático | Variable | **Recomendado para producción** |

El v3 detecta si el mensaje incluye foto y rutea automáticamente al modelo más eficiente.

## Métricas

### Semana 1 - Día 4 (Prompt v0)
- Casos probados: 8
- Aciertos: 7
- Tasa de acierto: 87,5%
- Limitaciones identificadas: no distingue incidente vs control rutinario, áreas no validadas, UF sin extraer.

### Semana 1 - Día 5 (Prompt v1)
- Casos clave probados: 6
- Aciertos: 6
- Tasa de acierto: 100%
- Mejoras incorporadas:
  - Distinción Incidente / Control_rutinario / Conversacional
  - Lista cerrada de áreas válidas
  - Manejo de servicios externos (Bomberos/Policía/SAME)
  - Extracción automática de UF
  - Diccionario de jerga del barrio
  - 7 ejemplos few-shot con casos reales