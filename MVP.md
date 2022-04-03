# MVP(Minimum Viable Product)

> https://www.expedia.co.kr/

# User Scenario

- __고객__
  - 숙박 업체
    - 숙박 시설 등록 > 시설 정보 등록
  - 일반 사용자
    - 검색 > 호텔/객실 선택 > 결제

## 숙박 업체

1. **숙박 시설을 등록한다. -> PENDING 상태**
- __숙박 시설 등록__
  - 국가/지역
  - 상세 주소
  - 시
  - 주/도
  - 우편번호
  - 숙박 시설 이름(특수 문자 불가능)
  - 숙박 시설 유형 선택
    - ![숙박시설유형](https://user-images.githubusercontent.com/47518272/161427201-16e7bf3b-d76b-4c7c-bc52-9aaf2663e33e.png)
  - 객실/유닛 개수
    - 아파트 or 주택은 1개로 간주
  - 통화
    - KRW(한국 원), EUR(유로), GBP(영국 파운드), USD(미국 달러)
  - Channel Manager 사용 여부
    - 일단은 false 로
  - 체인점 여부
    - true or false
  - 개인정보 : 가입하고나면 임시 패스워드 발급
    - 성
    - 이름
    - 연락처
      - kr : value / 한국 (+82)
    - 이메일 주소
2. **Expedia 관리자가, 등록 요청된 숙박 시설 정보를 확인한 후 -> CONFIRM 처리를 한다.**
3. **숙박 시설 관리자는 숙박 시설에 대한 소개 정보들을 입력한다.**
  - 카테고리
    - __이 숙박 시설에 대한 정보__
      - 컨텐츠 + 이미지 등록
    - __객실__
      - ![객실](https://user-images.githubusercontent.com/47518272/161427930-74fa86b5-0121-425c-ade6-1831834b4c0c.png)
    - __숙박 내 편의 시설__ 
      - ![숙박내편의시설](https://user-images.githubusercontent.com/47518272/161427765-0d07b13c-47a2-4ca0-8295-d565700102aa.png)
    - __객실 내 편의 시설__
      - ![객실내편의시설](https://user-images.githubusercontent.com/47518272/161427782-e37e9599-6436-4f3c-a866-a8d69574c050.png)
    - __정책__
      - ![정책](https://user-images.githubusercontent.com/47518272/161427807-5a3062e6-1738-4eb4-b256-ccd2bb57eeb7.png)
    - __중요 정보__
      - 컨텐츠
4. 광고 요청 할 수 있음
  - 광고를 사용 중인 호텔과, 일반 호텔로 나뉨

## 일반 사용자

- __검색 조건__
  - ![검색](https://user-images.githubusercontent.com/47518272/161428148-08cd12b4-fd34-43f1-bfaf-13801dd24fee.png)
  - 목적지
  - 체크인 날짜
  - 체크아웃 날짜
  - 인원수
    - 객실(성인, 아동(만 0 ~ 17세))
      - 아동 선택 시, 만 나이 선택하도록 되어있음
    - 최대 객실 8개 추가 할 수 있도록 막아놨음
- __호텔 선택__
  - ![호텔선택](https://user-images.githubusercontent.com/47518272/161428185-25e0889d-8ec0-42db-bd91-c1a8e2424ae5.png)
  - 광고를 사용 중인 호텔과, 일반 호텔로 나뉨
  - __추후에 추가__
    - 정렬 기준
    - 필터링 기준
- __후기 남기기__
  - ![후기남기기](https://user-images.githubusercontent.com/47518272/161427853-5f2c5779-c459-4173-a4b4-b134cbdfa978.png)
