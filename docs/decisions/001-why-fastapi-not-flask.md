# ADR 001: Python FastAPI over Flask for microservices

**Date:** $(date +%Y-%m-%d)
**Status:** Accepted

## Context

Need a Python web framework for 4 microservices that must:
- Handle concurrent requests efficiently
- Expose Prometheus metrics easily
- Be self-documenting (OpenAPI)
- Support async I/O for Kafka producer/consumer calls

## Decision

Use FastAPI.

## Reasons

- **Async native:** FastAPI uses ASGI (uvicorn). Flask uses WSGI (gunicorn).
  When order-service calls auth-service to validate a token, Flask blocks the
  thread waiting for the response. FastAPI awaits it — the thread is free to
  handle other requests. At scale this is the difference between 100 RPS and
  1000 RPS on the same hardware.

- **Automatic OpenAPI docs:** /docs endpoint generated from code.
  No extra work, always in sync with the actual API.

- **Pydantic validation:** Request bodies are validated before hitting
  business logic. Bad requests fail fast with clear errors, not cryptic
  500s inside your handler.

- **prometheus-fastapi-instrumentator:** One line instruments all endpoints.
  Flask requires manual decorator on every route.

## Tradeoffs

- Flask has more tutorials online (easier to find help)
- FastAPI async requires understanding of Python async/await
- Slightly higher learning curve for junior engineers

## Consequence

All services use FastAPI + uvicorn. Async patterns must be understood
before adding new endpoints that make external calls.
