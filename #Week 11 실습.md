# Week 11 실습

## 오늘 한 것
- PyInstaller 설치 및 버전 확인
- pygame 게임 파일(.py)을 exe 파일로 빌드
- 빌드 과정에서 생성되는 build / dist 폴더 구조 확인
- exe 실행 시 발생한 이미지 경로 오류 확인
- 상대경로와 절대경로 차이 학습
- exe 환경에서 상대경로가 깨지는 이유 확인
- sys._MEIPASS 개념 학습
- resource_path() 함수 추가 및 적용
- assets 폴더를 이용한 리소스 관리
- --add-data 옵션을 이용한 assets 포함 방법 학습
- CMD에서 exe 직접 실행 후 오류 메시지 확인
- .exe 정상 실행 여부 테스트

## 빌드 명령어
PyInstaller 버전 확인
- pyinstaller --version

기본 빌드
- pyinstaller game.py

onefile 옵션 빌드
- pyinstaller --onefile game.py

assets 폴더 포함 빌드
- pyinstaller --add-data "assets;assets" game.py

## resource_path()를 써야 하는 이유
- pygame 프로젝트를 exe 파일로 변환하면 실행 환경이 달라진다. 그로인해 이미지, 사운드, 폰트, 배경음악 등의 파일 경로가 깨질 수 있다.
- resource_path()함수는 Thonny, python, exe 실행 등 모든 환경에서 동일하게 파일을 찾을 수 있도록 도와준다.

## AI 활용 내역
- PyInstaller 설치 및 빌드 방법 학습
- exe 실행 오류 원인 분석
- 상대경로와 절대경로 차이 학습
- sys._MEIPASS 개념 학습
- resource_path() 함수 사용 방법 학습
- assets 폴더 구조 정리
- pygame 리소스 경로 수정 방법 도움 받음