# Mundial de Tango 역대 입상자 데이터 — 검증 메모

- 산출물: `mundial-results.json` (2003–2026, 24개 연도, 연도별 pista/escenario 1–5위)
- 작성: 2026-12-16
- 구조: `[{year, pista:[{rank, couple, coupleKo, from}], escenario:[...], note, sources:[url]}]`
- `from`은 국적/출신·대표 도시로, 확인되는 경우만 채웠다(null = 미확인). 대표 도시와 국적이 다르면 병기했다.

## 완성도

- 순위 슬롯 기준 **219/240 (91%)** 채움.
- 빠진 21개 중 3개는 동점 때문에 존재하지 않는 순위다(아래 동점 항목). 실제로 미확인인 것은 초기 18개뿐이다.
- 미확인(null): 2003 양 부문 4·5위, 2004 양 부문 4·5위, 2005 양 부문 4·5위, 2006 살론 4·5위, 2007 에세나리오 5위, 2008 살론 4·5위·에세나리오 5위.
  - 초기 대회는 당시 보도가 우승·2·3위(또는 'mención')까지만 전하는 경우가 많아, 4·5위 공식 기록을 웹에서 찾지 못했다. 지어내지 않고 null로 뒀다.
  - 2007 에세나리오 5위는 tango.info 기록이 "John … Sánchez, Cali"로 잘려 있어 확정하지 않았다.

## 동점 처리

동점은 같은 `rank`로 복수 항목을 넣었다.

- 2016 삐스따: 공동 4위 2쌍 뒤에 5위 존재(dense ranking).
- 2018 삐스따: 공동 3위 2쌍 뒤에 4·5위(dense ranking).
- 2023 삐스따: 공동 3위 3쌍, 다음은 6위 → 4·5위는 null(존재하지 않음).
- 2026 삐스따: 공동 4위 2쌍, 다음은 6위 → 별도 5위는 null. 일부 영상 설명은 공동 4위 두 쌍을 4위·5위로 순차 표기한다.
- 2011 살론: 1·2위 동점 후 재대결로 우승 결정.

## 특이사항

- 2003년 제1회는 3월 개최, 2004년부터 8월 정착.
- 부문명: 2012년까지 Tango de Salón, 2013년부터 Tango de Pista. JSON 키는 전 연도 `pista`로 통일했다.
- 2013년 동성 커플 허용 시작.
- 2020년: 코로나19로 전면 온라인. 심사위원 예선 후 시민 웹투표로 순위 결정(득표수는 JSON note 참조). 정규 우승 연표에서 빠지는 경우가 많지만, 실제 순위 전체(1–5위)가 보도돼 있어 포함했다.
- 2021년: 하이브리드 형식, 결승 오벨리스꼬 앞. 2024년 Movistar Arena, 2025·2026년 Teatro Gran Rex 결승.
- 2023년 시니어상 신설(본 데이터에는 미포함, 부문 1–5위만).

## 출처 성격

- TangoTube 결승 페이지: 공식 점수표 기반 2차 정리. 최근 연도 1–5위와 출신지의 주 출처.
- Tangopedia 연도별 페이지: 공식 결과·출신지 교차확인.
- 영어/스페인어 위키백과: 1–3위 교차확인용. 단독 근거로 쓰지 않았다.
- 당시 보도(Clarín, Página/12, La Nación, Diario Uno, 부에노스아이레스 시정부 등): 초기 연도 4·5위와 동점·재대결 확인.
- 연도별 URL은 JSON `sources`에 명시했다.

## 이름 표기 변이 (한 표기로 통일, 원어 병기 유지)

