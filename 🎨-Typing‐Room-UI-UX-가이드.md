
# 🎨 Typing-Room UI/UX 가이드: 2026 트렌드 활용법

이 문서는 **AI Studio**를 활용하여 Typing-Room에 최신 디자인 트렌드인 **나이브 디자인, 트린켓, 키드코어** 등을 효과적으로 적용하는 방법을 가이드합니다.

## 0. 공통 UI 컴포넌트 (`src/shared/ui/`)

새 UI를 만들 때 먼저 아래 컴포넌트를 확인한다. **없을 때만 새로 만든다.**

| 컴포넌트 | import | 주요 props |
|----------|--------|------------|
| `Button` | `@/shared/ui` | `variant` (primary/secondary/danger/ghost/dark), `size`, `isTab`+`isActive` |
| `Input` | `@/shared/ui` | `icon`, `rightIcon`, `error`, `errorMsg`, forwardRef 지원 |
| `NoData` | `@/shared/ui` | `emoji`, `message`, `description` |
| `Pagination` | `@/shared/ui` | `currentPage`, `totalPages`, `onPageChange` |
| `Modal` | `@/shared/ui` | `modal.alert()` / `modal.confirm()` / `modal.danger()` / `modal.custom()` |

### Modal 사용 예시
```ts
// 명령형 (어디서든)
const confirmed = await modal.danger('삭제할까요?', {
  emoji: '🗑️', title: '확인', confirmText: '삭제', cancelText: '취소'
});

// 선언형 (컴포넌트 안)
const { open, close } = useModal();
```

### 컴포넌트 우선순위
`shared/ui` → `shadcn/ui` → `tailwind-variants(tv())`

---

## 1. AI Studio 기반 '치트키' 워크플로우
가장 높은 퀄리티의 UI 코드를 얻는 비결은 단순히 텍스트만 입력하는 것이 아니라, **시각적 가이드(비디오)를 프롬프트에 직접 포함**하는 것입니다.

