# Scoped Guidance: `kube-test/`

Follow global rules from the repository root `AGENTS.md` first. If this directory is used as a standalone submodule checkout, apply these local rules and also follow any parent/superproject policy when present.

## Directory Purpose
- Kubernetes deployment and kustomize test manifests used for infra-oriented experiments.

## Directory-Specific Expectations
- Keep Kubernetes manifests (`*.yaml`) declarative and focused on deployment/test configuration.
- Preserve `kustomization.yaml` as the source of composition; update listed resources/images/secrets consistently when adding manifests.
- Treat secret-related files carefully: avoid introducing plaintext credentials beyond intentionally local test samples.
