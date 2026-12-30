# 백엔드 단기 심화 10기 과제 제출 — Docker Desktop Kubernetes 기초실습

교안: https://www.thinkpl.co/posts/97

## 실습 전 준비사항

### Docker Desktop 설정

1. Docker Desktop을 최신 버전으로 업데이트합니다.
2. **Settings → Kubernetes**로 이동합니다.
3. **Enable Kubernetes**를 활성화합니다.
4. **Cluster Settings**에서 `kubeadm`을 선택합니다.
5. **Apply & Restart**를 클릭하고 설치가 완료될 때까지 기다립니다. (약 3~5분)

## 실습 전 참고사항

실제 Kubernetes 클러스터에는 여러 대의 서버가 필요하지만, 학습 단계에서는 Docker Desktop이 제공하는 단일 노드 클러스터로 실습할 수 있습니다. 단일 노드 클러스터는 한 대의 컴퓨터에서 Kubernetes 구성 요소를 실행하는 학습용 환경입니다.

## kubectl이란?

**kubectl**(큐브컨트롤 또는 큐브시티엘)은 Kubernetes 클러스터와 대화하는 명령줄 도구입니다. Kubernetes에 명령을 전달하는 리모컨이라고 생각하면 됩니다. TV를 켜고 끄듯이, kubectl로 Pod를 만들고 삭제할 수 있습니다.

## 제출 방법

1. 이 저장소를 본인 계정으로 fork 한 뒤 clone 합니다.
2. 강의에서 만든 YAML 파일을 `0001`처럼 강 번호 폴더에 넣습니다.
3. 실행 결과 캡처를 PR 본문에 붙입니다.

파일 배치 예시:

```text
0001/
└── deployment.yaml
```

## PR 규칙

- PR 이름: `[홍길동/완료] 0001`, `[홍길동/진행중] 0001`, `[홍길동/실패] 0001` 중 하나
- 다음 단계 PR을 보내기 전에 이전 PR을 close 합니다.
