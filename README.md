# CloudNativePG Operator Kustomize Configuration

This repository contains Kustomize configuration for deploying the CloudNativePG Operator.

## Contents

- `cnpg-operator.yaml`: CloudNativePG Operator v1.25.1 manifests
- `kustomization.yaml`: Kustomize configuration with namespace and labels

## Usage

This can be used as a remote kustomize base:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - https://github.com/YOUR_USERNAME/cnpg-kustomize-public//?ref=main
```

## Source

Operator manifests downloaded from: https://github.com/cloudnative-pg/cloudnative-pg/releases/download/v1.25.1/cnpg-1.25.1.yaml

## License

This repository contains operator manifests from the CloudNativePG project, which is licensed under Apache 2.0.
