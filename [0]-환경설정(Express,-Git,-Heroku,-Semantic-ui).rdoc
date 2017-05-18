# **[환경설정]**
## 1. cloud9 설정

https://www.c9.io 접속 후 가입

1) create a new workspace 
   - hosted workspace : public 선택
   - choose a template : Node.js 선택
   - directories & files 생성
     - client/
     - node_modules/
     - package.json
     - server.js

2) express ejs 설치
   - workspace bash express를 ejs형식으로 설치
   - $ express --ejs
   - directories & files 추가 생성
     - app.js
     - public/
     - routes/
     - views/
   - app.js가 생겨서 server.js 삭제
   - $ npm install
     - package.json에 ejs를 등록하였으므로 새로이 패키지를 install

   - 웹페이지 실행 
     - 왼쪽바에서 app.js 파일 오른쪽 클릭 후 메뉴에서 run 실행
     - 실행되는 bash에서 https://****.c9users.io 클릭하여 webpage open
     - Welcome to Express 나오면 성공

## 2. heroku 설정

http://www.heroku.com 접속 후 가입

1) heroku에 personal app설치
   - Heroku Dev Center -> Getting Started -> Node.js 선택
   - [Getting Started on Heroku with Node.js] 페이지에서 2번째 Setup 메뉴 선택
   - 해당 메뉴의 설명에 있는데로 로컬 PC에서 Heroku CLI 설치 및 명령어 실행 하기
     - windows의 cmd창에서 실행
     - heroku login : 가입한 정보 입력하면 logged in ~~ 나오고 끝 (dadembii@gmail.com / happyb2b!)
     - node -v, npm -v, git --version : 각각 실행. 
       * git 명령어가 없다고 나오면 git.exe path를 windows 환경변수 PATH에 잡아줌
       * windows 환경변수 셋팅 후 리부팅 없이 적용하기 -> cmd창에서 # SET PATH=%PATH%{heroku cli 내에 git.exe 파일 path}
   - login 성공하면 4번째 Deploy the app 메뉴 선택
   - 해당 메뉴의 설명대로 하면 heroku app(하나의 cloud 공간) 을 생성
     * heroku create {app name} : heroku내에서 유일한 이름으로 만들어야 함
   - app을 생성하면 상단의 메뉴에서 dashboard 클릭 -> personal app 목록에 app name 이 나왔으면 성공

## 3. Cloud9과 Heroku 연결하기 
1) heroku git과 직접 연결
   - heroku에서 app을 만들면 생성되는 git으로 push -> heroku에서 자동 deploy
   (1) heroku app에서 git 이름 확인
       - heroku의 dashboard 에서 app을 클릭하여 상세 화면으로 감
       - 상단 Setting 클릭
       - heroku git url 복사 (https://git.heroku.com/happyappb2b.git)
   (2) cloud9에서 git 연결
       - # git init
       - # git remote add {별명} https://git.heroku.com/happyappb2b.git(heroku git url)
       - # git add . 
       - # git commit -m "first"
       - # git push {별명} master  

2) github git과 heroku 연결하기
   - cloud9에서 github으로 소스 push-> github에 소스 저장 -> heroku에서 github소스를 deploy
   (1) heroku에서 app의 deploy 방식을 github로 설정
       - heroku의 Personal apps > 본인 app > Deploy 탭 클릭
       - Deployment method -> Github 선택
       - App connected to Github에서 github의 정보 입력
       - Automatic deploys에서 enable 버튼 클릭

   (2) Cloud9에서 git 연결
       - git init
       - git remote add {별명} https://github.com/B2BSOT/happyappb2b.git
       - git add . 
       - git commit -m "first"
       - git push {별명} master
          * git push할 때 error로 fast-fowards.. 나오면 강제 push -> git push {별명} --force
          * git pull {별명} master -> push 안될때

## 4. Semantic ui 셋팅
1) cloude9 workspace에서 semantic-ui 설치
   - # npm install semantic-ui --save
     * 설치 시 설정선택이 나오는데 모두 yes로 하면 됨
   - 새로운 directory & file 생성
     - node_module/semantic-ui
     - /semantic
   - # npm install -g gulp
     * 반드시 global에 gulp 설치

2) semantic ui의 기본 component 사용
   - semantic ui는 deploy도구로 Gulp를 이용하지만 Gulp를 사용하지 않기 때문에 설치 시 만들어진 component들을 파일 복사

   (1) 만들어진 파일 복사하기 
       - /node_module/semantic-ui/dist 디렉토리 복사
       - /semantic 하위에 위 디렉토리(dist) 붙여넣기

   (2) express 에서 /semantic 경로 설정
       - app.js 파일로 들어감
       - app.use(serveStatic(__dirname + '/public')); 를 복사하여 /semantic으로 수정 하여 아래에 추가
         * 추가되는 소스 -> app.use(serveStatic(__dirname + '/semantic'));

   (3) 실제 파일에 semantic-ui 경로 설정
       - index.ejs 파일에 아래 소스 입력
         * `<script
  src="https://code.jquery.com/jquery-3.1.1.min.js"
  integrity="sha256-hVVnYaiADRTO2PzUGmuLJr8BLUSjGIZsDYGmIJLv2b8="
  crossorigin="anonymous"></script>
            <link rel="stylesheet" type="text/css" href="/dist/semantic.min.css">
            <script src="/dist/semantic.min.js"></script>`

   (4) semantic-ui를 써서 실행해보기
       - `<div class="ui big green labeled icon button">
          <i class="signup icon"></i>
            Sign Up
          </div>`

## 5. AWS의 RDS에 mysqlDB 설치 및 Workbench 사용

(1) AWS에 가입
   - http://aws.amazon.com

(2) RDS의 mysql instance 생성하기
   - 상단 Service menu > Database > RDS 선택
   - RDS dashboard 중단에 'Create Instance'부분에 Launch a DB instance 버튼 클릭
   - mysql 탭 선택 후 Select 버튼 후 2번째 기본 'mysql' 선택
   - DB name, User name/pw 등 입력
   - security group은 default 선택(EC2를 만들면서 생성한 것이 있다면 선택해도 됨)
   - 입력 완료 후 생성이 시작되면 instance 완료까지 10분이상 소요됨 

   ** RDS는 외부에서 접속 시 외부접속 IP를 security group에 반드시 등록 필요
      
(3) mysql Workbench 연결
   - workbench는 mysql ui 프로그램
   - https://dev.mysql.com/downloads/windows/installer/ 에서 다운로드 후 설치
     -> 다운로드 시 oracle 계정이 필요
   - workbench menu > database > manage connections 들어가기
   - manage connctions 창 하단에 new 버튼
   - Connection 정보 입력
     * name  - workbench에서 사용하는 이름(아무거나)
     * Connection method - Standard(TCP IP/IP) 선택
     * hostname - RDS의 endpoint 
     * Port - 3306 (기본 port)
     * Username - RDS의 user name
     * password - RDS의 user pw
     * [happyday 프로젝트의 RDS정보]
       - hostname : b2bdb.ciae2wm5rkuu.us-west-2.rds.amazonaws.com
       - dbname   : mysqldb
       - username : admin
       - password : tobehappy

## 6. Cloud9에서 mysql 연결

(1) bash창에서 mysql module을 설치
- $ npm install mysql --save

