# DevOps Project 2 — Kubernetes Deployment

## What this project does
Deploys a Dockerized web application on a Kubernetes cluster using Minikube with 2 replicas.

## Tools used
- Kubernetes
- Minikube
- kubectl
- Docker
- Docker Hub

## Project flow
Docker image built → pushed to Docker Hub → Kubernetes pulls image → deploys 2 replicas → exposed via NodePort service

## Files
- Dockerfile — builds the Docker image
- deployment.yml — deploys 2 replicas on Kubernetes
- service.yml — exposes app on NodePort 30001

## How to deploy
kubectl apply -f deployment.yml
kubectl apply -f service.yml
minikube service devops-app-service
