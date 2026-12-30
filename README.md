# homelab

- `root.yaml`: 처음 한 번만 적용. ArgoCD가 `apps/`를 감시하게 함
- `apps/`: 앱마다 ArgoCD Application 하나
- `minecraft/`: 마인크래프트 매니페스트

## 앱 추가

1. `<앱>/`에 Deployment, Service, Ingress를 넣는다.
2. `apps/minecraft.yaml`을 `apps/<앱>.yaml`로 복사해 `name`, `path`, `namespace`를 바꾼다.
3. 커밋하고 push한다.

Deployment의 파드 spec에는 아래를 넣는다. CP에서 이 PC(WSL)로 가는 파드 통신이 막혀 있어,
`buruserver`에 뜬 파드에는 Traefik이 연결하지 못한다.

    nodeSelector:
      kubernetes.io/hostname: archdaburu

비밀번호와 토큰은 커밋하지 않는다.