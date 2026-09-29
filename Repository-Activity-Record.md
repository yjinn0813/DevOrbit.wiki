## Repository Activity Record

최근 1년간 Repository별 Commit과 Pull Request 활동을 기반으로 활동량이 높은 Repository와 날짜별 활동 기록을 제공합니다.

<br>

#

### Repositories
- 전체 기간의 사용자 소유 Public Repository를 대상으로 집계
- Repository 수, Star 수, Fork 수, Contribution을 통해 활동한 Repository 수를 표시

<br>

### Top Languages
- 전체 기간의 사용자 소유 Public Non-Fork Repository를 대상으로 집계
- Repository별 언어 사용량을 합산하여 전체 언어 사용량 대비 비율을 계산하고 상위 언어를 표시

<br>

### Active Repository

최근 1년간 활동량이 가장 많은 Repository 상위 5개를 표시합니다.

* **Commit Activity**: Repository별 Commit 수를 합산
* **Pull Request Activity**: Repository별 Pull Request 수를 합산
* **Total Activity**: Commit 수와 Pull Request 수를 합산하여 Repository별 전체 활동량 계산
* 전체 Repository를 활동량 기준 내림차순으로 정렬하여 상위 5개 Repository를 표시

<br>

### Repositories Record

활동량이 가장 많은 상위 3개 Repository의 최근 1년간 활동 기록(heatmap)을 제공합니다.

1. Repository별 Commit과 Pull Request 데이터를 조회하여, 각 활동의 발생 날짜를 기준으로 Repository별 일일 활동량 집계

   1. **Commit**: 해당 날짜의 실제 Commit 수를 활동량으로 반영
   2. **Pull Request**: 발생한 Pull Request 1건을 활동량 1로 반영

2. 같은 Repository와 같은 날짜에 발생한 Commit과 Pull Request 활동은 하나의 Contribution 값으로 합산

3. Repository마다 날짜별 Contribution 데이터를 생성하고 날짜순으로 정렬

4. 전체 Repository를 활동량 기준으로 정렬하여 상위 3개 Repository를 선정

5. 선정된 Repository의 최근 1년간 활동 기록을 **Contribution Heatmap**으로 시각화

<br>

### Data Processing Flow

```text
Commit + Pull Request Data
        ↓
Repository / Date별 활동량 집계
        ↓
Repository별 Contribution 데이터 생성
        ↓
Repository별 전체 활동량 계산
        ↓
상위 3개 Repository 선정
        ↓
최근 1년간 Contribution Heatmap 표시
```

<br>