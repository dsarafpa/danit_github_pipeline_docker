FROM python:3.11-slim-bookworm
WORKDIR /app
COPY app.py .
RUN useradd --create-home appuser
USER appuser
HEALTHCHECK CMD python -c "print('ok')" || exit 1
CMD ["python", "app.py"]
