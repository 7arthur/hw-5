FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY server.py tools.py schedule.json ./
USER 65534:65534
CMD ["python", "-B", "server.py", "--host", "0.0.0.0", "--port", "8000"]
