FROM tiangolo/uwsgi-nginx-flask:python3.11

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt
COPY main.py .