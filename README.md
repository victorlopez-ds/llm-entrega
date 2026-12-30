# Asistente turístico de Tenerife

Proyecto de desarrollo de un asistente conversacional basado en modelos de lenguaje (LLM), capaz de responder consultas sobre turismo en Tenerife utilizando documentación de referencia y herramientas externas.

## Funcionalidades

- **Consulta documental (RAG):** recuperación de información relevante mediante embeddings y una base de datos vectorial.
- **Consulta meteorológica:** obtención de predicciones mediante la API de Open-Meteo.
- **Tool Calling:** selección y ejecución de herramientas por parte del modelo según las necesidades de cada consulta.
- **Historial conversacional:** mantenimiento del contexto entre los distintos mensajes del usuario.

## Tecnologías

- Python
- LangChain
- Google Gemini
- Pydantic
- Open-Meteo API
- Embeddings y búsqueda vectorial

## Estructura del proyecto

```text
├── data/
│   └── TENERIFE.pdf
├── resources/
│   └── prompt_tourism_assistant.txt
├── entrega.ipynb
└── README.md