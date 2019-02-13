# 모듈화

![모듈화](https://github.com/boostcamp3-iOS/team-c2/blob/develop/images/module.png)

# Test Case

## DustObservatoryManager

### requestObservatory(numberOfRows:pageNumber:completion:)

- 잘 돌아가는지
- 에러를 캐치하는지
- HTTPError 에러를 캐치하는지
- DustError 에러를 캐치하는지
- XMLError 에러를 캐치하는지

---

## DustInfoManager

### request(dataTerm:numberOfRows:pageNumber:completion:)

- 잘 돌아가는지
- DustError 에러를 캐치하는지
- HTTPError 에러를 캐치하는지

---

## DustInfoService

### requestRecentTimeInfo(completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

### requestDayInfo(completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

### requestDayInfo(from:to:completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

---

## HealthKitService

### requestTodayStepCount(completion:)

- 잘 돌아가는지

### requestTodayDistance(completion:)

- 잘 돌아가는지

### requestTodayDistancePerHour(completion:)

- 잘 돌아가는지

### requestDistancePerHour(from:to:completion:)

- 잘 돌아가는지

---

## CoreDataService

### requestLastAccessedDate(completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

### saveLastAccessedDate(completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

### requestIntakes(from:to:completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

### saveIntake(fineDust:ultrafineDust:at:completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

---

## FeedbackListService

### fetchFeedbackCount()

- 잘 돌아가는지

### fetchFeedbackData(at:)

- 잘 돌아가는지

---

## IntakeService

### requestTodayIntake(completion:)

- 잘 돌아가는지
- 에러를 캐치하는지

### requestIntakesInWeek(completion:)

- 코어데이터에 일주일치 정보가 있는 경우 잘 돌아가는지
- 코어데이터에 일부 정보만 있는 경우 잘 돌아가는지
- 에러를 캐치하는지