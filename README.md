# 프로그램 다운로드

프로그램 설치 파일과 포터블 버전을 내려받을 수 있는 공개 배포 페이지입니다.
아래 표에서 원하는 프로그램의 **다운로드**를 누르세요. GitHub 로그인 없이 받을 수 있습니다.

## 프로그램 목록

| 프로그램 | 설명 | 버전 | 운영체제 | 다운로드 |
|---|---|---|---|---|
| **행정 도우미** | 문서 편집·AI 문서 작성 · 설치형·자동 업데이트 | 4.11.0 | Windows x64 | **[설치 파일 다운로드](https://github.com/myccol/program-downloads/releases/download/adminhelper-v4.11.0/AdminHelper-Setup-4.11.0.exe)** · [설치·업데이트 안내](https://github.com/myccol/program-downloads/releases/tag/adminhelper-v4.11.0) · [SHA-256](https://github.com/myccol/program-downloads/releases/download/adminhelper-v4.11.0/SHA256SUMS.txt) |
| **소리상자** | AI 음성 생성 프로그램 · MSI 설치형 | 0.5.10 (myccol) | Windows x64 | **[설치본 ZIP 다운로드](https://github.com/myccol/program-downloads/releases/download/sorisangja-v0.5.10-myccol/Sorisangja-0.5.10-Windows-x64-Installer-v2.zip)** · [설치 안내](https://github.com/myccol/program-downloads/releases/tag/sorisangja-v0.5.10-myccol) · [SHA-256](https://github.com/myccol/program-downloads/releases/download/sorisangja-v0.5.10-myccol/Sorisangja-0.5.10-Installer-v2-SHA256SUMS.txt) |
| **Content FindAll** | 문서 검색 프로그램 · 설치형·자동 업데이트 | 3.1.4 | Windows x64 | **[설치 파일 다운로드](https://github.com/myccol/program-downloads/releases/download/content-findall-v3.1.4/Content_FindAll_Ver_3.1.4_Setup.exe)** · [설치·업데이트 안내](https://github.com/myccol/program-downloads/releases/tag/content-findall-update) · [SHA-256](https://github.com/myccol/program-downloads/releases/download/content-findall-v3.1.4/SHA256SUMS.txt) |
| **뉴스 검색 도우미** | 뉴스·보도자료 복합 예약 검색 · 설치형·자동 업데이트 | 1.6.0 | Windows x64 | **[설치 파일 다운로드](https://github.com/myccol/program-downloads/releases/download/keyword-helper-v1.6.0/KeywordHelper-Setup-1.6.0.exe)** · [설치·업데이트 안내](https://github.com/myccol/program-downloads/releases/tag/keyword-helper-v1.6.0) · [SHA-256](https://github.com/myccol/program-downloads/releases/download/keyword-helper-v1.6.0/SHA256SUMS.txt) |

## 행정 도우미 설치와 업데이트

1. 위의 **설치 파일 다운로드**를 눌러 Windows x64 설치 파일을 받습니다.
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

## Content FindAll 설치와 업데이트

1. 위의 **설치 파일 다운로드**를 눌러 `Content_FindAll_Ver_3.1.4_Setup.exe`를 받습니다.
2. 실행 중인 Content FindAll을 종료하고 설치 파일을 실행합니다. 3.1.2 이하 설치본과 무설치본 사용자는 이번 설치 파일을 한 번 직접 실행하세요.
3. 같은 Windows 계정에서 사용하던 설정과 암호화 색인은 기존 저장 위치에서 이어서 사용합니다. 처음 사용하는 경우 앱에서 문서 폴더를 추가하세요.
4. 이후에는 앱 왼쪽 상단 버전 옆 **업데이트 확인**에서 새 버전을 확인할 수 있습니다. 새 버전 설치를 선택하면 앱이 설치 파일을 검증하고 업데이트 후 다시 실행됩니다.

설치 파일에는 업데이트용 Ed25519 서명이 적용되어 있습니다. Windows Authenticode 게시자 서명은 적용되어 있지 않습니다. 설치 파일은 위의 **SHA-256** 링크로 확인할 수 있습니다. [3.1.4 변경 사항](https://github.com/myccol/program-downloads/releases/tag/content-findall-v3.1.4)도 확인할 수 있습니다.

[이전 3.0.5 무설치본과 실행 안내](https://github.com/myccol/program-downloads/releases/tag/content-findall-v3.0.5)

## 뉴스 검색 도우미 설치와 업데이트

1. 기존 **키워드 검색 도우미**의 새 이름입니다. v1.6.0에서는 필수어(AND), 하나 이상 포함(OR), 제외어(NOT)를 조합해 예약할 수 있습니다. v1.4.0 이하에서는 **환경설정 → 완전 종료** 후 설치 파일을 한 번 직접 실행하세요.
2. 기존 프로그램을 제거할 필요가 없습니다. 같은 Windows 계정의 검색 예약, 기사, 즐겨찾기와 설정을 이어서 사용합니다.
3. v1.5.0부터 새 버전을 자동 확인합니다. **업데이트 다운로드 → 다시 시작 및 설치**를 선택하면 업데이트 정보의 서명과 파일 해시를 검증하고 데이터를 백업한 뒤 설치합니다. 환경설정에서 직접 확인하거나 자동 확인을 끌 수 있습니다.

Windows 10/11 x64와 Edge WebView2 Runtime이 필요합니다. Windows 게시자 서명은 적용되지 않아 경고가 나타날 수 있습니다.

## 이전 버전 및 공유

- **[전체 배포 버전 보기](https://github.com/myccol/program-downloads/releases)**
- 회사 게시판 등에는 **[이 다운로드 목록](https://github.com/myccol/program-downloads)** 주소를 공유하면 됩니다.
- 특정 버전의 파일 다운로드 링크는 그 버전에 고정됩니다. 새 버전이 등록되면 이 페이지의 목록을 업데이트합니다.

이 저장소는 배포 파일과 다운로드 안내를 관리합니다. 개발 소스 저장소는 별도로 관리합니다.
