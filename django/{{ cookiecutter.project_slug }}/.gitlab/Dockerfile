FROM python:{{ cookiecutter.python_version }}-slim-bookworm AS base
COPY --from=ghcr.io/astral-sh/uv:0.13.12 /uv /uvx /bin/

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DEBIAN_FRONTEND=noninteractive

COPY . .

FROM base AS app

ENV UV_NO_DEV=1 \
    UV_NO_CACHE=1
RUN uv sync --group production

ENV UV_NO_SYNC=1
RUN uv run manage.py collectstatic --no-input
