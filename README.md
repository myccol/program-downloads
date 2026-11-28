# 프로그램 다운로드

프로그램 설치 파일과 포터블 버전을 내려받을 수 있는 공개 배포 페이지입니다.
아래 표에서 원하는 프로그램의 **다운로드**를 누르세요. GitHub 로그인 없이 받을 수 있습니다.

## 프로그램 목록

| 프로그램 | 설명 | 버전 | 운영체제 | 다운로드 |
|---|---|---|---|---|
| **행정 도우미** | 문서 편집·AI 문서 작성 · 설치형·자동 업데이트 | 3.17.0 | Windows x64 | **[설치 파일 다운로드](https://github.com/myccol/program-downloads/releases/download/adminhelper-v3.17.0/AdminHelper-Setup-3.17.0.exe)** · [설치·업데이트 안내](https://github.com/myccol/program-downloads/releases/tag/adminhelper-v3.17.0) · [SHA-256](https://github.com/myccol/program-downloads/releases/download/adminhelper-v3.17.0/SHA256SUMS.txt) |
| **소리상자** | AI 음성 생성 프로그램 · MSI 설치형 | 0.5.10 (myccol) | Windows x64 | **[설치본 ZIP 다운로드](https://github.com/myccol/program-downloads/releases/download/sorisangja-v0.5.10-myccol/Sorisangja-0.5.10-Windows-x64-Installer-v2.zip)** · [설치 안내](https://github.com/myccol/program-downloads/releases/tag/sorisangja-v0.5.10-myccol) · [SHA-256](https://github.com/myccol/program-downloads/releases/download/sorisangja-v0.5.10-myccol/Sorisangja-0.5.10-Installer-v2-SHA256SUMS.txt) |
| **Content FindAll** | 문서 검색 프로그램 · 포터블 버전 | 3.0.5 | Windows | **[ZIP 다운로드](https://github.com/myccol/program-downloads/releases/download/content-findall-v3.0.5/Content_FindAll_Ver_3.0.5_Portable.zip)** · [실행 안내](https://github.com/myccol/program-downloads/releases/tag/content-findall-v3.0.5) |

## 행정 도우미 설치와 업데이트

1. 위의 **설치 파일 다운로드**를 눌러 `AdminHelper-Setup-3.17.0.exe`를 받습니다.
2. 문서를 저장하고 기존 행정 도우미를 종료한 뒤 설치 파일을 실행합니다. 포터블을 사용하던 경우에도 한 번 설치하세요.
3. 기존 문서와 설정은 그대로 사용합니다. 앱 데이터 폴더를 삭제하지 마세요.
4. 이후 새 버전 안내에서 다운로드를 선택하고, 완료되면 **다시 시작 및 설치**를 누릅니다. 자동 확인을 꺼도 메뉴에서 직접 확인할 수 있습니다.

서명 없는 Windows x64 설치본입니다. Windows에서 게시자 경고가 나올 수 있습니다. 설치 파일과 체크섬을 확인하세요. 업데이트는 행정 도우미 전용 주소를 사용하며 이 저장소의 다른 프로그램과 구분됩니다.

## 소리상자 설치 방법

1. 위의 **설치본 ZIP 다운로드**를 눌러 파일을 받습니다.
2. ZIP 파일의 압축을 **모두** 풉니다.
3. 기존 앱을 사용 중이면 종료하고 중요한 데이터를 백업한 뒤, 압축을 푼 폴더의 `Sorisangja-0.5.10-Windows-x64.msi`를 실행합니다.
4. 설치 후 앱의 **[모델]** 메뉴에서 사용할 AI 모델을 다운로드합니다.

설치 또는 실행 중 **‘Windows의 PC 보호’** 화면이 나타나면, 배포 출처와 체크섬을 확인한 뒤 **[추가 정보] → [실행]**을 선택하세요. 기관 정책으로 실행이 차단된 경우에는 전산 담당자에게 확인하세요.

**설치본 ZIP은 MSI 설치파일을 압축한 것으로, 포터블 버전이 아닙니다.** ZIP으로 받아도 Edge·Windows 보안 경고나 기관 보안 정책에 따른 차단이 발생할 수 있습니다. 기관 정책으로 차단되면 전산 담당자에게 확인하세요.

ZIP 파일의 무결성은 [ZIP SHA-256 체크섬](https://github.com/myccol/program-downloads/releases/download/sorisangja-v0.5.10-myccol/Sorisangja-0.5.10-Installer-v2-SHA256SUMS.txt)으로 확인할 수 있습니다.

Python·FFmpeg·기본 CPU 실행 구성은 포함되어 있습니다. AI 모델과 GPU 가속 구성은 앱에서 별도로 다운로드합니다.

## Content FindAll 실행 방법

1. 위의 **ZIP 다운로드**를 눌러 파일을 받습니다. 파일 크기는 약 334 MiB입니다.
2. ZIP 파일의 압축을 **모두** 풉니다. 압축파일 안에서 바로 실행하지 마세요.
3. `Content FindAll Portable` 폴더를 엽니다.
4. `Content FindAll.exe` 또는 `Content FindAll.cmd`를 실행합니다.
5. 앱에서 문서 폴더를 추가한 뒤 검색을 시작합니다.

실행 파일과 `_internal`, `node` 폴더를 함께 유지하세요. Python과 Node.js는 포함되어 있어 별도 설치가 필요하지 않습니다. 선택형 AI 모델은 앱의 모델 관리자에서 따로 다운로드합니다.

자세한 사용 안내와 변경 사항은 압축파일에 포함된 `README_PORTABLE.txt`, `UPDATE_NOTES.txt`, `DISCLAIMER_KO.md`를 확인하세요. 프로그램별 라이선스와 제3자 고지는 배포 파일에 포함된 `LICENSE` 및 `licenses` 폴더를 따릅니다.

## 이전 버전 및 공유

- **[전체 배포 버전 보기](https://github.com/myccol/program-downloads/releases)**
- 회사 게시판 등에는 **[이 다운로드 목록](https://github.com/myccol/program-downloads)** 주소를 공유하면 됩니다.
- 특정 버전의 파일 다운로드 링크는 그 버전에 고정됩니다. 새 버전이 등록되면 이 페이지의 목록을 업데이트합니다.

이 저장소는 배포 파일과 다운로드 안내를 관리합니다. 개발 소스 저장소는 별도로 관리합니다.
