![정찬수 | Backend & Industrial Software](assets/profile.svg)

산업 현장에서 서로 다른 시스템의 데이터를 연결하는 소프트웨어를 개발합니다. 기존 설비 이력을 새 데이터베이스로 옮기고, 외부 프로그램에서 읽은 측정값을 공정 분석 화면과 제어 성능 보고서에 연결합니다.

[기술 블로그 ↗](https://velog.io/@chansoo/posts)　·　카카오톡 `coo33h`

## 현장 프로젝트

| 현장 | 프로젝트와 담당 |
| --- | --- |
| **H사 · 정유** | React·JavaScript 기반 업무 화면 개발에 참여했습니다. 공정 모니터링, 물질수지 계산, 전자결재를 다루는 웹 프로젝트입니다. |
| **P사 · 철강** | Python·TypeScript로 설비 이력 조회 API와 공정 추세·배치 분석 화면을 개발했습니다. |
| **P사 · 민자발전** | 발전소 현장 프로젝트에 참여했습니다. |

## 사내 제품 개발 · 시스템 연동

| 분야 | 기술과 담당 |
| --- | --- |
| **이력 데이터 마이그레이션** | Python으로 기존 RTDB의 태그와 측정 이력을 새 저장소로 옮기는 도구를 개발했습니다. 대용량 배치 전송과 중단 지점부터 이어받기를 구현했습니다. |
| **외부 프로그램 연동** | CCI CAKE·ibaHD의 이력을 공정 분석 프로그램에서 조회하도록 어댑터를 개선했습니다. 데모·모의 서버로 태그 추가와 연결 복구 시 동작을 검증했습니다. |
| **산업 통신·데이터 수집** | OPC UA·DA의 값 변환을 점검하고, OPC 시뮬레이터의 측정값을 Rust 수집기에 저장한 뒤 분석 화면에서 같은 값이 조회되는지 대조했습니다. |
| **실시간 데이터베이스** | Rust 기반 RTDB의 현재값·이력 조회와 재시작 후 복원을 개선했습니다. PostgreSQL에서는 잠금 때문에 API 응답이 지연되는 경로를 진단했습니다. |
| **공정 분석·제어 튜닝** | Python·TypeScript로 배치별 추세 비교, PID 튜닝 전후 리포트, 제어 루프 성능평가를 개발했습니다. 차트가 데이터를 줄여 표시해도 통계는 원본 측정값으로 계산하도록 개선했습니다. |
| **폐쇄망 배포·운영** | Windows 설치기에서 여러 서비스를 함께 설치하고, 기존 DB와 외부 프로그램 연결 설정을 유지한 채 업데이트하거나 실패 시 복구하도록 구현했습니다. |

## 팀 · 개인 프로젝트

| 프로젝트 | 사용 기술 | 담당한 일 |
| --- | --- | --- |
| 캡스톤 · 스마트 디퓨저 | Android, Java, Python, Raspberry Pi, Firebase | 앱에서 기기를 등록·공유하는 화면과 라즈베리 파이의 무선 연결·디퓨저 제어 코드를 개발했습니다. |
| [Study With Me](https://github.com/jungchansoo/backend-team4) · 스터디카페 예약 | Java, Spring MVC, MyBatis, Oracle | 사용자 측 예약 기능을 주도했습니다. 좌석·스터디룸 예약, 이용권 잔여 시간 계산, 사물함 이용과 지도 기반 지점 선택을 구현했습니다. |
| [DBP Messenger](https://github.com/jungchansoo/DBP_Messenger-main) · 데스크톱 메신저 | C#, Windows Forms | 친구 목록과 채팅 화면을 구현했습니다. |
| [Instagram Clone](https://github.com/jungchansoo/instagram_clone) · 웹 앱 | Python, Django, React, TypeScript | 사용자 API와 회원가입·로그인 화면을 개발했습니다. |
| [BoardApp](https://github.com/jungchansoo/BoardApp) · 게시판 | Java, Servlet, JDBC, H2 | 로그인과 게시글 작성·조회·수정·삭제를 구현했습니다. |
