<<<<<<< HEAD

FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --timeout=120 -r requirements.txt

COPY . .

EXPOSE 4000

=======
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt . 
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 4000
>>>>>>> 00dafeec0b722463fe6bb98375a5074033cd3ea8
CMD ["python", "main.py"]
