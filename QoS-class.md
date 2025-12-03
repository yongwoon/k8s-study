Kubernetes의 **QoS 클래스 3가지**를 설명할게요.

## 1. Guaranteed (최고 우선순위)

**조건**:
- 모든 컨테이너에 CPU와 Memory의 requests와 limits가 설정됨
- 각 리소스의 requests = limits

```yaml
resources:
  requests:
    memory: "200Mi"
    cpu: "500m"
  limits:
    memory: "200Mi"
    cpu: "500m"
```

**특징**: 리소스가 완전히 보장되고, eviction 시 가장 마지막에 종료됩니다.

## 2. Burstable (중간 우선순위)

**조건**:
- 최소 하나의 컨테이너에 CPU 또는 Memory의 requests나 limits가 설정됨
- Guaranteed 조건을 만족하지 않음

```yaml
# 예시 1: requests만 설정
resources:
  requests:
    memory: "200Mi"
    cpu: "500m"

# 예시 2: requests < limits
resources:
  requests:
    memory: "200Mi"
    cpu: "500m"
  limits:
    memory: "400Mi"
    cpu: "1000m"

# 예시 3: Memory만 설정
resources:
  requests:
    memory: "200Mi"
```

**특징**: requests만큼은 보장되지만, 여유 리소스가 있으면 limits까지 사용 가능합니다. eviction 시 BestEffort 다음으로 종료됩니다.

## 3. BestEffort (최하 우선순위)

**조건**:
- 모든 컨테이너에 CPU와 Memory의 requests, limits가 **하나도 설정되지 않음**

```yaml
# 리소스 설정 없음
spec:
  containers:
  - name: app
    image: nginx
```

**특징**: 리소스가 전혀 보장되지 않고, 노드의 여유 리소스를 사용합니다. 리소스 부족 시 가장 먼저 종료됩니다.

## Eviction 우선순위

노드에 리소스 압박이 발생하면:
1. **BestEffort** Pod가 먼저 종료
2. **Burstable** Pod가 다음 종료 (requests를 초과해서 사용 중인 Pod 우선)
3. **Guaranteed** Pod가 마지막 종료

## 실전 활용 팁

- **Guaranteed**: DB, 캐시 서버, 핵심 API 등 중요한 stateful 서비스
- **Burstable**: 일반 웹 애플리케이션, 워커 등 트래픽에 따라 리소스 사용량이 변하는 서비스
- **BestEffort**: 배치 작업, 테스트용 Pod 등 중요도가 낮은 워크로드

대부분의 프로덕션 환경에서는 Guaranteed와 Burstable을 주로 사용하고, BestEffort는 거의 사용하지 않아요.
