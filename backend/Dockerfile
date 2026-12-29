FROM python:3.11-slim

WORKDIR /app

# System deps for RDKit, BioPython, Open Babel
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libxrender1 \
    libxext6 \
    openbabel \
    autodock-vina \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd --system appuser && useradd --system --gid appuser --no-create-home appuser

COPY requirements-lock.txt .
RUN pip install --no-cache-dir --only-binary=:all: --require-hashes -r requirements-lock.txt

COPY --chown=appuser:appuser app ./app
COPY --chown=appuser:appuser models ./models
RUN mkdir -p /app/uploads /app/data && chown -R appuser:appuser /app/uploads /app/data
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
