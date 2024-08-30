

서윤정 [예약]

- 1) 동일한 사용자가 같은 날에 같은 식당을 2번 예약 하는 문제 -> 이중 예약 방지 해야 겠다. (사용한 기술 :데이터의 무결성을 위해 비관적 락 방법을 사용)

좌상현 [웨이팅]
- 1) DB 에 createAt 시간 저장시 -9시간 처리되어 저장 되는 문제
-> db와 web server의 timezone이 UTC로 되어있었음. Asia/Seoul로 변경해도 적용이 안되서 찾아보니
docker 컨테이너가 실행될 때 따로 설정하지 않으면 기본 타임존이 UTC로 적용되어 있음. 컨테이너 실행시에도
Asia/Seoul timezone을 사용하도록 gradle.yml 파일 변경.


- 2) Server-Sent Event 가 Server (Linux) 환경에서 적용 안되는 문제
 -> nginx 설정 파일에 필요한 부분 추가


- 3) 웨이팅 취소, 방문 처리 ajax 요청이 403 forbidden이 걸리는 문제
-> WebConfig의 Cors 설정에서 Patch 요청이 빠져있었음.

최지수[]

