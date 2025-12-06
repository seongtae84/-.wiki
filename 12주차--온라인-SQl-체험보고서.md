## 1.실습환경
----------
~~~
사이트: [[sqltest.net](https://sqltest.net/)](https://sqltest.net/)
~~~
<img width="1870" height="40" alt="image" src="https://github.com/user-attachments/assets/4a7aade0-9a7e-495a-a224-6b23964fa3cc" />

## 2.SQL 실행 결과 캡처(A1~B6)


#### A-1. 구조 확인
~~~
DESCRIBE mysql_test_a;
~~~
<img width="1000" height="679" alt="image" src="https://github.com/user-attachments/assets/0117b800-920a-4dff-9307-8e15927428ba" />

#### A-2. 전체 조회
~~~
SELECT * FROM mysql_test_a;
~~~
<img width="1847" height="569" alt="image" src="https://github.com/user-attachments/assets/88a2612b-8a2d-49ca-852d-155ced06cfba" />

#### B-1. 데이터 입력 (INSERT)
~~~
INSERT INTO mysql_test_a (id, firstname, lastname, email) VALUES (6, 'YourName', 'Test', 'yourname@email.com');
~~~
<img width="1841" height="590" alt="image" src="https://github.com/user-attachments/assets/0e669fad-d364-45ba-9217-a41e787dee06" />

#### B-2. 데이터 수정 (UPDATE)
~~~
UPDATE mysql_test_a SET email = 'new_email@test.com' WHERE id = 1;
~~~
<img width="1848" height="601" alt="image" src="https://github.com/user-attachments/assets/6e08e9c4-c0cd-4cff-a3a0-e9356ea8bf9e" />

#### B-3. 데이터 조회 (SELECT 조건)
~~~
SELECT firstname, email FROM mysql_test_a WHERE id >= 3;
~~~
<img width="1842" height="530" alt="image" src="https://github.com/user-attachments/assets/f367873c-8251-4060-9954-e6a699bfe3d0" />

#### B-4. 데이터 삭제 (DELETE)
~~~
DELETE FROM mysql_test_a WHERE id = 6;
~~~
<img width="1844" height="556" alt="image" src="https://github.com/user-attachments/assets/49514fd9-78e7-48b9-a396-5d9f4e3fbfaa" />


-----------
# 3.개념정리
----------
## 관계 스키마 vs 속성
+ 관계 스키마 : 관계 스키마는 하나의 테이블이 어떤 속성들로 구성되고 어떤 구조를 갖는지를 정의한 테이블 전체의 설계도이다.
+ 속성: 속성은 관계 스키마를 이루는 개별적인 **열(column)**로, 테이블 안에서 각각의 데이터가 어떤 종류와 의미를 가지는지를 나타낸다.

## DROP vs DELETE

+ DROP:DROP은 테이블 자체를 완전히 삭제하는 명령어로, 안에 있던 데이터뿐 아니라 테이블 구조, 스키마 정보까지 모두 제거된다는 점에서 DELETE와 근본적으로 다르다.
+ DELETE: DELETE는 테이블 안에 들어 있는 데이터 튜플만 제거하는 명령어로, 테이블 구조는 그대로 유지된다.