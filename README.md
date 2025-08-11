# Task 5 - Kubernetes with Minikube

## Overview
This project demonstrates deploying an Nginx app on a Kubernetes cluster using Minikube on AWS EC2.

## Files
- deployment.yaml
- service.yaml

## How to Run
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
minikube tunnel
kubectl get svc
