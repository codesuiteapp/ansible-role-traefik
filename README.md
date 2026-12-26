# Ansible Role: Traefik

## Deployment notes

With use_cert enabled, set traefik_cert_src to a private controller directory containing traefik_cert and traefik_key. Missing source files stop the run. Set use_svc_prometheus and trf_prometheus_url together.

Requires community.docker >= 3.6 and the Docker Compose v2 CLI plugin. The module uses Docker CLI discovery instead of docker_compose_bin. Provision the external network first if use_dkr_net is enabled. The role reconciles the project without running compose down.
