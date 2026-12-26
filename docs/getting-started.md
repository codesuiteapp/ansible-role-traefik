# Traefik 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3와 sudo 권한이 필요합니다. Docker Engine과 Compose v2 플러그인을 VM에 미리 설치하고 게시 포트는 실습망에서만 접근하도록 제한하세요.

먼저 `devops_net`을 준비합니다. 템플릿이 Docker 소켓과 `--api.insecure=true`를 사용하므로 외부 접근이 차단된 VM에서만 실습합니다. 관리자 API 노출 정책을 검토한 후 배포하세요.

[의존성](../meta/main.yml)에 따라 User role도 받습니다. 새 VM에서 계정과 그룹 rolelab, UID 23145가 사용 중이 아닌지 확인하세요. 기존 계정과 그룹을 사용하면 아래 예제에서 create_user를 false로 바꾸고 이름을 맞춥니다.

```bash
mkdir -p ~/role-labs/traefik/roles
cd ~/role-labs/traefik
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-traefik.git roles/codesuiteapp.traefik
git clone https://github.com/codesuiteapp/ansible-role-user.git roles/codesuiteapp.user
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-traefik roles/codesuiteapp.traefik`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-traefik on an isolated host
  hosts: lab
  become: true
  vars:
    create_user: true
    adm_user: rolelab
    adm_group: rolelab
    adm_uid: 23145
    grant_passwordless_sudo: false
    use_dkr_net: true
    dkr_network: devops_net
    traefik_domain: proxy.example.invalid
    use_cert: false
  roles:
    - codesuiteapp.traefik
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다. sudo 암호가 필요하면 권한 상승 명령에 `-K`를 추가합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible lab -i inventory.ini -b -m ansible.builtin.command -a 'docker compose version'
ansible-playbook -i inventory.ini site.yml --limit node1
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
sudo docker compose --project-directory /app/traefik-docker config --quiet
sudo docker compose --project-directory /app/traefik-docker ps
```

컨테이너의 80, 443, 8780 포트가 각각 9080, 9443, 8765에 연결됐는지 확인합니다. 실제 라우팅은 설정한 Host 이름으로 확인합니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 설정이 같고 서비스가 정상 실행 중이면 컨테이너 ID가 유지되어야 합니다. [문제 해결](troubleshooting.md)에서 변경이 반복되는 원인을 확인하세요.

[README로 돌아가기](../README.md)
