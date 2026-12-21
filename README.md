# 백순덕 (Baek Sundeok) — LangCore Live2D 캐릭터 팩

<p align="center">
  <img src="./characters/baek-sundeok/avatar.png" alt="백순덕 포트레이트" width="220" />
</p>

**백순덕**의 오리지널 캐릭터 설정화([baek-sundeok.png](./baek-sundeok.png))와 설정 시트([baek-sundeok-character-sheet.md](./baek-sundeok-character-sheet.md))로 만든 Zero-SDK WebGL2 Live2D 캐릭터 팩입니다. Nano Banana 3 레이어 분해 워크플로우와 `rigkit`(`schema: 2`) 파이프라인을 거쳐 46개의 네이티브 투명 RGBA 파츠로 정리했습니다.

전통 한복 위에 걸친 흰색 긴 두루마기는 팔 소매와 뒷자락까지 통째로 벗길 수 있는 독립 외투 구조이며, 고양이 귀 니트 모자와 머리 리본 역시 원클릭 소품으로 자유롭게 착탈할 수 있습니다. 두루마기를 벗기면 안쪽 흰 저고리와 좁은 저고리 소매, 보라색 고름, 감색 주름 치마, 허리 노리개가 빈틈없이 드러납니다.

---

## 미리보기

### 원화 · 두루마기 착용 · 두루마기 탈착 비교

<p align="center">
  <img src="./assets/compare_coat_on_off.png" alt="원화, 두루마기 착용, 두루마기 탈착 비교" width="100%" />
</p>

왼쪽부터 원본 설정화, 46파츠 조립본(두루마기 착용), 두루마기 4개 파츠를 끈 내부 한복 차림입니다.

### LangCore Live2D Studio 구동 화면

| 두루마기 착용 (기본) | 두루마기 탈착 (`두루마기 벗기` 프리셋) | 모자 탈착 (`니트 모자` 원클릭 해제) |
| :---: | :---: | :---: |
| ![두루마기 착용 스튜디오 화면](./assets/studio_durumagi_on.png) | ![두루마기 탈착 스튜디오 화면](./assets/studio_durumagi_off.png) | ![모자 탈착 스튜디오 화면](./assets/studio_hat_off.png) |

### 표정 · 입모양 키트 및 모션 검증

| 표정·입모양 6종 (기본 · 아 · 오 · 미소 감은 눈 · 별눈 · 민얼굴) | 극한 고개 회전 · 양팔 반대 스윙 검증 |
| :---: | :---: |
| ![표정 및 입모양 시트](./assets/face_expressions.png) | ![극한 포즈 및 팔 스윙 검증](./assets/studio_motion_qa.png) |

<details>
<summary>모바일 화면(390×844) 표정 시트 여백 확인</summary>
<p align="center">
  <img src="./assets/studio_mobile_emotes.png" alt="모바일 표정 시트 화면" width="320" />
</p>
</details>

---

## 캐릭터 소개

> 전체 설정과 확정·잠정·미정 항목 구분은 [baek-sundeok-character-sheet.md](./baek-sundeok-character-sheet.md)에서 확인할 수 있습니다.

| 항목 | 내용 |
| --- | --- |
| 이름 | 백순덕 (한자 白順德, 잠정) |
| 종족 / 민족 | 한반도 토착 엘프 / 한민족 |
| 출생 / 연령 | 1901년 대한제국 개마고원 인근 산간마을 출생 (2026년 기준 124~125세) |
| 신장 | 143cm |
| 거주 | 서울 가상 주거지역, 현대화 한옥 |
| 직업 | 독립 기술·경영 컨설턴트, 복수 기관 외부 자문위원, 원리기술(PRINCIPIA) 공동창업자·비상임이사 |
| 군 신분 | 대한민국 육군 상비예비군 원사 (HUMINT 특기) |

### 외형과 복식

은발에 은안, 길게 기른 머리를 한쪽으로 모아 사이드테일로 묶었습니다. 작고 앳된 체격이지만 단련된 몸을 갖춘 성인 엘프입니다. 길고 뾰족한 귀는 긴장하거나 기쁠 때 미세하게 움직입니다.

대표 복식은 직접 재봉해 만든 흰색 한복 저고리와 무릎 위 기장의 감색 치마, 그 위에 걸친 흰색 긴 두루마기입니다. 두루마기 앞섶과 넓은 소매 끝에 두른 시안·마젠타 네온 선은 장식 겸 스마트웨어 장치로, 생체 정보와 내부 온습도를 관리하고 AI·스마트폰과 연동됩니다. 머리에는 개인 취향인 고양이 귀 모양 흰색 케이블 니트 모자와 꽃 브로치·보라색 리본 태슬을 맞췄습니다.

### 성격과 이력

온화하고 차분하며 실용적인 성격입니다. 1950년 흥남철수로 가족과 서울에 정착한 뒤 1955년 육군 부사관으로 임관해 30년간 현역으로 복무했고, 전역 뒤에도 상비예비군 원사로 계약 복무를 이어 오고 있습니다. 민간에서는 1970년대 중견 기술기업 원리기술을 공동 창업했습니다. 컴퓨터공학·전기전자공학·경영학·정보보호학·통계학·인공지능 등 정규 학위 8개를 취득하며 연구와 자문 활동을 함께해 왔습니다.

---

## 리깅 및 파츠 구성

### 1. 소매까지 탈착되는 두루마기 구조

두루마기는 몸판 외에 팔에 걸친 넓은 소매와 다리 뒤로 비치는 뒷자락까지 총 4개 레이어로 나눴습니다.

