# Kustomize 이해하기 — `kubectl kustomize overlays/prod` 는 무엇을 하나

이 저장소(`todo-lab-config_kustomize`)의 `base/` + `overlays/` 구조를 예로, Kustomize 의 개념과 `kubectl kustomize overlays/prod` 가 내부에서 하는 일, 최종 결과물을 정리합니다.

---

## 1. Kustomize 란

**템플릿 없이 YAML 을 "덮어써서" 환경별 매니페스트를 만드는 도구**입니다.

| 구분 | Helm | Kustomize |
|---|---|---|
| 방식 | 템플릿(`{{ .Values.x }}`) + values 치환 | 순수 YAML 을 base 로 두고 **patch · 변환기**를 겹침 |
| 원본 YAML | 템플릿이라 그대로는 유효한 YAML 이 아님 | **항상 유효한 Kubernetes YAML** |
| 학습 비용 | 템플릿 문법 필요 | `kustomization.yaml` 선언만 |
| 적합한 경우 | 외부에 배포하는 패키지 · 복잡한 조건 | 자기 팀 앱의 환경별(dev/stg/prod) 차이 관리 |

핵심 개념:

| 개념 | 설명 | 이 저장소에서 |
|---|---|---|
| **base** | 환경과 무관한 공통 매니페스트 | `base/` (Deployment · Service) |
| **overlay** | base 를 가져와 환경별 차이만 덮어쓰는 층 | `overlays/dev` · `stg` · `prod` |
| **kustomization.yaml** | "무엇을 가져오고 어떻게 바꿀지" 선언 (이 파일이 있는 폴더가 Kustomize 의 한 단위) | 각 폴더에 1개씩 |
| **resources** | 가져올 YAML 파일 또는 **다른 kustomization 폴더** | `../../base` |
| **transformer** | 리소스 전체에 일괄 적용되는 변환 (`namespace` · `labels` · `images` · `namePrefix` 등) | `namespace` · `labels` · `images` |
| **patches** | 특정 리소스의 특정 필드만 수정 (Strategic Merge / JSON 6902) | prod 의 `patches` |

> 설치: **kubectl 에 내장**되어 있어 `kubectl kustomize` / `kubectl apply -k` 로 쓸 수 있고, 독립 실행 파일 `kustomize build` 도 있습니다. 둘은 같은 역할이지만 내장 버전은 kustomize 보다 늦게 갱신될 수 있습니다 (CI 는 `kustomize` v5.8.3 사용).

---

## 2. 명령 한 줄의 의미

```bash
kubectl kustomize overlays/prod
```

- **렌더링만** 합니다. 클러스터에 접속하지도, 아무것도 적용하지도 않습니다. 결과 YAML 을 **표준 출력**에 찍을 뿐입니다 (`kustomize build overlays/prod` 와 동일).
- 클러스터에 실제로 적용하려면 `kubectl apply -k overlays/prod` (= 렌더링 후 apply). 이 저장소는 직접 apply 하지 않고 **Argo CD 가 같은 렌더링을 대신 수행**합니다 (`overlays/prod` 에 `kustomization.yaml` 이 있으면 자동으로 kustomize 로 판단).
- 저장 · 비교용: `kubectl kustomize overlays/prod > /tmp/prod.yaml`, `kubectl diff -k overlays/prod` (클러스터와 비교).

### 2-1. `kubectl kustomize` 와 `kubectl apply -k` 의 차이

```
kubectl kustomize overlays/prod      = 로컬 렌더링 → 화면 출력       (끝)
kubectl apply -k overlays/prod       = 로컬 렌더링 → API 서버로 전송
                                     ≈ kubectl kustomize overlays/prod | kubectl apply -f -
```

두 명령은 **렌더링 단계가 완전히 같고**, 렌더링 후에 무엇을 하느냐만 다릅니다.

```
                       ┌─ kubectl kustomize ──▶ stdout 에 YAML 출력 (끝, 클러스터 무관)
overlays/prod ─렌더링──┤
 (로컬 PC, kubectl)    └─ kubectl apply -k ───▶ kube-apiserver 로 전송 ──▶ 클러스터에 생성 · 수정
```

| 구분 | `kubectl kustomize overlays/prod` | `kubectl apply -k overlays/prod` |
|---|---|---|
| 렌더링 위치 | 로컬 (kubectl 내장 kustomize) | 로컬 (동일) |
| 클러스터 접속 | **안 함** (kubeconfig 없어도 동작) | **함** (현재 context 의 클러스터) |
| 클러스터 변경 | 없음 | 있음 (없으면 create, 있으면 patch) |
| 출력 | 렌더링된 YAML | `service/todo-app created` · `deployment.apps/todo-app configured` 등 결과 메시지 |
| 용도 | 미리보기 · 파일 저장 · CI 검증 | 직접 배포 (실습 · 긴급 수단) |

