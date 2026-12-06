# 포트폴리오 편집용 글꼴

다른 Windows 컴퓨터에서도 루트의 기업용 포트폴리오와 서울 제출용 포트폴리오를 편집할 수 있도록, 현재 PPTX에 사용된 정적 TTF 네 종류를 보관합니다.

2026년 11월 27일 네이버 공식 배포 ZIP과 작업 PC에 설치된 글꼴을 대조했습니다. 아래 네 파일은 공식 배포본 및 설치된 파일과 바이트 단위로 동일하며, 파일을 수정하거나 이름을 변경하지 않았습니다. 글꼴 버전은 모두 1.000입니다.

## 포함된 파일

| 파일 | PowerPoint에서 사용하는 글꼴 이름 | 영문 이름 |
| --- | --- | --- |
| `NanumSquareNeo-bRg.ttf` | 나눔스퀘어 네오 Regular | NanumSquare Neo Regular |
| `NanumSquareNeo-cBd.ttf` | 나눔스퀘어 네오 Bold | NanumSquare Neo Bold |
| `NanumSquareNeo-dEb.ttf` | 나눔스퀘어 네오 ExtraBold | NanumSquare Neo ExtraBold |
| `NanumSquareNeo-eHv.ttf` | 나눔스퀘어 네오 Heavy | NanumSquare Neo Heavy |

포트폴리오에서 사용하지 않는 Light, Variable, OTF 및 웹폰트 파일은 포함하지 않았습니다. 기존 PPTX의 글꼴을 Variable이나 다른 나눔스퀘어 계열로 바꾸지 않고 위 파일을 설치해 사용합니다.

## 새 컴퓨터에서 설치

1. 저장소를 clone하거나 최신 `master`를 받습니다. ZIP으로 내려받았다면 먼저 압축을 풉니다.
2. 실행 중인 PowerPoint를 모두 종료합니다.
3. 이 폴더의 `.ttf` 파일 네 개를 선택한 뒤 마우스 오른쪽 버튼을 눌러 **설치**를 선택합니다. **더 많은 옵션 표시** 안에 설치 메뉴가 있을 수도 있습니다.
4. PowerPoint를 다시 실행하고 저장소 루트의 PPTX를 엽니다.
5. 제목과 본문의 글꼴 선택란에 위 표의 글꼴 이름이 표시되는지 확인합니다. Windows 표시 언어에 따라 영문 이름이 보일 수 있습니다.

설치 여부는 Windows **설정 > 개인 설정 > 글꼴**에서도 확인할 수 있습니다. 기존 글꼴을 임의로 제거할 필요는 없습니다. 새 글꼴이 보이지 않으면 네 파일의 설치 여부를 확인하고 PowerPoint를 완전히 종료한 뒤 다시 실행합니다.

설치 방법의 공식 설명: [Microsoft의 Windows 글꼴 관리 안내](https://support.microsoft.com/en-us/windows/experience/personalization/manage-fonts-in-windows).

## 편집하고 저장

- 기존 텍스트 상자를 복제해 문구를 바꾸면 글꼴 크기, 색상 및 강조 형식을 유지하기 편합니다. 굵기를 바꾸려면 위 표에 있는 정확한 글꼴 이름을 선택합니다.
- Windows 데스크톱 PowerPoint의 **파일 > 옵션 > 저장**에서 **파일의 글꼴 포함**을 켜고, 다른 컴퓨터에서도 편집할 파일은 **모든 문자 포함**으로 저장합니다. 메뉴 이름은 PowerPoint 버전에 따라 조금 다를 수 있습니다.
- PPTX를 저장한 다음 PDF도 다시 내보냅니다. 표지 제목의 한 줄 배치, 현장과 개발의 색상 강조, 프로필 사진 및 본문의 줄바꿈을 기존 PDF와 비교합니다.

글꼴 포함 설정의 공식 설명: [Microsoft의 사용자 지정 글꼴 포함 안내](https://support.microsoft.com/ko-kr/office/fonts/benefits-of-embedding-custom-fonts).

## 파일 검증과 출처

네 파일의 SHA-256은 [SHA256SUMS.txt](SHA256SUMS.txt)에 기록했습니다. 저장소 루트에서 다음 명령으로 내려받은 파일의 값을 확인할 수 있습니다.

```powershell
Get-FileHash -Path .\fonts\NanumSquareNeo\*.ttf -Algorithm SHA256
```

- 공식 배포 페이지: [네이버 나눔스퀘어 네오](https://campaign.naver.com/nanumsquare_neo/)
- 공식 배포 ZIP: [NaverNanumSquareNeo.zip](https://campaign.naver.com/nanumsquare_neo/download/NaverNanumSquareNeo.zip)
- 저작권과 출처: [NOTICE.md](NOTICE.md)
- 공식 저작권 안내 및 라이선스 전문: [LICENSE.txt](LICENSE.txt)

글꼴의 라이선스는 SIL Open Font License 1.1입니다. 저작권 고지와 라이선스 전문을 함께 보관합니다. 글꼴 자체의 단독 유료 판매는 허용되지 않습니다.
