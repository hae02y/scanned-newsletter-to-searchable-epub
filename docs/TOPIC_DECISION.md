# 스캔한 소식지를 검색 가능한 EPUB으로

**선정 주제는 calibre 9.20으로 종이 소식지의 스캔본을 검색하고 글자 크기를 바꿔 읽을 수 있는 EPUB으로 만드는 방법이다.** 독자는 지난 호를 정리해 회원에게 다시 나눠 주려는 소식지 편집자다. 기준일은 **2026년 12월 7일(Asia/Seoul)**이며, 조사 기간은 **2026년 11월 24일~12월 7일**로 양 끝 날짜를 포함한다.

## 최근 기술 후보 세 가지

날짜는 각 출처가 표시한 발행일이다. 공식 발표에서 바뀐 기능을 확인하고, 제품팀과 별개로 독자가 남긴 질문이나 실무자가 공개한 사용 기록에서 관심의 근거를 찾았다.

| 후보 | 날짜가 확인되는 공식 발표 | 별도 관심 신호 | 책으로 다룰 때의 판단 |
| --- | --- | --- | --- |
| **calibre 9.20의 스캔 PDF 변환** | 12월 4일, calibre가 OCRmyPDF 등으로 만든 스캔본의 보이지 않는 텍스트 층을 읽도록 PDF 입력을 개선했다. 페이지마다 한 장의 이미지로 옮기는 방식도 추가했다. [calibre 9.20 변경 내역](https://calibre-ebook.com/whats-new) | 11월 28일, Kobo 독자는 오래된 PDF를 calibre로 변환한 뒤 문장이 어색하게 이어지고 그림 위치가 달라진다고 질문했다. 12월 4일에는 독립 개발자가 스캔 PDF용 calibre OCR 플러그인 1.20.0을 공개했다. [독자의 질문](https://www.reddit.com/r/ebooks/comments/1y7ltat/does_anyone_else_struggle_with_ebook_formatting/) · [플러그인 릴리스](https://github.com/andriusval/calibre-pdf-ocr/releases/tag/v1.20.0) | 소식지 한 호로 검색, 문단 순서, 그림 설명을 원본과 대조할 수 있다. |
| **Aurora PostgreSQL 브랜치에서 스키마 변경 연습** | 12월 2일, AWS가 데이터베이스의 격리된 복사본에서 변경을 시험하는 브랜치 기능을 프리뷰로 발표했다. 대상은 Aurora PostgreSQL 17 이상이며 세 리전에서 제공한다. [AWS 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/) | 12월 4일, Classmethod의 엔지니어가 제조 현장을 본뜬 샘플 데이터로 브랜치를 만들고 열 추가와 데이터 변경을 연습한 과정을 공개했다. [실습 기록](https://dev.classmethod.jp/articles/aurora-postgresql-database-branching/) | 배포 전 마이그레이션을 검토하는 개발자에게 적합하다. 같은 실습을 하려면 지원 리전의 클러스터와 권한이 필요하다. |
| **Amazon Athena에서 DuckDB SQL로 Parquet 조회** | 12월 1일, AWS가 Athena의 DuckDB 엔진 프리뷰를 발표했다. DuckDB SQL을 지원하며 쿼리의 크기와 복잡도에 따라 작업을 분산한다. [Athena 릴리스 노트](https://docs.aws.amazon.com/us_en/athena/latest/ug/release-notes.html) | 12월 2일, Classmethod의 다른 엔지니어가 도쿄 리전에서 DuckDB 작업 그룹을 만들고 S3의 Parquet 파일에 `GROUP BY ALL`과 `QUALIFY`를 적용한 결과를 공개했다. [SQL과 실행 결과](https://dev.classmethod.jp/articles/athena-duckdb-engine-preview/) | S3에 분석 자료를 둔 팀에 적합하다. 파일을 SQL로 읽고 집계하는 도입부는 기존 저서 《덕DB로 읽는 월말 매출》과 겹친다. |

## calibre를 고른 이유와 실습의 기준

소식지에 실린 행사 이름을 휴대전화에서 찾고, 글자를 키웠을 때 바로 다음 문장까지 읽을 수 있어야 한다. 페이지가 사진 한 장이면 인쇄 모양은 보존되지만 본문 검색과 글자 크기 조절은 할 수 없다. 9.20에서 편집자가 활용할 수 있는 변화는 **이미 준비한 OCR 텍스트 층을 EPUB 본문으로 가져오는 것**이다. 사진만 있는 스캔본은 먼저 문자 인식(OCR)을 거쳐야 하며, 인식한 글자는 지면에 찍힌 글자와 다를 수 있다. [calibre 공식 변환 설명서](https://manual.calibre-ebook.com/conversion.html#convert-pdf-documents)

책에서는 직접 만든 짧은 소식지를 예제로 삼는다. 독자는 원본에서 행사명 하나, 두 단에 걸친 문단 하나, 사진 설명 하나를 고른다. EPUB에서 행사명을 검색하고, 글자를 키운 뒤 문단의 앞뒤와 사진 설명이 원래 순서로 읽히는지 확인한다. 빠진 글자나 그림은 원본과 대조해 고친다. 두 AWS 후보는 지원 리전과 계정 권한을 갖춰야 핵심 기능을 체험할 수 있다. 이 주제는 편집자가 자기 컴퓨터와 원본 지면만으로 변환 결과가 쓸 만한지 판단할 수 있어 선정했다.

## 기존 제목과의 대조

위키독스의 저자 서가와 GitHub의 같은 저자 공개 저장소를 조회했다. 《덕DB로 읽는 월말 매출》과 《업무용 파이썬, 실행 전에 ty로 점검하기》는 두 곳에서 제목을 대조했다. 최근 작업 사본에서 선정한 Krita 브러시 공유, Clipstral 행사 사진 검색도 함께 확인했다. 조회한 저자 목록과 작업 사본에서 스캔 소식지의 EPUB 변환을 다룬 제목은 발견하지 못했다. [위키독스 저자 서가](https://wikidocs.net/profile/info/book/39209) · [GitHub 공개 저장소](https://github.com/hae02y?tab=repositories) · [덕DB 책 README](https://github.com/hae02y/duckdb-month-end-sales#readme) · [ty 책 README](https://github.com/hae02y/python-ty-before-you-run#readme)

다른 저자의 위키독스 책 《생산성 앱 활용 팁》에도 calibre로 기존 전자책을 가져오는 절이 있다. 이번 책의 범위는 스캔본의 문자 인식 상태를 판별하는 데서 시작해, 변환한 소식지에서 독자가 본문을 찾고 순서대로 읽을 수 있는지 확인하는 데까지다. [《생산성 앱 활용 팁》의 calibre 절](https://wikidocs.net/156457)