`-k` 는 "`-f` 대신 **kustomization 디렉터리**를 입력으로 받는다" 는 뜻이며, 같은 명령에 `-f` 와 함께 쓸 수 없습니다. `kubectl diff -k`, `kubectl delete -k`, `kubectl get -k` 도 같은 방식입니다.

**apply 시 알아둘 점**

- **렌더링은 클라이언트(내 PC)에서** 일어나고, API 서버는 이미 완성된 YAML 만 받습니다. 서버는 kustomize 의 존재를 모릅니다.
- 기본은 client-side apply 라 각 리소스에 `kubectl.kubernetes.io/last-applied-configuration` 어노테이션이 붙습니다. `--server-side` 를 쓰면 서버 측 apply 로 동작합니다.
- **Namespace 리소스는 렌더링 결과에 없습니다.** `namespace: todo-prod` 는 각 리소스의 값만 채울 뿐 네임스페이스를 만들지 않으므로, `todo-prod` 가 없으면 `namespaces "todo-prod" not found` 로 실패합니다. Argo CD 는 `CreateNamespace=true` 옵션이 대신 만들어 줍니다. 수동 적용이라면 먼저 `kubectl create namespace todo-prod`.
- 적용 전 점검: `kubectl apply -k overlays/prod --dry-run=client -o yaml` (로컬 확인), `--dry-run=server` (서버 검증까지), `kubectl diff -k overlays/prod` (현재 상태와 차이).

**이 저장소(GitOps)에서는 `apply -k` 를 쓰지 않습니다**

| | 직접 `kubectl apply -k` | Argo CD |
|---|---|---|
| 주체 | 사람의 PC (kubeconfig 필요) | 클러스터 안의 repo-server · application-controller |
| 입력 | 로컬 작업 폴더 (커밋 안 한 변경도 반영됨) | Git `main` 에 **머지된** 커밋만 |
| 감사 기록 | 없음 | Git 이력 = 배포 이력 |
| 추적 | `last-applied` 어노테이션 | Argo CD 가 `argocd.argoproj.io/tracking-id` 로 리소스 소유 표시 |

- Argo CD 도 내부에서 **같은 kustomize 렌더링**(`kustomize build`)을 수행하지만, 적용은 `kubectl apply -k` 가 아니라 자기 방식으로 합니다.
- dev · stg 에 손으로 `apply -k` 하면 Git 과 달라지는 순간 `selfHeal` 이 되돌립니다. prod 는 자동 복구는 없지만 **OutOfSync** 로 표시되고 Git 에 없는 변경은 다음 Sync 때 덮어써집니다. 변경은 항상 PR 로 합니다.

---

## 3. 내부 동작 단계

```
overlays/prod/kustomization.yaml 읽기
        │
        ▼
① resources: ../../base  →  base/kustomization.yaml 을 재귀적으로 로드
        │                    └ deployment.yaml · service.yaml 파싱
        ▼
② 메모리상 리소스 맵 구성  (Service, Deployment 2개)
        │
        ▼
③ overlay 의 변환 적용
     ├ namespace  : 모든 리소스에 namespace: todo-prod
     ├ labels     : app.kubernetes.io/environment: prod 추가 (selector 제외)
     ├ images     : image 의 태그를 newTag 로 교체
     └ patches    : Service type → LoadBalancer, Deployment memory limit → 512Mi
        │
        ▼
④ 정렬 · 직렬화  →  YAML 문서들을 `---` 로 이어 stdout 출력
```

### ① base 로딩

`overlays/prod/kustomization.yaml` 의 `resources: [../../base]` 를 만나면 `base/kustomization.yaml` 을 먼저 읽고, 거기 나열된 `deployment.yaml` · `service.yaml` 을 리소스로 올립니다. base 는 다른 base 를 또 가져올 수 있어 재귀적으로 풀립니다.

### ② 리소스 맵

리소스는 `group / version / kind / namespace / name` 으로 식별됩니다. 이후 변환 · 패치는 이 식별자로 대상을 찾습니다 (`patches[].target` 이 `kind: Service, name: todo-app` 으로 지정하는 이유).

### ③ 변환 적용 — 이 저장소의 prod

| 선언 | 하는 일 | 결과 |
|---|---|---|
| `namespace: todo-prod` | 모든 리소스의 `metadata.namespace` 설정 | 두 리소스에 `namespace: todo-prod` |
| `labels: pairs: environment: prod`, `includeSelectors: false` | `metadata.labels` 에 라벨 추가. **selector · 파드 템플릿 라벨에는 넣지 않음** | Service · Deployment 의 메타데이터에만 `app.kubernetes.io/environment: prod` |
| `images: name: …/todo-lab, newTag: 8c4095e…` | 모든 컨테이너 `image:` 중 이름이 일치하는 것의 태그를 교체 | `…/todo-lab:main` → `…/todo-lab:8c4095e3f08b…` |
| patch 1 (JSON 6902) | `Service/todo-app` 의 `/spec/type` 을 `LoadBalancer` 로 | `ClusterIP` → `LoadBalancer` |
| patch 2 (JSON 6902) | `Deployment/todo-app` 의 `.../containers/0/resources/limits/memory` 를 `512Mi` 로 | `256Mi` → `512Mi` |

