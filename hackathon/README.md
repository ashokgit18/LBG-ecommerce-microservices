# LBG E-commerce Microservices Hackathon

## Overview
Deployment of Google Online Boutique on Google Kubernetes Engine (GKE)
with Istio service mesh integration.

## Implemented Components
- GKE microservices deployment
- Kubernetes services and deployments
- Horizontal Pod Autoscaling
- Istio sidecar injection
- Istio PeerAuthentication and mTLS policies
- Payment service canary routing (90% v1 / 10% v2)
- Canary rollback to v1
- Load testing using Online Boutique load generator
- Cloud Monitoring integration

## Environment
- Cluster: lbg-dev-gke
- Region: us-central1
- Namespace: ecommerce

## Custom Files
- istio/ecommerce-mtls.yaml
- istio/payment-canary.yaml
- kubernetes/payment-v2.yaml

## Upstream Project
https://github.com/GoogleCloudPlatform/microservices-demo
