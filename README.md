README.md 작성법 예시

1. 프로젝트 이름 (Project Title)
- interior website

2. 개요 (Overview)
- 프로젝트의 목적 설명

3. 기술 스택 (Tech Stack)
- Python 3.12
- Flask
- SQLite3
- HTML / CSS / JavaScript
- Bootstrap 5

4. 디렉토리 구조 (Directory Structure)
project-name/
├── app.py
├── requirements.txt
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── templates/
└── README.md

5. 설치 및 실행 방법 (Installation & Run)
- bash

- git clone https://github.com/Sprout2025/interior-project

가상환경 생성 및 활성화
- python -m venv venv
- source venv/bin/activate
window : venv\Scripts\activate

패키지 설치
pip install -r requirements.txt

서버 실행
flask run

6. 주요 기능 (Features)
	•	회원가입 / 로그인
	•	상품 조회 및 장바구니
	•	관리자 페이지
	•	DB 마이그레이션 자동화

7. 데이터베이스 구조

8. 개발자 정보 (Contributors)
김장유 (Lead Designer & Developer)
송정민 (Lead Designer & Developer)
이혜지 (Lead Designer & Developer)
진성희 (Lead Designer & Developer)

9. 업데이트 로그
v1.0.0 - 기본 Flask 라우팅 및 로그인 기능 구현

v1.1.0 - Bootstrap UI 개선 및 DB 마이그레이션 추가

10. 라이센스
- MIT License © 2025 Sprout Team