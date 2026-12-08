## 9주차 (Week 9)

---

### 오늘 배운 내용 (What I Learned)

- 쿠버네티스
- 선언형 (Declarative)

---

### 주요 단어 (Key Terms)

- **클러스터 (Cluster)**: 1개 이상의 노드로 구성된 쿠버네티스 관리 환경
- **Control Plane**: 클러스터를 관리하는 두뇌
- **노드 (Node)**: 컨테이너가 실제로 도는 서버
- **Pod**: 컨테이너를 감싼 최소 단위
- **네임스페이스 (Namespace)**: 클러스터 안의 칸막이
- **kubectl**: 클러스터에 명령을 보내는 도구

---

### kubectl get nodes 결과

![kubectl get nodes 결과](https://github.com/user-attachments/assets/8df7f20e-40f2-4af4-859f-732e17cdefa7)

### Pod를 지운 뒤 새 Pod가 태어난 get pods -w 화면 확인

![Pod 재생성 확인](https://github.com/user-attachments/assets/56eba00d-e736-48eb-8c3d-338b956865b8)

### 내 방명록이 쿠버네티스에서 뜬 브라우저 화면

![쿠버네티스 방명록 실행 화면](https://github.com/user-attachments/assets/7008fcb7-ba33-41b7-a36a-c3655d1f4c7e)

---

### "선언형"을 본인 언어로 한 줄(일상 속 예시 하나 포함, 선택 사항)

선언형은 목표 상태를 정의하는 것이다.

예를 들어 TV 리모콘의 경우, 버튼을 누르면 '전원을 켜라'라는 결과만 요청하고 내부에서의 작업은 우리가 알 필요 없다.
