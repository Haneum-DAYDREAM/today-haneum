# TODAY HANEUM — 오늘의 한음

장한음(`@haneum_Official`) 공식 X 게시물을 모아 만든 **데일리 팬 페이지** 프로토타입입니다.
빌드 도구 없이 `index.html` + `data.js` 두 파일로 동작하고, 모바일(iPhone Safari) 우선으로 만들었습니다.

## 디자인 (v7 — 어두운 극장 + 베이지 프로그램북)

- v3의 딥 에스프레소/차콜 블랙(`#0b0809`) 무대와 **버건디 벨벳 발란스·커튼 드레이프**는 그대로 두고, 타이포그래피와 정보 구조만 다듬었습니다.
- 팔레트: 벨벳 `#6d1726` / 앤틱 골드 `#d4af6a`·`#b89146` / 빈티지 아이보리 `#f4ede0` / 잉크 `#2a1d18`.
- 서체 조합
  - 라틴 디스플레이/세리프: **DM Serif Display** — 히어로 `TODAY HANEUM`·`ACT 2023` 연도, `3 Years Ago`는 이탤릭(`font-style: italic`)
  - 지문·크레딧·버튼·칩: **IBM Plex Mono**
  - 한글 게시물 원문: **Noto Sans KR 300**(본문) / 400(강조) — 나눔명조는 완전히 제거
- UI는 전부 영문입니다. 한글은 X 게시물 원문(대사)에만 남습니다. 태그 라벨은 영문으로 매핑합니다.
- 바깥 프레임(히어로·벨벳 커튼·칩/날짜 컨트롤·PROGRAMME/SCHEDULE·푸터)은 다크 벨벳 극장 그대로 두고, 각 `SCENE`은 따뜻한 베이지 종이 카드(`#f6eeda`~`#ecdfc3`, 옅은 괘선, 얇은 금테 이중선)로 바꿔 무대 위에 프로그램북 페이지가 펼쳐진 대비를 냅니다.
- 카드 안쪽은 진한 에스프레소 본문(`#1d1512`), 보조 `#6e5a46`, 포인트 버건디 `#6b1d28`·앤티크 골드 `#9b742d`로 가독성을 높였습니다.
- 전체 글자 크기를 v3보다 한 단계 줄였습니다(티켓 인용문 16.5→14px, 무대 대사 14.5→13px, ACT 연도 32→24px 등).
- 구조를 단일 섹션으로 정리했습니다. 히어로(`TODAY HANEUM` · `2026. 12. 03 · THU`) 아래에 곧바로 **DIGITAL THEATRE** 컨트롤과 프로시니엄 무대가 옵니다.
  - v3의 `01 TODAY'S LINE`(럭키 티켓 뽑기·공유·PNG 저장) 섹션은 제거했습니다.
- 아카이브 출처는 하단 `PROGRAMME` 크레딧(`@haneum_Official · 2023 — 2026`)과 `TODAY HANEUM · SEOUL` 시그니처에만 조용히 남깁니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면 전체 (HTML + CSS + JS 한 파일) |
| `data.js` | 수집한 게시물 639개 (`window.HANEUM_DATA`) |
| `data.json` | 같은 데이터의 JSON 원본 (빌드·검수용) |
| `crawl/` | 게시물 다시 모을 때 쓰는 수집 스크립트, `verify_v6.py`(v6 검수), `verify_v4.py`·`verify_v3.py`·`test_v2.py`(이전 버전 검수) |
| `docs/collection-notes.md` | 수집 방법·한계·보완 기록 |

## 기능 — 🎭 ARCHIVE ON STAGE (Digital Theatre)

- 무대(`.stage`) 위에 과거 게시물을 **희곡·디지털 극장** 형식으로 올립니다.
  - 연도 = 막(`ACT I · 2023` · `3 Years Ago`), 게시물 한 개 = 장면(`SCENE NO. 01` + `12.03 · 17:07`, 점선 괘선)
  - 본문은 대사(Noto Sans KR 300, `12px`·행간 1.72 / 모바일 `11.5px`), 시간·날짜·태그·SCENE 인덱스는 지문(IBM Plex Mono)
  - 사진은 장면 뒤 스틸 3장(넘치는 장수는 `+n`), 탭하면 라이트박스로 확대
