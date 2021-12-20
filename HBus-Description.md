# HBus

일정: 2021.12.09 ~2021.12.20

버스 조회 애플리케이션 (개인 프로젝트)

시연 영상
---
[Link](https://www.youtube.com/watch?v=9Sc3-g5tv6Q)

사용 기술
----

- RxSwift
- RxDataSource
- SnapKit

오픈 API 출처 
---
### 공공 데이터 포털

* [경기도 버스노선 조회](https://www.data.go.kr/data/15080662/openapi.do)

* [경기도 버스도착정보 조회](https://www.data.go.kr/data/15080346/openapi.do)

* [경기도 버스위치정보 조회](https://www.data.go.kr/data/15080648/openapi.do)

앱 설명
-----
### BusRouteViewController

<img width="400" alt="스크린샷 2021-12-08 오후 4 09 27" src="https://user-images.githubusercontent.com/74225754/146739153-89dbdea1-3710-452d-8ebd-4d7133764c9c.png">
<img width="400" alt="스크린샷 2021-12-08 오후 4 09 27" src="https://user-images.githubusercontent.com/74225754/146739149-e158232e-5a9f-443d-b8f9-5bb24e33c806.png">

버스의 노선으로 버스에 대한 정보를 검색할 수 있습니다.

TableView 로 구성하였습니다.

TextField 에 값이 변경될 때마다 API 호출을 하였는데 

너무 자주 호출하는 것 같아서 RxSwift 에 있는 debounce 를 0.5 초 주었습니다.

---

### BusRouteStationViewController

<img width="400" alt="스크린샷 2021-12-08 오후 4 09 27" src="https://user-images.githubusercontent.com/74225754/146739142-9cdf4d63-ccb7-4271-883c-b5e152d22965.png">

버스가 다니는 정류장과 실시간 버스 위치를 확인할 수 있습니다.

버스 노선의 경유 정류장 데이터를 받는 API 와

현재 버스 위치의 데이터를 받는 API 를 이용하여 구현했습니다.

경유 정류장 데이터는 ViewDidLoad 될 때 한 번만 실행을 하고

버스 위치 데이터는 Timer 30 초를 설정하여 30초마다 호출하도록 하였습니다.

---

### BusArrivalViewController

<img width="400" alt="스크린샷 2021-12-08 오후 4 09 27" src="https://user-images.githubusercontent.com/74225754/146739134-72d2ab80-c642-4507-bc6a-6d9ae59e69d5.png">

정류장에 도착하는 버스에 대한 정보입니다.

BusArrivalViewModel 이 생성될 때 Dependency 해당 버스 정류장에 도착하는 버스 정보를 받습니다. (해당 정류장을 경유하는 모든 버스 정보)

그리고 실시간 정보를 받는 API 를 호출하여 BusRouteStationViewController 와 동일하게 30초 마다 값을 업데이트 합니다.

실시간 정보를 받아 "운행중" Section 에 넣었고,

실시간 정보에 없는 값은 "대기중" Section 에 넣었습니다.


---


## 어려웠던 점 (느낀 점)

1. **XML Parser**

매번 JSON 으로 데이터를 받다가 XML 을 처음으로 접해봤는데 코드를 너무 복잡하게 짠 것 같습니다.

Dictionary, Array 의 값을 자주 제거하고 생성하고 

또 Thread Safe 하지 않으므로 DispatchQueue 로 접근할 때 종종 오류가 났습니다.

Thread Safe 하게 처리하는 법을 알아봐야할 것 같습니다.


2. **API 합치기**

API 로 데이터를 받아왔지만 원하는 정보가 없을 때가 있었습니다.

예를 들어 버스 노선 정보를 얻었는데 노선의 ID 는 있지만, 

노선의 Name 이 없어서 해당 노선이 몇 번 인지 모르는 경우가 있었습니다.

해당 Model 이 BusArrival 이라는 모델인데, 그래서 BusArrivalName 이라는 것을 만들고

거기에 BusArrival 과 노선의 이름을 받게 하였습니다.

또, API 호출을 할 때 순서가 중요한 경우도 있었습니다.

먼저, 정류장에 대한 정보를 모두 가져온 다음에 실시간 정보를 받아 그 위에 업데이트 해야 하는데

정류장 정보가 모두 이뤄진 후 completion 에 실시간 정보를 받아올까 생각했지만 코드가 뭔가 복잡해지는 느낌이라

정류장 정보는 처음 호출하고 그 뒤로 불려지지 않는 값이라

아예 ViewModel 을 처음 생성할 때 Dependency 로 값을 가져야 생성할 수 있도록 하였습니다.


## 총평

원래는 버스 정보 + 지하철 정보로 하려고 했지만

지하철 노선도를 어떤 방식으로 그려야할지 감이 안와서 버스 정보로 마무리했습니다.

카카오 버스는 버스 도착 시간을 시간 초 까지 받는데, 

API 에서 분 단위로만 줘서 조금 아쉽습니다.