> `labels` 의 기본값은 `includeSelectors: false` · `includeTemplates: false` 입니다. 그래서 환경 라벨은 **파드 템플릿에도 들어가지 않습니다** (아래 결과에서 확인). 파드에도 붙이려면 `includeTemplates: true` 를 추가합니다.
>
> 이 저장소는 `includeSelectors: false` 를 명시해 Deployment `selector` 가 바뀌지 않게 합니다. selector 는 생성 후 변경할 수 없어서, 바뀌면 Sync 가 실패하기 때문입니다.

### ④ 출력

- 리소스 순서는 kustomize 의 내부 정렬 규칙(Namespace → … → Service → Deployment → …)을 따라서, 파일에 쓴 순서(deployment → service)와 **다르게** Service 가 먼저 나옵니다.
- 각 리소스의 **키는 알파벳 순**으로 재정렬되고, 원본의 **주석은 모두 사라집니다**. (원본 `replicas: 1  # SQLite…` 주석 등)
- 렌더링 결과는 임시이며 어떤 파일도 수정되지 않습니다.

---

## 4. 최종 결과물 (`kubectl kustomize overlays/prod`)

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/environment: prod        # ← overlay labels
    app.kubernetes.io/name: todo-app
  name: todo-app
  namespace: todo-prod                          # ← overlay namespace
spec:
  ports:
  - name: http
    port: 80
    targetPort: http
  selector:
    app.kubernetes.io/name: todo-app            # ← selector 에는 environment 라벨 없음
  type: LoadBalancer                            # ← patch 1 (base: ClusterIP)
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/environment: prod
    app.kubernetes.io/name: todo-app
  name: todo-app
  namespace: todo-prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: todo-app
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app.kubernetes.io/name: todo-app        # ← 파드 템플릿에는 environment 라벨 없음
    spec:
      containers:
      - env:
        - name: SQLITE_DB_LOCATION
          value: /data/todo.db
        - name: AI_CLASSIFY_ENABLED
          value: "false"
        image: ghcr.io/cstpeace0191/todo-lab:8c4095e3f08b7ebb0e39ab75675a0740bc0c0a42   # ← images.newTag
        livenessProbe:
          httpGet:
            path: /api/greeting
            port: http
          initialDelaySeconds: 10
          periodSeconds: 10
        name: app
        ports:
        - containerPort: 3000
          name: http
        readinessProbe:
          httpGet:
            path: /api/greeting
            port: http
          periodSeconds: 5
        resources:
          limits:
            memory: 512Mi                       # ← patch 2 (base: 256Mi)
          requests:
            cpu: 50m
            memory: 128Mi
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true
        volumeMounts:
        - mountPath: /data
          name: data
        - mountPath: /tmp
          name: tmp
      securityContext:
        fsGroup: 10001
        runAsGroup: 10001
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile:
          type: RuntimeDefault
      volumes:
      - emptyDir: {}
        name: data
      - emptyDir: {}
        name: tmp
