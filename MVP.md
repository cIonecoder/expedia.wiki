# MVP(Minimum Viable Product)

> https://www.expedia.co.kr/

# User Scenario

- __고객__
  - 숙박 업체
  - 일반 사용자

## 숙박 업체 등록

- __숙박 시설 주소 등록__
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
  - 개인정보 
    - 성
    - 이름
    - 연락처
      - kr : value / 한국 (+82)
    - 이메일 주소

## 숙소

- __검색 조건__
  - 목적지
  - 체크인 날짜
  - 체크아웃 날짜
  - 인원수
    - 객실(성인, 아동(만 0 ~ 17세))
      - 아동 선택 시, 만 나이 선택하도록 되어있음
    - 최대 객실 8개 추가 할 수 있도록 막아놨음