1.  **도구 접속:** [[Google AI Studio](https://aistudio.google.com/)](https://aistudio.google.com/)에 접속합니다.
2.  **비디오 첨부:** 프롬프트 창에 [[2026 Graphic Design Trends 영상](https://youtu.be/OcOQQlfDVsI)](https://youtu.be/OcOQQlfDVsI)을 추가합니다.
3.  **컨텍스트 제공:** 현재 작업 중인 `tailwind.config.ts` 파일 내용과 현재 UI 스크린샷을 업로드하여 스타일 일관성을 유지합니다.
4.  **프롬프트 실행:** 아래 섹션의 트렌드별 프롬프트를 복사하여 입력합니다.

## 2. 페이지별 핵심 디자인 전략

### A. 메인 페이지: '타입 콜라주' & '디스토티드 포트레이트'
기존의 정갈한 디자인에 에너지를 더하기 위해 텍스트와 캐릭터를 의도적으로 왜곡합니다.
*   **타입 콜라주:** 글자를 늘리거나(Stretched), 겹치고(Overlapping), 왜곡된(Warped) 형태로 배치하여 텍스트가 디자인의 주인공이 되게 합니다.
*   **디스토티드 포트레이트:** 현재의 펭귄과 곰 캐릭터의 이목구비를 익살스럽게 확대하거나 왜곡하여 강렬한 기억을 남기는 '기괴한 유머'를 부여합니다.

### B. 키보드 스토어: '트린켓' & '키드코어'
사용자가 상품을 구매하는 것이 아니라 **'장난감을 수집하는 경험'**을 하도록 설계합니다.
*   **트린켓(Trinket) 레이아웃:** 3D 키보드 모델을 배경에서 분리된 **컷아웃(Cutout)** 형태로 만들고, 박물관 표본처럼 **인덱스 그리드(Index Grid)**에 배치합니다.
*   **키드코어(Kidcore) 질감:** 모든 상품 카드에 **반짝이는 플라스틱 패키지(Glossy/Plastic shine)** 질감을 입히고, **스타버스트 배경**과 **스티커 스타일**의 UI 요소를 활용합니다.

### C. 사운드 상품: '시그널 그래픽'
보이지 않는 소리를 90년대 MTV 감성의 화려한 그래픽으로 시각화합니다.
*   **시각 효과:** 소리의 파형에 따라 꿈틀거리는 **3D 구체(Orbs)나 튜브(Tubes)**를 활용합니다.
*   **컬러:** 하이퍼 새튜레이티드(고채도) 네온 컬러와 일렉트릭 팔레트를 사용합니다.

## 3. 팀 공유용 실전 프롬프트 (Copy & Paste)

### [스토어 페이지 요청 시]
> "첨부된 영상의 **'키드코어'**와 **'트린켓 디자인'** 스타일을 결합해서 스토어를 짜줘. 키보드는 **장난감 패키지** 속에 든 것처럼 **플라스틱 광택**을 내고, 전체 레이아웃은 **인덱스 그리드**를 써서 수집품 카탈로그처럼 보여줘. 버튼은 **프루티거 애로우** 스타일의 투명한 유리 질감으로 만들어줘."

### [메인 페이지 고도화 요청 시]
> "현재 디자인에 **'타입 콜라주'**와 **'디스토티드 포트레이트'** 트렌드를 적용해줘. 메인 타이포그래피를 **과감하게 겹치고 왜곡**해서 에너지 넘치게 만들고, 캐릭터들은 **카리카추어처럼 이목구비를 왜곡**해서 힙하고 유머러스한 느낌을 줘."

## 4. 참고 자료
*   **영상 링크:** [[2026 Graphic Design Trends](https://youtu.be/OcOQQlfDVsI)](https://youtu.be/OcOQQlfDVsI)
*   **스타일 키워드:** 나이브 디자인, 트린켓, 시그널 그래픽, 키드코어, 프루티거 애로우.

---

**Tip:** 2026년 디자인의 핵심은 **'완벽함'보다는 '개성 있는 불완전함'**입니다. AI가 제안하는 파격적인 레이아웃을 두려워하지 말고 시도해 보세요!

---

# ⭐ 주요 10대 디자인 트렌드

<img width="880" height="473" alt="image" src="https://github.com/user-attachments/assets/d14dcecd-5cd2-4c89-9684-ced4b45b54b5" />

*   **나이브 디자인 (Naive Design):** 어린이의 낙서나 서툰 그림체에서 영감을 얻은 스타일입니다. 전문적인 디자인 맥락에 흔들리는 손글씨, 고르지 않은 모양, 단순한 낙서 등을 결합하여 완벽함보다는 정서적 유대감과 유머를 강조합니다.

<img width="890" height="482" alt="image" src="https://github.com/user-attachments/assets/049bdcb1-c414-4623-a64c-1186454a14eb" />
<img width="932" height="526" alt="image" src="https://github.com/user-attachments/assets/c88b178d-312d-4a7a-be37-b45f6f21ff49" />

*   **트린켓 디자인 (Trinket Design):** '수집품 카탈로그' 또는 '인덱스 디자인'으로도 불립니다. 사물들을 마치 아카이브의 표본처럼 평면 배경 위에 격자(Grid) 형태로 배치하며, 각 사물에 번호를 매기거나 라벨을 붙이기도 합니다.

*   **그레이니 블러 (Grainy Blur - 메가 트렌드):** 질감이 있는 입자(Grain)와 부드러운 블러를 활용하며 4가지 하위 스타일로 나뉩니다.

<img width="890" height="487" alt="image" src="https://github.com/user-attachments/assets/59914af7-7047-4003-97e5-efa4d2361c95" />

*   **그래디언트 레이아웃:** 큰 그래디언트 영역을 레이아웃의 구조적 블록으로 사용합니다.

<img width="885" height="471" alt="image" src="https://github.com/user-attachments/assets/164f7476-4105-46d5-89b1-b039a00480ce" />

*   **퍼지 그래디언트 생명체:** 그래디언트를 활용해 반은 인형 같고 반은 사이키델릭한 귀여운 캐릭터를 만듭니다.
<img width="893" height="479" alt="image" src="https://github.com/user-attachments/assets/319d8899-3ea4-4804-b598-d571bcbda7bf" />

*   **애시드 블러 (Acid Blur):** 손으로 만든 듯한 거친 스프레이 질감과 강렬한 네온 컬러를 사용합니다.

<img width="894" height="498" alt="image" src="https://github.com/user-attachments/assets/5388a97a-d8cd-4308-954f-b40a01926625" />

*   **에테리얼 플로럴:** 꽃 이미지가 파스텔톤 그래디언트로 녹아드는 듯한 몽환적인 스타일입니다.

<img width="897" height="491" alt="image" src="https://github.com/user-attachments/assets/ddcbac84-3651-4ce6-ad8c-afb2a8d1db75" />

*   **타입 콜라주 (Type Collage):** 타이포그래피가 디자인의 주인공이 되는 스타일입니다. 글자를 늘리거나 왜곡하고 서로 겹쳐서 레이아웃을 압도하며, 가독성보다 에너지와 리듬감을 중시합니다.

<img width="905" height="514" alt="image" src="https://github.com/user-attachments/assets/42bbacd6-88be-478e-9f87-948db3cd2ec6" />

*   **펑크 그런지 (Punk Grunge):** 90년대 DIY 문화와 복사기(Xerox) 질감을 재현합니다. 거친 콜라주, 낙서, 왜곡된 폰트를 사용하여 정제되지 않은 반항적인 에너지를 전달합니다.

<img width="896" height="479" alt="image" src="https://github.com/user-attachments/assets/8745547d-5072-4d47-8c81-66f26930ff36" />

*   **시그널 그래픽 (Signal Graphic):** 80-90년대 MTV 전성기의 실험적 모션 디자인에서 영감을 받았습니다. 폭발하는 로고, 투박한 3D 오브젝트(구체, 튜브), 초고채도의 전자기적 컬러 팔레트가 특징입니다.

<img width="876" height="472" alt="image" src="https://github.com/user-attachments/assets/d933a5de-3bc0-49da-ba77-595c7141b261" />


*   **블루프린트 디자인 (Blueprint Design):** 설계도, 특허 도면, 건축 계획서의 시각 언어를 차용합니다. 정교한 선화, 주석, 모눈종이 그리드, 모노스페이스 폰트를 사용해 공학적인 느낌을 줍니다.

<img width="908" height="475" alt="image" src="https://github.com/user-attachments/assets/b8bf1c43-366c-421f-8652-73f18c4056a5" />

*   **디스토티드 포트레이트 (Distorted Portrait):** 인물의 얼굴이나 신체를 기괴하게 늘리거나 왜곡하여 surreal(초현실적)하거나 유머러스한 느낌을 줍니다. 캐리커처와 디지털 필터 감성이 섞인 기억에 남는 비주얼을 만듭니다.

<img width="891" height="461" alt="image" src="https://github.com/user-attachments/assets/e00c6e27-1b7d-460f-b3c9-b3d020472d20" />

*   **퓨처 미디벌 (Future Medieval):** 중세의 미학(블랙레터 서체, 기사, 고서 테두리)과 현대적인 디지털 질감 및 AI 패턴을 결합합니다. 과거의 신비주의를 통해 미래를 상상하는 독특한 분위기를 자아냅니다.

<img width="893" height="487" alt="image" src="https://github.com/user-attachments/assets/230d696a-e7fe-4760-b71c-7471f11b1ff1" />

*   **감시 디자인 (Surveillance Design):** CCTV 오버레이, 생체 인식 스캔, 적외선 팔레트 등 통제 시스템의 시각적 요소를 활용합니다. 타임스탬프, 데이터 그리드, 저해상도 픽셀 왜곡을 통해 기계가 보는 듯한 미래적인 느낌을 줍니다.

### 2. 라이징 트렌드 (Honorable Mentions)

<img width="872" height="455" alt="image" src="https://github.com/user-attachments/assets/c550a0a5-3376-4946-adf5-612c2e674a00" />

<img width="906" height="490" alt="image" src="https://github.com/user-attachments/assets/2252c6b2-a2f1-41a1-8f71-722022080ec3" />

*   **키드코어 (Kidcore):** 90년대 장난감 문화(다마고치, 스티커 팩 등)의 폭발적인 에너지를 재현합니다. 스타버스트 배경, 버블 폰트, 반짝이는 플라스틱 질감 등 화려하고 압도적인 즐거움을 강조합니다.

<img width="877" height="466" alt="image" src="https://github.com/user-attachments/assets/da848a16-7e48-4baf-8cc6-7782ce5f92bd" />

*   **AI 추상화 (AI Abstract Art):** AI가 생성하는 특유의 기괴하고 결함 있는(glitchy) 품질을 의도적으로 드러냅니다. 왜곡된 해부학적 구조와 엉킨 형태 등 기계적인 불완전함을 예술적 요소로 활용합니다.

<img width="850" height="469" alt="image" src="https://github.com/user-attachments/assets/8560854c-9fff-4db8-9272-f558104e675f" />

*   **프루티거 애로우 (Frutiger Arrow):** 2000년대 초반의 낙관적인 미래주의 디자인(Windows Vista 등)을 재현합니다. 유리 질감의 버튼, 반투명한 UI 레이어, 그리고 푸른 하늘과 물 같은 자연 요소가 기술과 공존하는 유토피아적 감성입니다.

이 트렌드들은 현대의 **깨끗하고 미니멀한 디자인에 대한 반작용**으로, 더욱 **인간적이고, 유머러스하며, 때로는 혼란스러운 에너지**를 지향하고 있습니다.
---

## 테마 시스템

### 핵심 개념

**테마 = 소리 + 키보드 스타일 + 배경 데코**

스토어에서 유저가 고르는 건 "소리(테마)"이다. 소리를 선택하면 키보드 색상과 배경 데코가 함께 적용된다.

### 현재 테마 목록

| slug | 이름 | 배경 데코 |
|------|------|----------|
| duzzoncu | 두쫀쿠 | character.png |
| honey | 허니 | bear.png, bee.png |
| pudding | 푸딩 | girl.png, pudding.png |
| ice | 아이스 | snowflake.png, penguin-1/2.png |

### 에셋 구조

```
public/deco/{slug}/   — 배경 데코 PNG
public/sounds/{slug}/ — 소리 WAV
```

### 배경 데코 컴포넌트

- 위치: `src/features/screen/ui/DecoBg.tsx`
- `DECO_MAP` 객체에 테마별 이미지 경로 + 위치/크기/투명도 정의
- `pointer-events-none fixed inset-0 -z-10 overflow-hidden hidden lg:block`
- PC(lg+)에서만 표시, 모바일에서는 숨김

### 스토어

- `useUnlockStore`의 `activeThemeId` 하나로 관리
- 키보드/소리 탭 없이 **테마 단일 목록**