```

### base 대비 바뀐 곳 (전부 5군데)

| # | 위치 | base | prod 결과 | 원인 |
|---|---|---|---|---|
| 1 | 두 리소스 `metadata.namespace` | (없음) | `todo-prod` | `namespace` |
| 2 | 두 리소스 `metadata.labels` | `name` 만 | + `environment: prod` | `labels` |
| 3 | Deployment `image` 태그 | `:main` | `:8c4095e3…` | `images.newTag` |
| 4 | Service `spec.type` | `ClusterIP` | `LoadBalancer` | patch 1 |
| 5 | Deployment `limits.memory` | `256Mi` | `512Mi` | patch 2 |

그 외 (replicas · probe · securityContext · volume 등)는 **base 와 완전히 같습니다.** 환경별 차이를 한눈에 보려면:

```bash
diff <(kubectl kustomize overlays/dev) <(kubectl kustomize overlays/prod)
```

---

## 5. 이 결과가 쓰이는 곳

| 단계 | 어떻게 쓰이나 |
|---|---|
| **CI 검증** (`validate.yml`) | `kustomize build overlays/<env> > rendered.yaml` → kubeconform · kube-linter 가 이 YAML 을 검사 |
| **Argo CD** | `overlays/prod` 를 Git 에서 clone → 위 렌더링을 수행 → 결과와 클러스터 현재 상태를 비교 → 다르면 **OutOfSync** (prod 는 사람이 Sync 해야 적용) |
| **수동 확인** | `kubectl kustomize overlays/prod` 로 PR 머지 전에 어떤 YAML 이 나올지 미리 확인 |

즉 Git 에 저장된 것은 "base + 변경 선언"이고, 클러스터에 들어가는 **완성된 YAML 은 렌더링 시점에 만들어지는 파생물**입니다. 그래서 승격 PR 의 diff 가 `newTag` 한 줄이어도, 실제 반영되는 변경 내용은 위 전체 결과를 기준으로 판단됩니다.

---

## 6. 자주 겪는 문제

| 증상 | 원인 · 해결 |
|---|---|
| `images` 가 안 바뀜 | `images[].name` 이 base 의 `image:` 에서 태그를 뗀 값과 **글자 하나까지** 같아야 함 |
| `patch` 에서 `add operation does not apply` / `replace` 실패 | `replace` 는 경로가 이미 존재해야 함. 경로 오타나 `containers/0` 순서 확인 |
| `no matches for Id Service.v1.[noGrp]/todo-app.[noNs]` | patch `target` 의 kind · name 이 base 와 다름 |
| Sync 시 `selector` immutable 오류 | selector 에 라벨이 추가된 경우. `labels` 에 `includeSelectors: false` 유지 |
| 출력에 주석이 없음 | 정상. kustomize 는 주석을 보존하지 않음 |
| `kubectl kustomize` 와 `kustomize build` 결과가 미세하게 다름 | 내장 kustomize 버전 차이. `kustomize version` / `kubectl version` 확인 |

---

## 7. 빠른 참고

```bash
kubectl kustomize overlays/prod             # 렌더링 결과 출력 (적용 X)
kubectl kustomize overlays/prod | kubectl apply -f -   # 적용 (= kubectl apply -k overlays/prod)
kubectl diff -k overlays/prod               # 클러스터와의 차이
kubectl kustomize base                      # base 단독 렌더링 (네임스페이스 · 태그 미정)
kustomize edit set image ghcr.io/cstpeace0191/todo-lab=ghcr.io/cstpeace0191/todo-lab:<SHA>   # newTag 수정 (이 저장소는 yq 사용)
```

---

## 8. dev · stg · prod 모두 수동 Sync 로 통일하기

처음 구성은 dev · stg 가 **자동 Sync**, prod 가 **수동 Sync** 였습니다 (지금 저장소 파일은 9 · 10절에 따라 dev 만 자동). 세 환경 모두 사람이 반영 시점을 정하도록 바꾸면 아래와 같이 동작합니다.

| 환경 | 기본 | 수동 통일 후 |
|---|---|---|
| todo-dev | 자동 (`prune` · `selfHeal`) | **수동** |
| todo-stg | 자동 (`prune` · `selfHeal`) | **수동** |
| todo-prod | 수동 | 수동 (변경 없음) |

### 8-1. 왜 ApplicationSet 을 고치나

`todo-dev` 등은 **ApplicationSet `todo-kustomize` 가 만든** Application 입니다. UI 나 `argocd app set --sync-policy none` 으로 Application 을 직접 고쳐도 ApplicationSet 컨트롤러가 곧 원래 설정으로 되돌립니다. 그래서 원본인 ApplicationSet 의 `elements[].auto` 를 바꿉니다.

```yaml
# argocd/applicationset.yaml
generators:
  - list:
      elements:
        - env: dev
          auto: true      # ← false 로
        - env: stg
          auto: true      # ← false 로
        - env: prod
          auto: false
```

`templatePatch` 가 `{{- if .auto }}` 일 때만 `syncPolicy.automated` 를 붙이므로, `auto: false` 면 `automated` 가 빠져 수동 Sync 가 됩니다.

### 8-2. 클러스터에 적용 (임시 patch)

```bash
# elements 순서: 0 = dev, 1 = stg, 2 = prod
kubectl -n argocd patch applicationset todo-kustomize --type=json \
  -p '[{"op":"replace","path":"/spec/generators/0/list/elements/0/auto","value":false}]'
kubectl -n argocd patch applicationset todo-kustomize --type=json \
  -p '[{"op":"replace","path":"/spec/generators/0/list/elements/1/auto","value":false}]'
```

명령은 **한 줄씩** 실행합니다 (두 명령을 한 줄에 이어 붙이면 `patch` · `applicationset` 이 리소스 이름으로 해석되어 NotFound 가 납니다).

### 8-3. 확인

```bash
kubectl -n argocd get applicationset todo-kustomize -o jsonpath='{.spec.generators[0].list.elements}{"\n"}'
# [{"auto":false,"env":"dev"},{"auto":false,"env":"stg"},{"auto":false,"env":"prod"}]

