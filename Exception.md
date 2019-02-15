## 사용자의 여러 상황을 테스트

1. 네트워크 연결 상태에 따라
2. HealthKit 권한 상태에 따라
3. Core Location 권한 상태에 따라

---

|Network|HealthKit|CoreLocation|비고|
|---|---|---|---|
|false|false|false|HealthKitService는 에러 발생시 0을 내려줌. 나머지는 네트워크가 없으므로 '정보없음 표시|
|false|false|true|네트워크 없으므로 '정보없음'|
|false|true|false|이상 없음|
|false|true|true|CoreLocation 에러 처리 필요 -> `LocationError` 정의하여 해결|
|true|false|false|이상 없음|
|true|false|true|HealthKit 권한을 가져오는 기능을 HealthKitManager, HealthKitService에 구현하여 문제 해결|
|true|true|false|이상 없음|
|true|true|true|이상 없음|
