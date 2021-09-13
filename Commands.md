## 의존성
- 모든 명령어는 `node.js`의 패키지 매니저인 `npm` 또는 `yarn`을 기본으로 합니다. 그러므로 명령어 사용을 위해서는 `node.js`가 설치되어있어야 합니다.
- 또한 이 명령어들 중 `update`, `setup`, `import` 키워드를 가진 명령어는 데이터베이스의 의존성을 가집니다. 이를 위해 데이터베이스가 실행되고 있어야 합니다.

## 명령어
`download:address:daily`

- [한국 도로명주소 일일 변동분](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=match)을 다운로드하여 `PROJECT_ROOT/resources/daily/`에 기록합니다.
  - 실행일에 해당하는 파일을 다운로드 합니다.
- 08시 ~ 09시에 crontab을 수행하는 것이 가장 좋은 시간대입니다. 
- 파일명은 `AlterD.JUSUMT.20210902.MATCHING_[ROAD|JUSO|JIBUN|ADDINFO].txt` 형식을 지닙니다.

`download:address:total`

- [한국 도로명주소 전체분](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=match)을 다운로드하여 `PROJECT_ROOT/resources/total/`에 기록합니다.
  - 실행월에 해당하는 파일을 다운로드 합니다. 만약 2021년 09월 14일이라면 2021년 09월의 전체 데이터를 다운받습니다.
- 파일명은 아래의 형식을 취합니다.
  - 부가정보: `additional_info_지역명.txt`
  - 도로명주소: `roadname_address_지역명.txt`
  - 지번주소: `jibun_address_지역명.txt`
  - 도로명코드: `roadname_code.txt`

`download:summary:total`

- [한국 위치정보 요약 전체분](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=geodata)을 다운로드하여 `PROJECT_ROOT/resources/total/`에 기록합니다.
  - 실행월에 해당하는 파일을 다운로드 합니다. 만약 2021년 09월 14일이라면 2021년 09월의 전체 데이터를 다운받습니다.
- 파일명은 `entrc_지역명.txt` 형식을 지닙니다.

`download:summary:monthly`

- [한국 위치정보 요약 월별 변동분](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=geodata)을 다운로드하여 `PROJECT_ROOT/resources/month/`에 기록합니다.
  - 실행월에 해당하는 파일을 다운로드 합니다. 만약 2021년 09월 14일이라면 2021년 09월의 변동분 데이터를 다운받습니다.
- 파일명은 `entrc_mod.txt` 형식을 지닙니다.

`download:zipcode:total`

- [한국 우편번호 전체분](https://www.epost.go.kr/search/zipcode/areacdAddressDown.jsp)을 다운로드하여 `PROJECT_ROOT/resources/total/`에 기록합니다.
  - 실행월에 해당하는 파일을 다운로드 합니다. 만약 2021년 09월 14일이라면 2021년 09월의 전체 데이터를 다운받습니다.
- 파일명은 `zipcode_지역명.txt` 형식을 지닙니다.

`setup:import:address`

- [Prisma ORM](https://www.prisma.io/)를 사용하여 데이터베이스의 스키마를 먼저 생성합니다.
- `download:address:total` 이후 파일시스템에 쓴 데이터를 데이터베이스에 import 합니다.
  - [`MYSQL LOAD DATA`](https://dev.mysql.com/doc/refman/8.0/en/load-data.html) 명령어를 사용합니다.