kubectl -n argocd get app todo-kustomize-dev -o jsonpath='{.spec.syncPolicy.automated}{"\n"}'   # 빈 값이면 수동
argocd app list                                                                     # SYNC POLICY 열이 Manual
```

### 8-4. 수동 Sync 후 달라지는 동작

| 항목 | 자동 Sync (기존) | 수동 Sync |
|---|---|---|
| 승격 PR 머지 후 | 몇 분 안에 자동 반영 | **OutOfSync 로 대기** → 사람이 Sync |
| `prune` | Git 에서 지운 리소스를 자동 삭제 | 자동 삭제 없음 (Sync 시 옵션으로 선택) |
| `selfHeal` | `kubectl edit` · `kubectl delete` 를 Git 상태로 되돌림 | **되돌리지 않음** — 리소스를 지우면 Missing 으로 남음 |
| Git 과 클러스터 차이 | 자동 해소 | **OutOfSync** 로 표시만 됨 |
| 롤백 | `git revert` → 자동 반영 | `git revert` → 사람이 Sync (UI 의 History and Rollback 도 사용 가능) |

반영하려면:

```bash
argocd app sync todo-kustomize-dev                         # 반영
argocd app wait todo-kustomize-dev --health --timeout 300  # Healthy 가 될 때까지 대기
argocd app get todo-kustomize-dev --refresh                # 머지 직후 Git 변경 즉시 감지
```

UI 에서는 앱 화면의 **SYNC → SYNCHRONIZE** 를 누릅니다. `prune` 이 필요하면 `argocd app sync todo-kustomize-dev --prune`.

> **Health 판정은 그대로입니다.** 수동 Sync 는 "언제 적용하나" 를 사람이 정할 뿐, Argo CD 가 Deployment 의 readiness probe 결과로 Healthy / Degraded 를 계속 판정하는 것은 바뀌지 않습니다. 판정 자체를 끄려면 `argocd.argoproj.io/ignore-healthcheck: "true"` 어노테이션이나 `argocd-cm` 의 `resource.customizations.health.*` 를 쓰지만, 권장하지 않습니다.

### 8-5. 영구 반영과 되돌리기

- `kubectl patch` 는 **클러스터에만** 적용되는 임시 조치입니다. `kubectl apply -f argocd/applicationset.yaml` 을 다시 실행하거나 `todo-root`(App of Apps)가 `selfHeal` 로 동기화하면 Git 값(`auto: true`)으로 돌아갑니다. 지속하려면 `argocd/applicationset.yaml` 의 `auto` 를 고쳐 PR 로 머지합니다.
- **자동 Sync 로 복귀**:
  ```bash
  kubectl -n argocd patch applicationset todo-kustomize --type=json \
    -p '[{"op":"replace","path":"/spec/generators/0/list/elements/0/auto","value":true}]'
  kubectl -n argocd patch applicationset todo-kustomize --type=json \
    -p '[{"op":"replace","path":"/spec/generators/0/list/elements/1/auto","value":true}]'
  ```
  켜는 순간 `selfHeal` 이 Git 상태와 다른 부분(예: 삭제된 리소스)을 복원합니다.
- 수동 Sync 상태에서 직접 `kubectl delete` 한 리소스는 자동으로 돌아오지 않습니다. 복구는 `argocd app sync <앱>` 입니다.


---

## 9. 승격(Sync)할 때마다 이전 단계 앱을 정지 · 삭제하기

새 환경을 **Sync 하고 정상(Healthy)이 되면**, 그보다 앞선 단계 앱을 모두 Argo CD 에서 지우고 리소스(Deployment · Service)까지 삭제합니다. 트리거는 **Sync 성공**이라서 UI(SYNC 버튼) · CLI(`argocd app sync`) · 승격 PR 어느 경로든 같습니다.

### 9-1. 동작 규칙

| Sync 하는 앱 | 성공(Healthy) 후 삭제되는 앱 |
|---|---|
| `todo-dev` | 없음 |
| `todo-stg` | **`todo-dev`** |
| `todo-prod` | **`todo-dev`, `todo-stg`** (살아 있는 것만) |

- 이미 없는 앱은 건너뜁니다. (예: dev 가 이미 지워진 뒤 prod 를 Sync 하면 stg 만 삭제)
- **새 환경이 Healthy 가 된 뒤에만** 지우므로, prod 는 정상 배포가 확인되기 전에 stg 가 사라지는 공백이 없습니다. Sync 가 실패하면 Hook 이 실행되지 않아 이전 앱이 그대로 남습니다.

### 9-2. 구조 — Argo CD PostSync Hook

```
todo-stg(또는 prod) Sync ─▶ 리소스 적용 ─▶ Healthy ─▶ PostSync Hook(Job) 실행
                                                       │
         Job: ① 이전 앱 Application 에 finalizer 보장
              ② 클러스터 ApplicationSet `todo-kustomize` 의 elements 에서 해당 env 항목 제거
                                                       │
         ApplicationSet 컨트롤러 ─▶ Application 삭제 ─▶ finalizer 가 Deployment · Service 까지 삭제