| 파츠 ID | 역할 | 연동 방식 |
| --- | --- | --- |
| `jacket_torso` | 두루마기 앞섶과 매화 무늬 자락 | 호흡에 따른 앞섶 벌어짐, 상체 기울기 및 천 스웨이 |
| `sleeve_R`, `sleeve_L` | 네온 기하학 무늬가 들어간 넓은 두루마기 소매 | 내부 팔(`arm_R`, `arm_L`)과 동일한 어깨 관절 피벗 공유 |
| `skirt_coat_back` | 다리 뒤쪽으로 보이는 두루마기 안감 뒷자락 | `isBackLayer` 후면 깊이 보정 및 치마 연동 스웨이 |

스튜디오 좌측 표정 패널에서 `두루마기 벗기` 버튼을 누르면 위 4개 파츠가 한꺼번에 꺼집니다. 그러면 안쪽에 채색된 흰 저고리(`body_inner`), 좁은 저고리 소매와 맨손(`arm_R`, `arm_L`), 보라색 고름(`bodice_goreum`), 감색 주름 치마(`skirt_pleated`), 노리개(`waist_ribbon`)가 그대로 나타납니다. 우측 레이어 탭에서 각 파츠를 따로 켜고 끌 수도 있습니다.

### 2. 주요 리깅 사양 (46파츠, `schema: 2`)

- **논리 캔버스**: `1080×1440`(3:4 비율) 캔버스에 원본 `864×1152` 파츠를 리샘플링 없이 배치해 모바일 상단 여백을 넉넉히 두었습니다(`eyeY / H = 0.250`).
- **두부·경부 연동**: 턱 아래로 연장한 목(`body_inner`, `16×36` 메쉬)과 `neck_shadow` 스텐실 클리핑, 얼굴 뒤 음영을 누락 픽셀 0.00%로 채운 `back_hair` 덕분에 고개를 크게 돌려도 빈틈이 드러나지 않습니다.
- **일체형 모자 및 원클릭 소품 탈착**: 고양이 귀와 케이블 니트 모자 본체를 하나의 파츠(`headdress_hat`)로 통합해 고개를 기울여도 귀가 분리되지 않습니다. 좌측 패널의 `니트 모자`, `머리 리본` 버튼으로 표정이나 두루마기 상태와 무관하게 한 번에 벗고 쓸 수 있습니다.
- **표정 및 입모양**: 공막 스텐실 클리핑을 적용한 은빛 홍채·이중 하이라이트·별눈 오버레이와 감은 웃음 눈을 넣었습니다. 입은 `mouth_cavity` 스텐실 기반 AIUEO 풀 입 키트(`mouth_tongue`, `mouth_teeth`, `mouth_lip_open`, `mouth_pout`, `mouth_closed`)로 구성했습니다.
- **물리 연동**: 긴 사이드테일(`twintail_L`)의 2단 진자 흔들림, 감색 치마와 허리 노리개(`waist_ribbon`) 스웨이, 엘프 귀(`ear_R`, `ear_L`)의 역방향 시차를 모두 `rig.json` 표준 역할로 구현했습니다.

---

## 사용 방법

### 1. 무배포 GitHub 패키지(`?pkg=`)로 바로 열기

이 저장소를 공개 GitHub 저장소로 올린 뒤 LangCore Live2D Studio 주소 뒤에 `?pkg=<owner>/<repo>`를 붙이면 별도 배포 없이 바로 불러올 수 있습니다.

```text
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=<owner>/baek-sundeok
```

### 2. 로컬 LangCore Live2D Studio에서 실행

`langcore-live2d-studio` 저장소에서 개발 서버를 띄운 뒤 쿼리에 `?char=baek-sundeok`을 지정합니다.

```bash
npm run dev
# 브라우저에서 http://localhost:5173/?char=baek-sundeok 열기
```

파츠 이미지를 수정하고 팩을 다시 빌드하려면 스튜디오 저장소에서 아래 레시피 스크립트를 실행합니다.

```bash
node scripts/recipes/baek-sundeok.recipe.mjs
npm run check:packs
```

---

## 저장소 구조

```text
baek-sundeok/
├── LICENSE                          # CC BY-NC-ND 4.0 라이선스 전문
├── langcore.json                    # ?pkg= 무배포 패키지 매니페스트 (schema: 1)
├── baek-sundeok.png                 # 원본 캐릭터 설정화
├── baek-sundeok-character-sheet.md  # 백순덕 캐릭터 설정 시트
├── master_front.png                 # 864×1152 투명 배경 기준 마스터 시트
├── parts/                           # 46개 전체 캔버스(864×1152) 네이티브 RGBA 원본 파츠
├── characters/baek-sundeok/         # 배포용 캐릭터 팩 (pack.json, rig.json, avatar.png, parts/, LICENSE.md)
├── assets/                          # README 미리보기 이미지 에셋
└── qa/                              # 리깅·뒷머리·표정·스튜디오 QA 검수 산출물
```

---

## 라이선스

이 저장소의 모든 콘텐츠(백순덕의 시각 아트워크, 설정 시트, 분리된 PNG 파츠, 포트레이트 및 전용 리깅 데이터 등)는 별도 합의가 없는 한 **CC BY-NC-ND 4.0 (Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International)** 라이선스를 따릅니다. 전문은 [LICENSE](./LICENSE)에서, 캐릭터 팩 에셋 사용 범위 요약은 [characters/baek-sundeok/LICENSE.md](./characters/baek-sundeok/LICENSE.md)에서 확인할 수 있습니다.
