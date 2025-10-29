Sandeep App Demo
=================

Contents:
- index.html
- style.css
- images/ (3 sample professional images)
- Dockerfile
- deployment.yaml (update ACCOUNT and REGION)
- service.yaml

Quick steps:
1. Build image:
   docker build -t sandeep-app-demo .
2. Tag for ECR:
   docker tag sandeep-app-demo:latest ACCOUNT.dkr.ecr.REGION.amazonaws.com/sandeep-app-demo:latest
3. Authenticate & push:
   aws ecr get-login-password --region REGION | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com
   docker push ACCOUNT.dkr.ecr.REGION.amazonaws.com/sandeep-app-demo:latest
4. Update deployment.yaml with your ACCOUNT and REGION and apply:
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
