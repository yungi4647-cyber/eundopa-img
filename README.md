# eundopa-img

은도파 상품 이미지 호스팅용 공개 저장소입니다. 상세페이지 HTML·대량등록 엑셀에서 쓰는 이미지 직링크의 원본입니다.

## 직링크 형식

- CDN (기본): `https://cdn.jsdelivr.net/gh/yungi4647-cyber/eundopa-img@main/<경로>`
- 원본: `https://raw.githubusercontent.com/yungi4647-cyber/eundopa-img/main/<경로>`

두 주소 모두 같은 파일을 같은 바이트로 제공합니다. 캐시는 CDN 7일 / 원본 5분.

## 경로 규칙

| 경로 | 내용 |
| --- | --- |
| `ali/{관리ID}_{알리상품코드}/main_01.jpg` | 알리 38건 대표이미지 |
| `ali/{관리ID}_{알리상품코드}/detail_01.jpg …` | 알리 38건 상세이미지 |
| `taobao/{타오바오ID}/main_01.jpg …` | 타오바오 원상품 정리 대표이미지 (같은 ID를 쓰는 여러 11번가 상품이 공유) |
| `taobao/{타오바오ID}/detail_01.jpg …` | 타오바오 원상품 정리 상세이미지 |
| `common/1-top_notice.png` `2-bottom_notice.png` | 상세페이지 상·하단 공지 (타오바오) |
| `common/3-top_notice.png` `4-bottom_notice.png` | 상세페이지 상·하단 공지 (알리) |

`1-top`과 `3-top`, `2-bottom`과 `4-bottom`은 같은 이미지입니다(파일명만 다름).

## 이미지 교체 시 주의

- 같은 경로의 파일을 바꿔 커밋하면 URL은 그대로이고 내용만 갱신됩니다(원본 5분, CDN 최대 12시간 뒤 반영).
- 파일명을 바꾸면 이미 등록한 상세페이지·엑셀의 링크가 깨집니다. 이름은 그대로 두세요.
- 단일 파일 100MB, 저장소 1GB 제한이 있습니다.
