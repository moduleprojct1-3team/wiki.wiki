WSGI란? 웹서버와 웹 애플리케이션의 인터페이스를 위한 파이썬 프레임워크다. 
        웹 서버와 웹어플리케이션 간의 소통을 정의해 애플리케이션과 서버가 독립적으로 운영될 수 있게 돕는다.
        Wsgi는 미들웨어로서 파이썬 코드(WAS)와 아파치(Web Server)사이에서 위치한다.

sudo apt-get install libapache2-mod-wsgi (WSGI 설치 명령)
이 후 모듈 설치가 종료되고 나서는 아파치에서 wsgi를 사용할 수있게 enable시켜야한다.
sudo a2enmod wsgi (enable 명령)


client --> Web(Apache) --> WSGI --> WAS(API) (요청)
client <-- Web(Apache) <-- WSGI <-- WAS(API) (응답)
       