```

**왜 Application 을 직접 지우지 않고 `elements` 를 고치나** — Application 만 지우면 ApplicationSet 이 `elements` 에 남은 항목으로 **곧바로 다시 만듭니다.** 항목 자체를 제거해야 삭제가 유지됩니다.

### 9-3. 추가 · 변경한 파일

| 파일 | 내용 |
|---|---|
| `hooks/cleanup-previous/job.yaml` | `argocd.argoproj.io/hook: PostSync` Job. `alpine/k8s` 이미지의 `kubectl` 로 위 ①②를 수행. 성공하면 Job 삭제(`HookSucceeded`) |
| `hooks/cleanup-previous/serviceaccount.yaml` | Job 용 ServiceAccount `env-cleanup` |
| `hooks/cleanup-previous/kustomization.yaml` | 위 두 파일을 묶는 공통 컴포넌트 |
| `overlays/stg/kustomization.yaml` | 공통 컴포넌트를 가져오고 `REMOVE_ENVS=dev` 로 지정 |
| `overlays/prod/kustomization.yaml` | 공통 컴포넌트를 가져오고 `REMOVE_ENVS="dev stg"` 로 지정 |
| `overlays/dev/` | 변경 없음 (지울 이전 단계가 없음) |
| `argocd/env-cleanup-rbac.yaml` | argocd 네임스페이스의 Role · RoleBinding (아래 9-4) |
| `argocd/project.yaml` | `namespaceResourceWhitelist` 에 `ServiceAccount` · `batch/Job` 추가 |
| `argocd/applicationset.yaml` | template 에 `resources-finalizer.argocd.argoproj.io` 추가 (Application 삭제 시 리소스도 삭제), 안내 주석 |

overlay 의 환경별 차이는 patch 한 개입니다.

```yaml
# overlays/prod/kustomization.yaml
resources:
  - ../../base
  - ../../hooks/cleanup-previous
patches:
  - target: { kind: Job, name: cleanup-previous-envs }
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/env/0/value   # REMOVE_ENVS
        value: dev stg
```

Job 안의 핵심 로직(요약):

```sh
for E in $REMOVE_ENVS; do
  kubectl -n argocd patch application "$APP_PREFIX-$E" --type=merge -p '{"metadata":{"finalizers":["resources-finalizer.argocd.argoproj.io"]}}'
  IDX=$(kubectl -n argocd get applicationset todo-kustomize -o jsonpath='{range .spec.generators[0].list.elements[*]}{.env}{"\n"}{end}' | grep -nx "$E" | cut -d: -f1)
  [ -z "$IDX" ] && continue                                   # 이미 없으면 건너뜀
  kubectl -n argocd patch applicationset todo-kustomize --type=json -p "[{\"op\":\"remove\",\"path\":\"/spec/generators/0/list/elements/$((IDX-1))\"}]"
done
```

`elements` 의 위치를 이름으로 찾아 제거하므로 순서가 바뀌어도 안전합니다.

### 9-4. 권한 (보안상 알아둘 점)

Job 은 argocd 네임스페이스의 리소스를 고쳐야 해서 권한이 필요합니다. **최소 범위로만** 부여했습니다.

| 권한 | 대상 | 동사 |
|---|---|---|
| `applicationsets` | `todo-kustomize` 하나 (`resourceNames`) | `get`, `patch` |
| `applications` | `todo-kustomize-dev`, `todo-kustomize-stg` 두 개만 | `get`, `patch` |

- 이 권한은 ServiceAccount `env-cleanup` (todo-stg · todo-prod 네임스페이스)에만 바인딩됩니다.
- AppProject 의 destination 이 `todo-*` 로 제한돼 있어 argocd 네임스페이스 리소스는 앱 매니페스트에 넣을 수 없습니다. 그래서 Role · RoleBinding 은 `argocd/` 폴더에서 관리합니다.
- **그래도 `overlays/stg` · `prod` 를 수정할 수 있는 사람은 Job 을 통해 ApplicationSet 을 patch 할 수 있습니다.** 이 두 폴더의 변경은 PR 리뷰 · 승인 대상으로 취급하세요. (prod 는 삭제 대상이 아니라서 Application `todo-kustomize-prod` 에는 권한이 없습니다.)

### 9-5. 적용 순서 (순서가 중요합니다)

`argocd/` 의 설정이 **먼저** 클러스터에 있어야 합니다. 먼저 올리지 않으면 Job · ServiceAccount 가 AppProject 화이트리스트에 막혀 **todo-stg · todo-prod Sync 가 실패**합니다.

```bash
# 1. Argo CD 쪽 설정 먼저 (todo-lab-config_kustomize 폴더에서)
kubectl apply -f argocd/env-cleanup-rbac.yaml -f argocd/project.yaml -f argocd/applicationset.yaml