- 필터 칩 `TODAY / THIS WEEK / RANDOM` + `DATE` 선택기
  - `THIS WEEK`: 오늘이 속한 주(월~일)의 같은 월·일을 과거 연도에서 모두 모아 연도(ACT)·날짜/장면(SCENE)별로 표시. 무대 위에 `SCHEDULE` 상연표(요일·날짜·장면 수, 오늘 열 표시)가 함께 뜨고, 날짜를 누르면 그 장면으로 이동
  - `RANDOM`: 과거 게시물 중 하나를 무작위로 무대에 올리고 `↻ DRAW AGAIN`으로 새로 뽑기
- 그 날짜에 기록이 없으면 `NO SCENE` + `NEARBY SCENES`(`1D AGO`·`3D AGO` 등 가까운 날짜 3개) 칩으로 이동할 수 있습니다.
- 읽기 상태는 `READ MORE` / `SHOW LESS`, 원문은 `VIEW ON X ↗`로 연결됩니다.
- 설계 메모: 칩 라벨은 `TODAY`·`THIS WEEK`·`RANDOM` 세 가지만 둡니다. ACT는 화면에 올라온 순서대로(I, II…), SCENE은 막 안에서 01부터 매깁니다.
- 카드 하단은 `RT @…`·태그 배지·`VIEW ON X ↗`만 남기고 무드 문구(자동 분류 라벨)는 표시하지 않습니다.
- 사진이 없는 외부 링크 게시물은 링크 카드/썸네일을 스틸처럼 보여 줍니다. 왼쪽 위에 출처 배지(`YOUTUBE`·`NAVER`·`INSTAGRAM`·`GENIE` 등)가 붙고, 탭하면 라이트박스로 확대됩니다. 이미지가 없거나 로드에 실패하면 썸네일 블록만 조용히 빠집니다.

## 데이터

- 수집 범위: **2023.04.24 (데뷔 무렵) ~ 2026.12.02**, 총 **639개** 게시물 (리트윗 251개 포함)
- 미디어: 사진 첨부 **488개** · 링크 썸네일 **45개**(유튜브 35 포함) · X 링크 카드 41개 · **텍스트 전용 65개**(사진·링크 없이 본문만). 사진과 카드 이미지는 `pbs.twimg.com` 원본 주소를 그대로 불러옵니다(별도 저장 없음).
- 링크 썸네일은 각 외부 URL(YouTube·네이버 뉴스/숏스·인스타그램·지니 등)의 OG 이미지를 병렬 수집해 `thumb` 필드로 넣었습니다. 유튜브는 `i.ytimg.com` 썸네일을 사용합니다. 로그인벽·폐쇄된 링크 등으로 못 가져온 9건은 썸네일 없이 본문만 표시합니다.
- 제외 기준: 본문·태그·무드에 `하누리즈`·`환불`·`notice`(대소문자 무관)·`블랙리스트`·`안내`가 들어간 게시물 128개(원본 767개 기준).
- 본문은 해시태그 꼬리·`🔗` 링크 줄을 정리해 카드에 맞게 다듬었고, 원문은 `url`로 확인할 수 있습니다.
- 무드 필드는 데이터에 남아 있지만 화면에는 표시하지 않습니다(문장의 낱말을 규칙으로 훑어 붙인 분류용 이름).

## 다시 수집하기

```bash
cd crawl
python3 crawl.py 240      # x-search로 from:haneum_Official 구간 수집 (여러 번 나눠 실행, 이어서 진행됨)
python3 fetch_media.py    # 각 게시물 페이지에서 사진 주소 추출
python3 build_data.py     # data.json 생성
cd .. && python3 -c "import json;d=json.load(open('data.json'));open('data.js','w').write('window.HANEUM_DATA='+json.dumps(d,ensure_ascii=False,separators=(',',':'))+';')"
```

## 검수

```bash
cd ..  # today-haneum 상위
LD_LIBRARY_PATH=/workspace/tmp/pwlibs/root/usr/lib/x86_64-linux-gnu python3 today-haneum/crawl/verify_v4.py
# → today-haneum/preview/v4_*.png (모바일 392 · 320 · 데스크톱 1280), 콘솔 에러 0건 · 가로 오버플로 0건
# → 오늘/이번 주/랜덤·상연표 클릭·READ MORE·라이트박스·NO SCENE·NEARBY 이동까지 확인
```

## 배포 (예정)

`Haneum-DAYDREAM` 계정의 새 저장소(예: `today-haneum`)에 `index.html`·`data.js`·`.nojekyll`만 push 하면
`https://haneum-daydream.github.io/today-haneum/` 로 열립니다. 저장소 생성·배포는 윤승 님 확인 후 진행.

---

팬이 만든 비공식 아카이브입니다. 모든 문장과 사진의 출처는 장한음 공식 X(`@haneum_Official`)입니다.
