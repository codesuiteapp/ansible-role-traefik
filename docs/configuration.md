# Traefik 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `traefik_http_port` | 9080 | 호스트에 게시하는 포트입니다. |
| `traefik_home` | /app/traefik-docker | Compose 프로젝트 경로입니다. |
| `traefik_image` / `traefik_ver` | library/traefik / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | true / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `traefik_https_port` / `traefik_mgmt_port` | 9443 / 8765 | 각각 컨테이너 443과 8780에 연결합니다. |
| `traefik_domain` | domain_name 값 | 규칙에 사용할 실제 서비스 호스트명으로 바꿉니다. |
| `use_cert` / `traefik_cert_src` | false / cert | 제어 머신의 인증서 원본 폴더입니다. |
| `traefik_cert` / `traefik_key` | devops_com.crt / devops_com.key | 파일 이름을 지정합니다. 대상에 0600으로 복사합니다. |
| `use_svc_prometheus` / `trf_prometheus_url` | false / 미정의 | Prometheus 경로를 활성화할 때는 주소를 함께 지정합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [경로 변수](../vars/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
