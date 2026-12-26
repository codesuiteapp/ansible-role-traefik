# Traefik

Docker 서비스와 파일 기반 라우팅 규칙을 연결하고 선택적으로 TLS 인증서를 배포합니다.

외부 네트워크를 먼저 검사합니다. 인증서 파일은 제어 머신에서 제공하며 로그 파일을 매번 갱신하지 않습니다.

[전체 Ansible Role 목록과 사용 가이드](https://github.com/codesuiteapp/ansible-roles/blob/main/docs/roles.md)

## 사용 가이드

1. [설치와 첫 실행](docs/getting-started.md)
2. [주요 설정과 기본값](docs/configuration.md)
3. [업그레이드와 복구](docs/upgrade.md)
4. [문제 해결](docs/troubleshooting.md)

[기본값](defaults/main.yml) · [실행 작업](tasks/main.yml) · [이슈](https://github.com/codesuiteapp/ansible-role-traefik/issues) · [라이선스](LICENSE)
