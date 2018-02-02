REpresentational State Transfer의 약자입니다.
이것은 장비간 통신을 위해 CORBA, RPC, SOAP등의 복잡한 방법을 사용하는 대신, 간단하게 HTTP를 이용하는 것이 목적이다.
REST는 자원 지향 구조(Resource Oriented Architecture)로 웹 사이트의 이미지, 텍스트, DB 내용 등의 모든 자원에 고유한 URI를 부여한다.


- World Wide Web등분산하이퍼미디어시스템을위한통신아키텍처 
- 기존HTTP설계의우수성에비해제대로활용되어지지못하기에개발됨
 - SOAP의문제점을보완하고자 SOAP:복잡하고,규칙많고,어렵다...
 - 사실REST도규칙많고어렵긴하다...

REST의구성

- 자원(Resource)
–URI - 행위(Verb) 
–Method - 표현(Representation)


REST의특징
- 유니폼인터페이스 
- 무상태성 
- 캐시가능 
- 자체표현구조
- Client –Server 구조 
- 계층형구조

저도사실매번 RESTful하게 API를 짜지는않아요. -로이필딩,REST창시자