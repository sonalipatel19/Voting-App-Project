FROM tiangolo/uwsgi-nginx-flask:python3.11

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY main.py .
COPY azure-vote/azure-vote/config_file.cfg /app/config_file.cfg

CMD ["gunicorn", "--bind", "0.0.0.0:80", "main:app"]