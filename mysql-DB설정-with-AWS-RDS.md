## 1. AWS의 RDS에서 mysql DB 설치

1) AWS에 가입
   - http://aws.amazon.com

2) RDS의 mysql instance 생성하기
   - 상단 Service menu > Database > RDS 선택
   - RDS dashboard 중단에 'Create Instance'부분에 Launch a DB instance 버튼 클릭
   - mysql 탭 선택 후 Select 버튼 후 2번째 기본 'mysql' 선택
   - DB name, User name/pw 등 입력
   - security group은 default 선택(EC2를 만들면서 생성한 것이 있다면 선택해도 됨)
   - 입력 완료 후 생성이 시작되면 instance 완료까지 10분이상 소요됨 

   ** RDS는 외부에서 접속 시 외부접속 IP를 security group에 반드시 등록 필요
      
## 2. mysql Workbench 연결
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
       - username : admin
       - password : happyappdb

## 3. Cloud9에서 mysql 연결

1) bash창에서 mysql module을 설치
- $ npm install mysql --save

2) index.js에서 mysql connection 생성
- `todo : `   
