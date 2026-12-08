# 《스캔한 소식지를 검색 가능한 EPUB으로》 출처 대장

기준일은 2026-12-07(Asia/Seoul)이다. PDF 입력 기능은 calibre 9.20.0의 릴리스 기록, 문자 인식 옵션은 OCRmyPDF 17.15.1 공식 설명서를 기준으로 삼았다. 장 번호는 링크가 실린 위치다. calibre의 버전 태그는 해당 릴리스를 가리키며, OCRmyPDF의 `latest` 링크는 이후 버전의 설명으로 바뀔 수 있다. ‘소개’는 책의 README, 00은 서문이다. [책 소개](../README.md) · [목차](../TOC.md)

## 스캔에서 글자를 꺼내는 근거

| 인용 위치 | 본문에 적용한 내용 | 공식 출처 |
| --- | --- | --- |
| 소개·00·01·05 | calibre 9.20.0에서 OCR 프로그램이 PDF에 덧입힌 보이지 않는 텍스트를 본문으로 가져오는 기능을 확인한다. | [calibre 9.20.0 변경 내역](https://raw.githubusercontent.com/kovidgoyal/calibre/v9.20.0/Changelog.txt) |
| 소개·05·08 | 보이는 문자 500자 이하, 숨은 문자 수가 보이는 문자 수의 세 배를 초과하는 면을 고른다. 그중 이미지 면적의 합이 지면 면적의 절반 이상인 면에서 이미지 추출을 생략한다. | [calibre 9.20.0 PDF 입력의 면별 판정 구현](https://github.com/kovidgoyal/calibre/blob/v9.20.0/src/calibre/ebooks/pdf/pdftohtml.py#L52-L96) |
| 소개·01·05·06·07 | PDF의 위치 정보에서 문단을 추정하는 방식과 다단 지면·머리말·꼬리말 처리의 한계를 설명한다. | [PDF 변환 설명서](https://manual.calibre-ebook.com/conversion.html#convert-pdf-documents) |
| 00·01·02·03·06 | 스캔에 보이는 인쇄 글자와 OCR이 PDF에 덧입힌 텍스트 층을 구분한다. | [OCRmyPDF의 문자 인식 소개](https://ocrmypdf.readthedocs.io/en/latest/introduction.html) |
| 02 | 데스크톱 Chrome은 스캔 PDF를 기기에서 인식할 수 있으므로 뷰어의 검색 결과와 파일 추출값을 따로 확인한다. | [Chrome에서 스캔 PDF 다루기](https://support.google.com/chrome/answer/16215622?co=GENIE.Platform%3DDesktop&hl=ko) |
| 02·04 | 시작·끝 페이지를 지정해 표본을 추출하고 물리적 배치 보존 옵션으로 단을 비교한다. | [pdftotext 사용 설명서](https://manpages.debian.org/trixie/poppler-utils/pdftotext.1.en.html) |
| 02 | macOS에서 텍스트 추출 도구가 포함된 Poppler를 설치한다. | [Homebrew의 Poppler 패키지](https://formulae.brew.sh/formula/poppler) |
| 02 | 사이드카에는 그 실행에서 인식한 텍스트가 담긴다. 면별 판정에는 입력 PDF에서 꺼낸 글을 쓴다. | [OCRmyPDF의 사이드카와 PDF 전체 텍스트 추출 안내](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html#produce-pdf-and-text-file-containing-ocr-text) |

## 언어 준비와 면별 OCR

| 인용 위치 | 본문에 적용한 내용 | 공식 출처 |
| --- | --- | --- |
| 03 | 운영체제에 맞는 설치 경로를 고르고 인식기가 사용할 언어 자료를 추가한다. | [OCRmyPDF 운영체제별 설치 안내](https://ocrmypdf.readthedocs.io/en/latest/installation.html) · [추가 언어 데이터 설치 안내](https://ocrmypdf.readthedocs.io/en/latest/languages.html) |
| 03 | Homebrew와 Debian의 패키지 목록에서 설치할 추가 언어 자료의 이름을 찾는다. | [Homebrew 추가 언어 패키지](https://formulae.brew.sh/formula/tesseract-lang) · [Debian 한국어 데이터](https://packages.debian.org/en/trixie/tesseract-ocr-kor) · [Debian 영어 데이터](https://packages.debian.org/trixie/tesseract-ocr-eng) |
| 03 | 한국어와 영어 코드를 확인하고 한영 혼용 지면은 두 언어를 더하기 기호로 연결한다. | [Tesseract의 언어 코드 목록](https://tesseract-ocr.github.io/tessdoc/Data-Files-in-different-versions.html) · [OCRmyPDF의 인식 언어 지정](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html#ocr-languages-other-than-english) |
| 03 | Windows에 보이는 작업 폴더를 WSL에서 여는 경로를 확인한다. | [Microsoft의 WSL 파일 경로 설명](https://learn.microsoft.com/en-us/windows/wsl/filesystems) |
| 03 | Tesseract 실행 버전과 인식기가 찾을 수 있는 언어 목록을 조회한다. | [Tesseract 명령 설명서](https://github.com/tesseract-ocr/tesseract/blob/main/doc/tesseract.1.asc) |
| 04 | PDF 첫 장부터 센 순번으로 대상 면을 고른다. 출력 형식과 최적화는 파일 전체에 영향을 준다. | [OCRmyPDF의 언어 지정과 페이지 선택](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html) · [OCRmyPDF의 특정 면 처리 예제](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html#process-only-certain-pages) |
| 02·04 | 기본 모드는 기존 글자를 발견하면 중단할 수 있고 skip은 해당 면 전체를 건너뛴다. redo는 식별한 기존 OCR을 제거하고 보이는 글자를 인식용 이미지에서 가린 뒤 그림 속 본문을 읽는다. | [OCRmyPDF의 기존 텍스트 처리 방식](https://ocrmypdf.readthedocs.io/en/latest/advanced.html#when-ocr-is-skipped) · [OCRmyPDF의 재인식 설명](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html#redo-existing-ocr) · [OCRmyPDF 17의 모드와 이전 옵션](https://ocrmypdf.readthedocs.io/en/latest/advanced.html#ocr-processing-mode) |
| 04 | 옆으로 돌아간 면의 방향 판별과 조금 비뚤어진 줄의 기울기 보정을 구분한다. | [OCRmyPDF의 회전과 미세 기울기 설명](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html#correct-page-rotation) |

## 초벌본과 기사 교정

| 인용 위치 | 본문에 적용한 내용 | 공식 출처 |
| --- | --- | --- |
| 05 | 라이브러리에 입력 사본을 추가하고 변환한 형식을 선택해 작업 폴더로 내보낸다. | [calibre의 책 추가와 라이브러리 동작](https://manual.calibre-ebook.com/gui.html) |
| 05 | PDF 입력 엔진과 EPUB 출력 버전을 각각 지정한다. 본문을 읽는 엔진을 택하고 출력은 EPUB 3으로 설정한다. | [calibre 변환 옵션의 PDF 입력 절](https://manual.calibre-ebook.com/generated/en/ebook-convert.html#pdf-input-options) · [calibre의 EPUB 출력 버전 옵션](https://manual.calibre-ebook.com/generated/en/ebook-convert.html#epub-output-options) · [calibre의 ebook-convert 명령 설명](https://manual.calibre-ebook.com/generated/en/ebook-convert.html) |
| 05 | 컨테이너가 가리키는 패키지 문서에서 EPUB 버전을 확인한다. | [W3C EPUB 3.3의 컨테이너와 패키지 문서 규격](https://www.w3.org/TR/epub-33/) |
| 06 | 강조 태그가 사이에 있는 구절은 마크업을 무시하는 찾기로 찾을 수 있다. | [calibre 책 편집기의 본문 검색](https://manual.calibre-ebook.com/edit.html#search-ignoring-html-tags) |
| 05·07·08 | 편집 창과 미리보기에서 복원한 문단의 위치를 확인하고 원래 사진 파일을 책에 가져온다. | [calibre 책 편집기의 본문 편집과 미리보기](https://manual.calibre-ebook.com/edit.html) |
| 07·09 | 패키지 스파인에 기록된 문서 순서와 한 문서 안에서 문단이 이어지는 순서를 구별한다. | [W3C EPUB 3.3의 스파인 규정](https://www.w3.org/TR/epub-33/#sec-spine-elem) |
| 07 | 기사 뒷부분이 다른 곳에 있으면 텍스트 파일의 순서를 조정한다. | [calibre 책 편집기의 파일 순서 변경](https://manual.calibre-ebook.com/edit.html#changing-text-file-order) |
| 08 | 사진과 캡션을 한 묶음으로 나타내는 HTML 요소의 쓰임을 확인한다. | [HTML 표준의 figure와 figcaption](https://html.spec.whatwg.org/multipage/grouping-content.html#the-figure-element) |
| 08 | 문맥에서 사진에만 있는 정보는 대체 텍스트로 전하고, 주변 설명과 완전히 중복되는 경우의 빈 대체 텍스트를 구별한다. | [W3C WAI의 정보성 이미지 안내](https://www.w3.org/WAI/tutorials/images/informative/) · [W3C WAI의 주변 본문과 중복되는 이미지 사례](https://www.w3.org/WAI/tutorials/images/decorative/) |
| 09 | 패키지의 책 제목·언어를 확인하고 기사 제목과 소제목에 문서 구조에 맞는 수준을 준다. | [W3C EPUB 3.3 패키지 메타데이터](https://www.w3.org/TR/epub-33/#sec-metadata-elem) · [W3C WAI의 제목 수준 안내](https://www.w3.org/WAI/tutorials/page-structure/headings/) |
| 09·11 | 탐색 목차의 항목 순서와 링크의 목적지를 대조하고 편집기에서 기사 제목으로 가는 주소를 고친다. | [calibre 책 편집기의 목차 생성과 편집](https://manual.calibre-ebook.com/edit.html#editing-the-table-of-contents) · [탐색 목차의 항목 순서](https://www.w3.org/TR/epub-33/#sec-nav-toc) |

## 작은 화면과 마지막 판정

| 인용 위치 | 본문에 적용한 내용 | 공식 출처 |
| --- | --- | --- |
| 00·05·12 | calibre 뷰어에서 본문 찾기와 글자 크기 변경을 연습한다. 회원의 앱에서 얻은 결과는 해당 환경에서 따로 기록한다. | [calibre 전자책 뷰어 사용 설명서](https://manual.calibre-ebook.com/viewer.html) |
| 06·12 | 뷰어의 기본 포함 검색이 공백과 구두점을 무시하는 조건을 확인한다. PDF에서 옮긴 띄어쓰기는 본문의 실제 표기와도 대조한다. | [calibre 뷰어의 본문 검색 조건](https://manual.calibre-ebook.com/viewer.html#searching-the-text) |
| 09·10 | 목차로 이동하는 동작과 연속 보기·쪽 보기에서 차례로 읽는 동작을 확인한다. | [calibre 뷰어의 책 안 이동](https://manual.calibre-ebook.com/viewer.html#navigating-around-an-e-book) |
| 10·12 | 좁은 폭에서 본문 줄이 다시 배치될 때 글이 잘리거나 두 방향으로 스크롤해야 하는지 살핀다. 320 CSS 픽셀의 기준과 예외를 확인한다. | [W3C WAI의 리플로 기준과 예외](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) |
| 10 | 실시간 CSS에서 적용된 규칙을 찾고, 사진 폭을 담는 공간에 맞추면서 비율을 유지한다. | [calibre 편집기의 실시간 CSS 보기](https://manual.calibre-ebook.com/edit.html#the-live-css-panel) · [W3C WAI의 이미지 폭과 높이 조절 예](https://www.w3.org/WAI/WCAG22/Techniques/css/C37) |
| 11 | EPUBCheck가 다루는 패키지 구조·문법·내부 참조와 사람이 읽어야 판단할 수 있는 내용 오류를 구분한다. | [EPUBCheck가 검사하는 범위](https://www.w3.org/publishing/epubcheck/docs/getting-started/) |
| 11 | 공식 배포본 또는 패키지로 검사기를 준비하고 버전을 조회한 뒤 저장한 EPUB 전체를 검사한다. 실행 안내의 `RSC-001` 예로 줄과 열이 없는 메시지를 읽는다. | [EPUBCheck 설치 안내](https://www.w3.org/publishing/epubcheck/docs/installation/) · [EPUBCheck 실행 예와 결과 읽기](https://www.w3.org/publishing/epubcheck/docs/running/) |
| 11 | 심각도·코드·파일 위치·설명으로 메시지를 읽는다. 심각도는 수정 후 다시 검사할 항목을 정하는 데 쓴다. | [EPUBCheck 메시지의 구성과 심각도](https://www.w3.org/publishing/epubcheck/docs/messages/) |

《느티나무 소식지》의 행사명과 장소, 단 경계의 두 문장, 캡션은 원본 대조표를 쓰는 방법을 보여 주는 가상 예문이다. 독자는 자기 지면에서 읽은 값을 적고, 형식 검사 결과와 앱에서의 독서 결과를 각각 확인한 판본에 연결한다.