# 2. Config 저장소에 hooks/ · overlays/ · argocd/ 변경을 커밋 · push (PR 머지)
# 3. 이후 todo-stg · todo-prod 를 Sync
```

- 1번의 `applicationset.yaml` apply 는 8절에서 patch 한 `auto: false` 를 파일 값(`dev`/`stg` = `true`)으로 덮어씁니다. 수동 Sync 를 유지하려면 파일의 `auto` 도 `false` 로 고치고 apply 하세요.
- 승격 PR 을 자동 머지하는 워크플로(`todo-lab9`)는 9절 이전과 같습니다. 이 방식은 **App 저장소 워크플로를 바꾸지 않습니다.**

확인:

```bash
kubectl -n todo-stg get job,sa            # Sync 직후 Job 이 보이다가 성공하면 삭제됨
kubectl -n argocd get applicationset todo-kustomize -o jsonpath='{.spec.generators[0].list.elements}{"\n"}'
kubectl -n argocd get applications        # 이전 단계 앱이 사라졌는지
```

### 9-6. 주의할 점

| 항목 | 내용 |
|---|---|
| **todo-root(App of Apps) 와 함께 쓰지 마세요** | `todo-root` 의 `selfHeal` 은 Git 의 `elements`(세 항목)로 즉시 되돌려 Hook 이 지운 앱이 **다시 생성**됩니다. 이 구성은 `kubectl apply` 로 직접 관리하는 경우에 맞습니다. |
| **삭제한 앱을 되살리기** | 삭제된 항목은 클러스터에서만 빠진 것이고 Git 에는 남아 있습니다. `kubectl apply -f argocd/applicationset.yaml` 로 복원한 뒤 해당 앱을 Sync 하세요. 새 dev 를 띄울 때도 같습니다. |
| **Git 과 클러스터가 달라짐** | 클러스터의 ApplicationSet 이 Git 파일과 다른 상태가 정상입니다. 같은 파일을 다시 apply 하면 삭제된 앱이 되살아납니다. |
| **자동 Sync 앱에서의 동작** | stg 가 자동 Sync 라면 머지 직후 Sync → Hook 도 자동으로 실행되어 dev 가 곧바로 삭제됩니다. 수동 Sync(8절)라면 사람이 SYNC 를 눌러 Healthy 가 된 시점에 삭제됩니다. |
| **데이터 유실** | 볼륨이 `emptyDir`(SQLite) 라서 삭제된 앱의 데이터는 복구되지 않습니다. |
| **네임스페이스는 남음** | 앱을 지워도 `todo-dev` 등 Namespace 는 빈 채로 남습니다. 필요하면 `kubectl delete ns todo-dev`. |
| **Hook 실패 시** | Sync 자체는 성공으로 남지만 `PostSync` 가 실패하면 앱이 Degraded 로 보일 수 있습니다. `kubectl -n todo-stg logs job/cleanup-previous-envs` 로 원인을 봅니다. 이미지 pull · RBAC 가 흔한 원인입니다. |
| **롤백** | `git revert` 후 Sync 하면 이전 환경 설정으로 돌아가지만, **이미 삭제된 이전 단계 앱은 자동 복원되지 않습니다** (위 "되살리기" 필요). |

### 9-7. 원래 방식(모든 환경 유지)으로 되돌리기

- `overlays/stg` · `prod` 의 `../../hooks/cleanup-previous` 와 Job patch 를 제거합니다.
- `argocd/applicationset.yaml` 을 다시 apply 해 세 항목을 복원합니다.
- (선택) `argocd/env-cleanup-rbac.yaml` 을 `kubectl delete -f` 하고 `project.yaml` 의 `ServiceAccount` · `Job` 화이트리스트를 제거합니다.
- `finalizers` 는 남겨 두면 앱을 지울 때 리소스까지 삭제되므로, 이전처럼 "앱만 등록 해제" 를 원하면 함께 제거합니다.

### 9-8. UI 의 Delete 를 눌러도 앱이 사라지지 않는 이유와 삭제 방법

**증상** — Argo CD UI 에서 `todo-dev` 등을 Delete 해도 잠시 뒤 같은 앱이 다시 나타납니다.

**원인** — 이 앱들은 ApplicationSet `todo-kustomize` 가 관리합니다. ApplicationSet 은 "`elements` 목록 = 있어야 할 앱" 규칙으로 동작하므로, 목록에 항목이 남아 있으면 앱을 지워도 **몇 초 안에 다시 만듭니다.** (컨트롤러 로그에 `created Application` 이 Delete 때마다 찍힘) 9-2절의 Hook 은 **Sync 성공 시에만** 항목을 제거하고, UI Delete 는 감지하지 않습니다.

| 방법 | 결과 |
|---|---|
| UI · CLI 의 Delete (`argocd app delete`) | 앱이 지워졌다가 **ApplicationSet 이 다시 생성** (리소스도 새로 배포 대상이 됨) |
| **ApplicationSet 의 `elements` 에서 항목 제거** | 앱이 삭제되고 **되살아나지 않음** (finalizer 로 Deployment · Service 도 삭제) |

**삭제 방법 (환경 이름만 바꿔서 한 번에 한 환경씩)**

```bash
E=dev        # dev | stg | prod
IDX=$(kubectl -n argocd get applicationset todo-kustomize \
        -o jsonpath='{range .spec.generators[0].list.elements[*]}{.env}{"\n"}{end}' | grep -nx "$E" | cut -d: -f1)
