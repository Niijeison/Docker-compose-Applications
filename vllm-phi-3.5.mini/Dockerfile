FROM python:3.10

RUN pip install torch transformers accelerate

WORKDIR /app
COPY test_phi.py .

CMD ["python", "test_phi.py"]
