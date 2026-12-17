# 부서 포털 (Product & Service Guide)

제품 소개, 예상 견적 계산, FAQ, 자료실을 한 페이지에 모은 정적 웹 포털입니다. 별도 서버나 설치 없이 동작합니다.

## 폴더 구성

```
index.html          포털 본체 (HTML/CSS/JS 한 파일)
files/              자료실에 올릴 PDF·Word 파일 보관 폴더
  customer-support-guide.pdf   고객지원 안내서
  product-service-guide.pdf    제품·서비스 소개서
이전버전/
  portal-v2-woori.html         변경 전 원본(부서포털_v2_우리부서포털) 사본
README.md           이 문서
```

- 파일명은 영문 소문자와 하이픈만 사용합니다. (예: `product-brochure.pdf`)

## 실행 방법

1. `index.html`을 더블클릭하면 브라우저에서 열립니다.
2. 사내 웹서버나 공유 드라이브에 올릴 때는 `index.html`과 `files/` 폴더를 같은 위치에 함께 두세요.

## 화면별 사용법

| 메뉴 | 사용법 |
|---|---|
| 홈 | 상단 버튼으로 제품 소개·견적 계산기로 바로 이동합니다. |
| 제품 소개 | 대표 제품 3종(프리미엄 타일, 스마트 위생기구 세트, 고단열 패널)의 특징과 단가를 확인합니다. |
| 견적 계산기 | 제품을 고르고 수량을 입력하거나 +/− 버튼(10단위)을 누르면 예상 금액이 바로 계산됩니다. |
| FAQ | 상단 탭(전체·제품·가격·배송·지원)으로 분류를 고르고, 질문을 눌러 답변을 펼칩니다. |
| 자료실 | 각 카드의 "다운로드" 버튼으로 자료를 받습니다. |

상단 메뉴는 스크롤 위치에 따라 현재 구역이 강조되며, 모바일에서는 ☰ 버튼으로 메뉴를 엽니다.

### 견적 계산 기준

- 수량 할인: 100 이상 5%, 500 이상 10%, 1,000 이상 15%
- 공급가액에 부가세 10%를 더해 예상 합계를 표시합니다.
- 참고용 금액이며, 실제 견적은 현장 조건·물량·납품 일정에 따라 달라질 수 있습니다.

## 내용 수정 방법

`index.html`을 메모장이나 VS Code로 열어 수정합니다.

- **제품·단가**: `id="products"` 구역의 카드 내용과, `id="prod"` 선택 목록의 `value`(단가)를 함께 바꿔야 계산기에 반영됩니다.
- **할인율**: 스크립트의 `rate` 계산식과 계산기 안내 문구(`class="hint"`)를 함께 수정합니다.
- **FAQ**: `class="faq-item"` 한 줄이 질문 하나입니다. `data-c` 값이 탭 분류와 같아야 합니다.

## 자료실 파일 추가하기

자료실은 `files/` 폴더의 파일을 목록(파일명·설명·용량·다운로드 버튼)으로 보여 주며, 링크는 `files/파일명` 상대 경로입니다. `download` 속성 덕분에 PDF도 새 창 없이 바로 저장되고, 저장 이름은 한글(`download="…"` 값)로 지정됩니다. 파일을 추가하려면 다음과 같이 합니다.

1. 파일을 `files/` 폴더에 넣습니다. (영문 소문자·하이픈, 예: `tile-catalog.pdf`)
2. `index.html`의 `class="file-list"` 안에서 `file-row` 블록을 복사해 파일명·설명·용량·링크를 바꿉니다.

```html
<div class="file-row" role="listitem">
  <div class="ext">PDF</div>
  <div class="file-info"><h3>tile-catalog.pdf</h3><p>타일 카탈로그 – 규격, 색상, 시공 가이드</p></div>
  <div class="file-size">300 KB</div>
  <a class="btn" href="files/tile-catalog.pdf" download="타일_카탈로그.pdf">다운로드</a>
</div>
```

## 이전 버전 복원

문제가 생기면 `이전버전/portal-v2-woori.html`을 `index.html`로 복사해 되돌릴 수 있습니다.
