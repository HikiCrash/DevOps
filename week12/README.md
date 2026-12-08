## 12주차 (Week 12)

---

### 오늘 배운 내용 (What I Learned)

- CI / CD

---

### 주요 단어 (Key Terms)

- **Integration (통합)**

  integrate: 여러 사람의 코드를 하나로 합치다

- **Continuous**

  계속, 자주: 조금씩 자주 합치고, 합칠 때마다 검사

- **Pipeline (파이프라인)**

  코드 → 검사 → 테스트 → 빌드 → 게시를 차례로 통과

- **Lint (린트)**

  C 언어 검사 프로그램 이름 / 실행 전 코드의 보풀(오류 가능성, 품질 문제)을 찾아내는 도구

- **Runner**

  워크플로를 실제로 실행하는 컴퓨터

- **Actions**

  깃허브에 들어 있는 자동화 기능

---

### 주요 코드 (Key Code)

#### GitHub Actions Workflow

```yaml
name: Build and Push Image

on:
  push: # main 브랜치와 paths 조건을 만족할 때 실행
    branches: [main]
    paths: # 앱이 바뀐 경우에만 실행
      - 'guestbook/**'
      - '.github/workflows/build.yml'
  pull_request:
    branches: [main] # PR 검사
  workflow_dispatch: # 수동 실행

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository_owner }}/guestbook

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    defaults:
      run:
        working-directory: guestbook # run 명령 실행 장소 - guestbook 디렉터리
    steps:
      - name: 소스 코드 가져오기
        uses: actions/checkout@v7
      - name: Python 준비
        uses: actions/setup-python@v7
        with:
          python-version: '3.12'
      - name: 코드 검사 (Lint) # 코드 검사부터 진행. 실패 시 빌드 단계로 넘어가지 않음
        run: |
          pip install ruff
          ruff check . --select=E9,F
      - name: 앱 동작 테스트
        env:
          REDIS_HOST: '' # 메모리 모드 테스트
        run: |
          python -m pip install -r requirements.txt
          python -m unittest discover -s tests -v
      - name: QEMU 준비
        uses: docker/setup-qemu-action@v4
      - name: Buildx 준비
        uses: docker/setup-buildx-action@v4
      - name: ghcr.io 로그인
        if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'
        uses: docker/login-action@v4
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: 이미지 태그 결정
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=,format=short
            type=raw,value=latest,enable={{is_default_branch}}
      - name: 빌드 & 푸시
        uses: docker/build-push-action@v7
        with:
          context: ./guestbook # 저장소 루트가 아닌, '앱 폴더'를 빌드 재료로 사용
          push: ${{ github.event_name != 'pull_request' && github.ref == 'refs/heads/main' }}
          tags: ${{ steps.meta.outputs.tags }}
          platforms: linux/amd64,linux/arm64
```

---

### 보호 규칙을 건 뒤 제출 방법

```bash
git switch main && git pull --ff-only
git switch -c week12-report
mkdir -p week12 && nano week12/README.md
git add week12 && git commit -m "week12: 깃허브 액션"
git push -u origin week12-report
gh pr create --fill && gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
git tag week12 && git push origin week12
```

---

### main 브랜치 보호 규칙

main에 직접 푸시하는 것을 차단

- 브랜치 → PR → 머지

---

### [중요] 태그

- 머지가 끝난 main에 달기
- 스쿼시 머지는 커밋을 새로 만들기 때문
