# DevOps 프로젝트: 방명록 파이프라인

202344031 강슬규
발표 자료: `devops_miniproject.pptx`

방명록 앱을 도커, 쿠버네티스, GitHub Actions, Argo CD로 배포해 본 기록입니다.

흐름: 코드 수정 → PR·머지 → CI 검사 → ghcr.io 푸시 → Argo CD → Kubernetes 배포

## 바꿔 본 설정
- APP_TITLE: "강슬규의 방명록"
- THEME_COLOR: #e11d48 (빨강)
- replicas: 2 → 3
- 포트: Service port 80 → 8000
- Probe: /healthz → /healthzz 후 원복
- 코드 수정 후 이미지 태그를 828915c로 변경

## 실패담
1. 저장소가 Memory로 나옴: 재시작 직후 Redis를 못 찾아서 → `kubectl rollout restart deployment guestbook`으로 해결
2. CI 테스트 실패: `/healthz`가 200이 아니라 500을 답해서 → 코드를 고쳐 PR(#4)로 머지

## 느낀 점
Git에 적은 대로 클러스터가 맞춰지는 흐름이 인상적이었고, 다시 한다면 작업 전에 브랜치부터 확인하겠습니다.
