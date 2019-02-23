### 사용자의 여러 상황을 테스트

---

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

---

권한을 모두 주어 정상적으로 데이터를 받아와 앱 내부에 보존한 이후, 네트워크에 문제가 있어 네트워킹이 정상적으로 이루어지지 않는 경우에도 마지막으로 요청한 데이터를 잘 보여주는 것을 확인함