- Enrique Usales / Husares (Usales 채택)
- Gaspar Godoy / Gastón Godoy (Gaspar 채택, Gastón은 오기)
- Sagdiana Khamzina / Hamzina / Hamsina (Khamzina 채택, 한글 함지나)
- Nair / Nahir Schinca, Cynthia / Cyntia Palacios, Jhonny / Jonny Carvajal
- Cristian / Cristhian Sosa, Eber Burger / Burguer, Yesica Elías / Lozano Elías
- Naoko Tsutsumisaki / Tsutsumizaki / Nao Tsutsumishita (연도별 당시 표기 유지)
- Ana / Clara / Ana Clara Migoni (2017 삐스따 3위, Ana 채택·재확인 권장)
- María Soledad Cantarini (일부 자료의 María Cantarini는 축약)
- Fabián Peralta를 Gustavo Peralta로 적은 2006년 당시 보도는 오기.
- 2018 에세나리오 3위를 Juan Francisco Seguí & Maira Daiana Sánchez로 적은 EFE 계열 보도는 시정부 공식 발표·점수표(그 커플 6위, 3위는 Ángel Casal & Yanina Muzyka)와 충돌해 오류로 판단.
- 2023 준우승자를 다르게 적은 일부 기사도 점수표와 충돌해 오류로 판단.

## 한글 표기

- `~/workspace/tango-knowledge/transliteration-principles.md` 적용: 스페인어(리오플라텐세) 발음 기본, 된소리 적극 사용(까를로스, 후안, 빠블로 등), 굳어진 말 유지.
- 외국 성은 원어 발음 유지 원칙 적용: 산귀네티(Sanguinetti), 갈레아시(Galeassi), 타르키니(Tarchini) 등.
- 비스페인어 이름(일본·러시아·그리스·이탈리아 등)은 원어 발음 근사. 한국 커플은 한국 이름 표기 유지(런던 홍 & 쏠, 이한 & 한경아).
- 일부 이름(예: 실베이쟈, 가우또, 함지나)은 기존 노트 표기와 맞췄다.

## 기존 노트(`competitions-mundial.md`) 대조 결과

- **우승자 자체는 전 연도 일치.** 오류로 볼 만한 우승자 기록은 없었다.
- 보완·정정할 점:
  1. 2023 에세나리오 우승 커플 국적: 노트 표는 (AR)이나, Bruna Estellita는 브라질 출신이라 (AR/BR)이 정확하다.
  2. 2017 에세나리오 Axel Arakaki: 노트의 (JP/AR)은 국적 기준으로는 맞으나, 대표지는 Santiago del Estero(아르헨티나)였다. 표에 대표지를 병기하면 혼선이 없다.
  3. 2025 삐스따 우승 커플 출신지 Colón: 노트가 혼선으로 표시해 둔 항목. 최신 보도(Clarín·La Nación 계열)는 Buenos Aires주 Colón으로 적어, Entre Ríos주보다 이쪽이 우세하다.
  4. 2024 Brenno Marques: 노트 표 (AR)는 대표지(부에노스아이레스) 기준으로는 맞으나, 본인 국적/출신은 추가 확인이 필요하다.
  5. 2020년: 노트 서술대로 '우승자 없음'이 아니라 온라인 인기투표 대회가 있었고, 1–5위 전체 순위가 확인된다(JSON 포함).
  6. 회차 번호: 2026년이 제24회라는 시정부 발표와 2003=1회 계산이 맞아, 2020 온라인을 포함해 세는 방식이 공식 회차와 일치한다.

## 남은 재확인 권장 항목

- 2017 에세나리오 5위(Daniel Boujón & Agustina Piaggio): 지역 보도의 '5위' 기록을 삐스따 5위와 대조해 에세나리오로 판단했다. 공식 점수표로 재확인 권장.
- 2021 에세나리오 5위 Pedro Zamin & Florencia Méndez 출신지(자료가 잘려 있음).
- 2026 삐스따 2위 Rodrigo Palacios & Indira Hiayes의 대표지 표기(Zurich 거주 보도 있음).
- 초기(2003–2008) 미확인 4·5위는 당시 시정부 공식 결과 PDF나 신문 아카이브에서만 찾을 수 있을 가능성이 크다.
