1. github에 자료저장
  - introduction dir
     - 개인별 파일로 저장
     - 제목: 학번 한글이름 / 한글이름은 4자이내
     - 내용
        - 첫째줄: 영문이름
        - 둘째줄: 원하는 제목 (15자 이내)
        - 셋째줄: 자신의 비전 (30자 이내)
  - urls dir
     - imglist
        - 학번 이미지주소
     - movielist
        - 학번 영상주소

2. master branch에 커밋

3. node 서버 종료
  - 위치: student@125.209.198.141:~/.jenkins/workspace/next_student_network/index.js
  - forever stop index.js

4. npm package install

5. node 서버 시작
  - forever start index.js

6. 개인자료를 읽어 DB에 저장
  - 언어: python
  - 위치: student@125.209.198.141:~/script/initdb/card.py
  - 가장 간단한 형태로 빠르게 만들기 위해 DB에 따로 저장하는 방법을 선택함