[ -n "$IDX" ] && kubectl -n argocd patch applicationset todo-kustomize --type=json \
  -p "[{\"op\":\"remove\",\"path\":\"/spec/generators/0/list/elements/$((IDX-1))\"}]"
```

- 이름으로 위치를 찾으므로 `elements` 순서가 바뀌어도 안전합니다. (이미 없으면 아무것도 하지 않음)
- 확인: `kubectl -n argocd get applications` 에서 해당 앱이 사라지고, `kubectl get deploy,svc -n todo-<env>` 가 비어 있어야 합니다.
- 네임스페이스 `todo-<env>` 는 빈 채로 남습니다. 필요하면 `kubectl delete ns todo-<env>`.

**다시 띄우기** — 삭제한 항목은 클러스터에서만 빠진 것이고 Git 에는 남아 있으므로, `kubectl apply -f argocd/applicationset.yaml` 로 복원한 뒤 UI 에서 해당 앱을 SYNC 합니다.

**UI 에서 Delete 가 쓸모 있는 경우** — 앱을 지우면 ApplicationSet 이 **새로 만들기** 때문에, 상태가 꼬인 앱을 초기화하는 용도로는 쓸 수 있습니다. (finalizer 가 있어 배포된 리소스도 함께 지워지고, 새 앱은 수동 Sync 이므로 SYNC 를 눌러야 다시 배포됩니다.)

> 이 구성에서는 "이전 단계 앱 삭제" 는 **Sync 성공 후 Hook(자동)** 또는 **위 명령(수동)** 으로 합니다. UI 의 Delete 로 영구 삭제하려면 ApplicationSet 을 쓰지 않고 앱을 독립 Application 으로 분리해야 하는데, 그러면 Hook 으로 이전 앱을 정리할 수 없게 됩니다.


---

## 10. Config 저장소 선택(`CONFIG_REPO`)에 따른 앱 자동 전환

`todo-lab9` 워크플로의 `env.CONFIG_REPO` 를 바꿔 push 하면, Argo CD 가 이를 읽어 **비활성 저장소의 앱은 삭제하고 활성 저장소의 앱을 기동**합니다 (전체 설명 · 구조 · 설치 순서: `todo-lab9/ArgoCD-workflow.md` 6절).

| 이 저장소가 | 클러스터 상태 |
|---|---|
| **활성** (`CONFIG_REPO: cstpeace0191/todo-lab-config_kustomize`) | ApplicationSet `todo-kustomize` → Application `todo-kustomize-dev`(자동 Sync) · `todo-kustomize-stg` · `todo-kustomize-prod`(수동 Sync) |
| **비활성** (`…_helm` 가 활성) | `todo-kustomize` ApplicationSet 과 `todo-kustomize-*` 앱이 삭제됨 (리소스 포함) |

**이 저장소에서 바뀐 것**

| 파일 | 내용 |
|---|---|
| `argocd/applicationset.yaml` | ApplicationSet `todo` → **`todo-kustomize`**, Application `todo-{{.env}}` → **`todo-kustomize-{{.env}}`**, 라벨 `config: kustomize`, `auto` 는 **dev 만 true** (stg 가 자동이면 Sync 즉시 Hook 이 dev 를 삭제) |
| `argocd/project.yaml` | `sourceRepos` 에 helm · kustomize 두 저장소 모두 허용 (전환 중 이전 저장소 앱이 삭제되는 동안에도 필요) |
| `argocd/env-cleanup-rbac.yaml` | Hook 이 고칠 수 있는 이름: ApplicationSet `todo-kustomize`, Application `todo-kustomize-dev` · `todo-kustomize-stg` |
| `hooks/cleanup-previous/job.yaml` | Hook 스크립트가 이름을 `APP_PREFIX` · `APPSET_NAME`(환경변수, 값 `todo-kustomize`)으로 받음 |

- 이 문서의 명령어에 나오는 `argocd app … todo-kustomize-<env>` · `applicationset todo-kustomize` 는 이 이름 규칙을 따릅니다. 본문에서 `todo-dev` 처럼 줄여 쓴 곳은 **환경(네임스페이스)** 을 가리킵니다.
- 전환하면 비활성 저장소의 **prod 도 삭제**됩니다 (LoadBalancer 외부 IP 해제, 서비스 중단 · 데이터 유실). 새 prod 는 수동 Sync 이고 IP 가 새로 할당됩니다.
- 활성이 되는 저장소의 `main` 에 위 변경이 push 되어 있어야 합니다.
