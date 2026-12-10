# 키뮤어 무신사 모니터링

코드그라피와 같은 구성으로 키뮤어 상품의 **보는 사람 수 · 좋아요 · 누적 구매(판매) · 품절**을 30분마다 기록하고 슬랙으로 알립니다.

## 흐름
1. **중앙 노트북 크롬 (Tampermonkey)** `browser-collector/musinsa-collector-kimuir.user.js`
   매시 00분/30분에 무신사에서 상품 정보를 읽어 메인 시트 '브라우저_수집' 탭으로 보냄
2. **메인 시트 Apps Script**
   - `browser-collector/receiver.gs` : 크롬 수집기가 보내는 데이터를 받는 웹앱 (doGet/doPost)
   - `browser-collector/github_trigger.gs` : 매시 07분/37분에 이 저장소의 GitHub 액션 실행
3. **GitHub 액션** `.github/workflows/kimuir-monitor.yml`
   공개 저장소 [5jjung/data-collector](https://github.com/5jjung/data-collector) 의 `viewer-monitor/collect_viewers.js`를 가져와 실행
   (코드는 코드그라피와 공용 — 고치면 두 브랜드에 같이 적용)

## 파일 위치
- 메인 시트: 공유 드라이브 콘크리트웍스2 > claude > 받은자료 > 키뮤어_무신사_모니터링 > ▶ 키뮤어 모니터링 운영
- 시즌별 전체 기록: 같은 폴더의 `수집원본_{시즌}` (자동 생성, 메인 시트 30분기록은 최근 14일만)

## 설정값 (Settings → Secrets and variables → Actions)
| 종류 | 이름 | 내용 |
|---|---|---|
| Secret | `GOOGLE_SERVICE_ACCOUNT_JSON` | 수집 계정(sheet-writer) 키 |
| Secret | `SLACK_WEBHOOK` | 키뮤어 슬랙 채널 웹훅 (모든 알림) |
| Variable | `OPERATING_SPREADSHEET_ID` | 메인 시트 ID |

비밀값은 코드·채팅에 적지 않고 위 설정에만 넣습니다.

## 수집 대상
- 메인 시트 **'상품등록'** 탭에 넣은 상품만 수집합니다 (`LISTING_SOURCE: registry`). 키뮤어는 무신사에 시즌 태그가 없어서 시즌은 우리가 상품등록 A열에 정합니다.
- '시즌설정' 탭에서 B열이 ON인 시즌만 수집합니다. D열(상품등록 체크) = 슬랙 알림 ON/OFF.
- 브랜드 주소(`kiimuir`)·이름·폴더 같은 고정값은 `kimuir-monitor.yml`의 env에 있습니다.
