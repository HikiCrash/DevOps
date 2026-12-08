## 11주차 (Week 11)

---

### 오늘 배운 내용 (What I Learned)

- 설정 분리
- 상태 점검
- 트러블슈팅 3단 루틴 (Troubleshooting 3-Step Routine)

---

### 주요 단어 (Key Terms)

- **ConfigMap**: config = 설정, map = 이름 → 값의 짝 목록 (파이썬의 딕셔너리와 유사)

- **Secret**: 비밀 / 비밀번호, 토큰, 키처럼 남이 보면 안 되는 값을 따로 담는 칸

- **무상태 (Stateless)**: 여러 Pod가 공유해야 하는 데이터나 영구 보관할 데티어는 Pod 내부에만 저장하지 않음, 여러 Pod로 복제해도 일관된 서비스를 제공하기 쉬움

---

### Secret을 base64 -d로 읽은 화면

![Secret을 base64 -d로 읽은 화면](https://github.com/user-attachments/assets/c287acef-0292-4841-84fb-43039a4e4245)

**왜 안전하지 않은가?**

Base64는 암호화가 아니라 인코딩이다. 그래서 Secret에 접근 권한이 있는 사용자에게 비밀번호가 그대로 노출 됨.

---

### ConfigMap만 변경하여 제목 또는 색이 바뀐 화면 캡처

![ConfigMap 변경 결과](https://github.com/user-attachments/assets/964546ba-c22a-4765-9c1f-516ab7bcec34)

---

### Readiness 실패 및 Liveness 실패 캡처

**Readiness 실패 (READY 0/1)**

![Readiness 실패](https://github.com/user-attachments/assets/6c13b714-f55e-49f5-9758-7dbd0f9adc8f)

**Liveness 실패 (RESTARTS 증가)**

![Liveness 실패](https://github.com/user-attachments/assets/f09a19d5-c295-4849-b150-b58a1e909644)

---

### 트러블슈팅 3단 루틴을 본인 언어로

트러블슈팅 3단 루틴은 문제가 발생했을 때 무작정 해결을 하는 것이 아니라, 원인을 단계적으로 찾아 해결하는 방법이다.

전체적인 흐름은 다음과 같다.

**증상 확인 → 원인 찾기 → 해결**
