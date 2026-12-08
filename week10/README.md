## 10주차 (Week 10)

---

### 오늘 배운 내용 (What I Learned)

- YAML

---

### 주요 단어 (Key Terms)

- **Deployment**: 앱을 어떤 모습으로 배치해 둘지 선언 (버전, 개수, 교체 방법 등)
- **ReplicaSet**: 똑같은 Pod 복제본 묶음의 개수를 유지하는 담당자
- **서비스 (Service)**: Pod 여러 개 앞에 선 하나의 대표 창구 (고정 주소)
- **replicas**: 3 (복제본 3개를 원함)
- **template**: 붕어빵 틀 (Pod 설계도)
- **Pod**: 틀에서 찍어낸 붕어빵
- **레이블 (label)**: IP, 이름을 몰라도 레이블만으로도 찾을 수 있음
- **셀렉터 (selector)**: 레이블로 골라내는 조건

---

### 주요 코드 (Key Code)

```yaml
apiVersion: apps/v1 # 1. API 버전
kind: Deployment # 2. 무엇을 할 것인가
metadata: # 3. 이름표
  name: guestbook
spec: # 4. 원하는 상태
  replicas: 2
  selector:
    matchLabels:
      app: guestbook # 내 Pod 찾기
  template: # Pod 설계도
    metadata:
      labels:
        app: guestbook
    spec:
      containers:
        - name: web
          image: ghcr.io/hikicrash/
            guestbook:v1
          ports:
            - containerPort: 5000
```

---

### Replicas를 5로 늘리고 kubectl get pods 결과 캡처

![kubectl get pods 결과](https://github.com/user-attachments/assets/f192dd64-ebba-46a7-a105-f09df3d2fb23)

---

### 서비스를 통과한 요청에서 서로 다른 Pod hostname 기록

![Pod hostname 결과 1](https://github.com/user-attachments/assets/87dc0f5b-ab21-46f8-b1a7-32518ea6fe95)

![Pod hostname 결과 2](https://github.com/user-attachments/assets/c797f6b2-6bf1-48a6-aee7-6f6f14f14a63)

---

### Pod 하나를 강제 삭제 (자동으로 되살아나는 것 확인)

![Pod 강제 삭제 결과](https://github.com/user-attachments/assets/1e2ea8ef-bd91-4714-99fa-bef95e72b64d)

---

### v1 → v2 롤링 업데이트 후 kubectl rollout history 결과 기록, 롤백 수행

![롤링 업데이트 및 롤백 결과](https://github.com/user-attachments/assets/758b2dae-6ab1-4832-beb4-bbad2f7ec3bb)
