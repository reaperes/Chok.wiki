### my.cnf 파일 열기
find / -name my.cnf 로 my.cnf 의 위치를 찾는다.
현재 우리 서버에는 /etc/mysql/my.cnf 이다

### 설정 수정
`[mysql]`
`default-character-set=utf8`
 
`[client]`
`default-character-set=utf8`
 
`[mysqld]`
`character-set-client-handshake=FALSE`
`init_connect="SET collation_connection=utf8_general_ci"`
`init_connect="SET NAMES utf8"`
`character-set-server=utf8`
`collation-server=utf8_general_ci`
 
`[mysqldump]`
`default-character-set=utf8`

### 서버 리스타트
service 를 잡아놓은 상태면 service mysqld restart 가 먹히지만 현재 우리 서버는 세팅을 해 놓지 않아서

`/etc/init.d/mysql restart`

를 수행해야 한다.
그냥 하면 에러가 발생해서 sudo로 재시작을 시행했다.

### 확인
mysql 에 접속한 후 status를 하면
DB characterset : utf-8
이 나와야 한다.
show variables like 'c%'를 수행하여
character_set_database가 utf-8이 나오면 성공
