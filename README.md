# 인건비역산킷 (WageReverseKit) v1.0

**직원에게 세후 250만 원을 주려면 세전 월급은 얼마이고, 회사 돈은 총 얼마 나갈까?**
실수령액에서 세전 월급을 1원 단위로 역산하고, 2026년 4대보험·근로소득 간이세액표·최저임금(10,320원)·주휴·연장·야간·휴일수당·연차·퇴직금·일할계산까지 한 화면에서 뽑아 **A4 인건비 내역서(사장님용/직원용/직원별 총괄표)**로 인쇄하는 단일 HTML 완제품입니다.

- 체험판(무료): https://lightpia74.github.io/wagereverse/ — 직원 2명 제한 · 인쇄 워터마크 · CSV/JSON 잠금
- 정식판: 크몽 9,000원 싱글(1회 결제) · 직원 수 제한 없음 · 워터마크 0 · CSV·JSON · 외부 링크 0
- 설치 0 · 회원가입 0 · 서버 전송 0 · 외부 CDN 0 · localStorage 저장

## 주요 기능

1. **실수령액 ↔ 세전 월급 역산** — 목표 실수령액 이상이 되는 최소 세전 월급을 1원 단위 이분 탐색. 국민연금(4.75%)·건강보험(3.595%)·장기요양(건강보험료의 13.14%)·고용보험(0.9%)·소득세(2026년 근로소득 간이세액표)·지방소득세(10%) + 비과세 식대(월 20만)·자가운전(월 20만) 분리.
2. **회사 총 실제 부담액** — 세전 월급 + 사업주 4대보험(국민연금 4.75%·건강보험 3.595%·장기요양 13.14%·고용보험 1.15%·산재 업종별·임금채권보장 0.09%) + 월 퇴직금 충당금(1일 평균임금의 통상임금 하한 반영 × 30 ÷ 12). 연간 총액과 “실수령 100만 원당 회사 부담 배수” 표시.
3. **시급제·알바 주휴/야간/연장/휴일수당 + 최저임금 경고** — 주 15시간 이상 주휴수당, 연장 1.5배, 야간 0.5배 추가, 휴일 8h 이내 1.5배·초과 2배(5인 이상 사업장). 2026년 최저임금 10,320원 미달 시 부족 시급·부족 월액·최소 월급 경고.
4. **연차·퇴직금·일할계산** — 1년 미만 월 개근 1일 / 1년 이상 15일+가산, 최근 3개월 임금총액·상여 3/12·연차수당·통상임금 하한, 퇴직소득세, 월급×재직일수÷월 일수.
5. **직원별 비교표 & A4 인쇄** — 3종 인쇄물(사장님용·직원용·직원별 월 인건비 총괄표), `@media print` A4 1쪽.
6. **CSV·JSON·초기화** — UTF-8 BOM + 수식 주입 방어(`= + - @` 앞 `'`), JSON 백업/복원(다른 앱 파일 거부), 전체 초기화 2회 확인.

## 폴더

```
v34_wagereverse_kr/
├─ src/{template.html, style.css, body.html, app.js, tax_table.js, assemble.py}  → src/index.html
├─ build.py            정식판(dist/pro)·체험판(dist/demo) + 정적 검사
├─ package.py          dist/판매용/WageReverseKit_v1.0.zip (index.html + 사용안내.txt/.pdf)
├─ tools/make_guide_pdf.py
├─ tests/{qa.py, live_check.py, qa_report.json}
├─ listing/{kmong.md, markets.md}
├─ 사용안내.txt / 사용안내.pdf
└─ screens/ (QA 캡처·PDF)
```

## 검증

```bash
cd work/independent_ventures/v34_wagereverse_kr
python3 src/assemble.py && python3 build.py && python3 tools/make_guide_pdf.py && python3 package.py
LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/qa.py
LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/live_check.py
```

- 로컬 QA: 정식판·체험판 전수(정적 + Python 독립 모델 대조 + 브라우저 1440/390 + PDF 3종 + 체험 제한)
- 실서버: https://lightpia74.github.io/wagereverse/ HTTP 200 · SHA-256 == `dist/demo/index.html`

## 계산 기준(2026)

- 최저임금 시급 10,320원(월 환산 2,156,880원, 209시간) — 고용노동부 고시 제2025-47호
- 국민연금 9.5%(각 4.75%) · 건강보험 7.19%(각 3.595%) · 장기요양 13.14% · 고용보험 1.8%(근로자 0.9% / 사업주 0.9%+고용안정 0.25%) · 산재 평균 1.47% · 임금채권보장 0.09%
- 소득세: 2026년 근로소득 간이세액표(소득세법 시행령 별표 2, 2026.2.27. 개정) — 공제대상가족 1~11명, 월 1,000만 원 초과는 간이 산식

참고용 계산 도구이며 노동관계 법률 자문이 아닙니다.
