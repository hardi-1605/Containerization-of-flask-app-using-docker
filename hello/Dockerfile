FROM python:3.10-slim

WORKDIR /app

# Copy only requirements first (best practice for caching)
COPY requirements.txt .

RUN pip install -r requirements.txt

# Now copy the rest of the project
COPY . .

CMD ["python", "app.py"]

