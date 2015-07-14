# npm 이란?
nodejs 패키지 매니저지만, 만든 본인은 약어가 아닌 오른손으로만 명령어를 내릴수 있게 하기 위해서 npm이 되었다고 강조함

# nodemon
nodejs파일을 감시하다가 파일이 수정되면 자동으로 재시작할 수 있는 모듈로 글로벌 설치한다.

# 확장 모듈 검색
http://search.npmjs.org

# 설치된 모듈 관리
* update
** npm update 모듈명
* 지정된 버전 설치
** npm install 모듈명@버전
* uninstall
** npm uninstall 모듈명

# package.json
자바로 예를 들자면 pom.xml과 같은 역활을 한다.
https://docs.npmjs.com/files/package.json

# 정리
* npm은 확장 모듈을 관리
* 확장 모듈은 글로벌과 로컬로 나눠서 설치
* cli를 제공하여 각종 명령 가능
* require()에서 사용될 모듈은 로컬로 설치한다.