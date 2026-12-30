# 0002 kubectl 기본 명령어

## 1. 클러스터 상태 확인
```bash 
  # 노드 목록 조회 
  kubectl get nodes 
 
  # 노드 상세 정보 조회 
  kubectl describe node desktop-control-plane 
 
  # 클러스터 정보 조회 
  kubectl cluster-info 
 
  # 현재 컨텍스트 확인 
  kubectl config current-context 
  ``` 

## 2. 네임스페이스 확인

  ```bash 
  # 네임스페이스 목록 조회 
  kubectl get ns 
 
  # kube-system 네임스페이스의 주요 리소스 조회 
  kubectl get all -n kube-system 
  ```