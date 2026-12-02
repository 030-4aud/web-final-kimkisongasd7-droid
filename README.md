# 사이트 이름
<!-- TODO README: 맨 위 제목(사이트 이름), 아래 목록과 표를 내 사이트에 맞게 채우기 -->
- 한 줄 소개 :     애니메이션 영화를 본 뒤 원작 도서나 설정집을 찾고 실제 도서관 소장·대출 정보를 한눈에 확인하려는 애니메이션 팬과 독서 모임 참여자를 위한 사이트입니다.
- 만든 사람 : 김기송(kimkisongasd7-droid)
- 사이트 주소 : https://kimkisongasd7-droid.github.io/web-final/
- 저장소 주소 : https://github.com/kimkisongasd7-droid/web-final
- Velog 글 : https://velog.io/@kisonan04/posts
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css | |
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | |
| 상세 | detail.html, detail.js, detail.css | |
| 플러스원 | pages/내아이디/ | app.js, style.css, pages/kimkisongasd7-droid/index.html/|

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB | | | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 | | KOBIS_KEY | 박스오피스 |
| (플러스원 API) | 도서관 정보나루 | http://data4library.kr/api/libSrchByBook?authKey=[발급받은키]&isbn=[ISBN]&region=[지역코드], http://data4library.kr/api/srchBooks?authKey=[발급받은키]&keyword=[검색어]&pageNo=1&pageSize=10| | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 | 완성 | 보드화면 입장시 10장 포스터 확인, 노란띠 없음 |
| 2 요청을 바꾸는 검색 | | |
| 3 정렬 2가지 | 완성 | 상단의 정렬 드롭다운 박스 클릭하며 확인|
| 4 상세 두 번째 호출(목록에 없던 정보 2개) | | |
| 5 찜과 찜 모두 지우기 | 완성 | 영화 포스터 하트찜 누르고 새로고침, 검색후 유지되는지 확인, 모두지우기 버튼 눌러 동작확인|
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 | 완성 | 영화마다 맞는 포스터 확인, 대체 포스터 양식돠로 되었는지 확인|
| 플러스원 페이지(키가 필요한 API) | | |
| 도전 과제(했다면 이름) | | |

## 주고받은 페이지
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| | |

받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| | | |

## 첫 사용자 의견과 고친 것
- 받은 의견 3줄 :
- 고친 것 1개 :

## 생성형 AI 사용 내역 (없으면 "없음")
- 날짜, 질문 요지, 답변 요약, 채택 여부, 관련 파일 :
1. 11-27, 도서관 정보나루 API(srchBooks)로 검색한 원작 도서의 ISBN을 이용해 소장 도서관 조회(libSrchByBook) 기능과 연결하는 방법을 질문 이후 이해를 못해 예시코드 요청, HTML 버튼에 data-isbn 속성을 추가해 ISBN 값을 저장하고, 부모 요소(#result)에 이벤트 위임(addEventListener)을 걸어 클릭 시 getAttribute("data-isbn")으로 값을 꺼내 loadLibraries(isbn, targetBox)를 호출하는 코드 제안, 채택, app.js

2. 11-27, API 응답에 책 표지 이미지(bookImageURL)가 없는 경우 에러 없이 대체 화면을 보여주는 방법 및 보안 처리 | 답변 요약: escapeHTML로 이미지 주소를 안전하게 감싸고, 삼항 연산자(? :)를 사용해 imgUrl이 있으면 <img> 태그를, 없으면 <div class="no-img">표지 없음</div>을 출력하는 분기 처리 코드 제안 , 채택 , aoo.js

2. 11-27, 고지 페이지 작성예시질문, 받은 답변을 토대로 작성, 채택, about.html