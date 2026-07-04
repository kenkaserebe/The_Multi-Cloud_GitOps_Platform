# multi-cloud-gitops-platform/hello-world-app/Dockerfile


## THIS DOCKER_IMAGE FOLDER SHOULD BE IN A SEPERATE REPOSITORY WITH THE .GITHUB FOLDER
## SO THAT AN UPDATE ON THE OTHER FOLDERS (1-4) DOESN'T RUN THE CI (GITHUB ACTIONS)
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# You can set an environment variable to distiguish clouds in the response
# ENV CLOUD=aws # will be overridden in Kubernetes manifest

CMD ["python", "app.py"]