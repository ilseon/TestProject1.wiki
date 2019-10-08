## Dockerfile 생성
* Dockerfuile에 설정된 내용대로 이미지가 생성됨
!!!!!!!!!!이미지 1!!!!!!!!
  * FROM : 어떤 이미지를 기반으로 생성할 지 설정
  * ENV : 환경 변수 설정. 설정한 환경 변수는 RUN, CMD, ENTRYPOINT에 적용됨
  * RUN : FROM에서 설정한 이미지 위에서 스크립트 혹은 명령을 실행
  * COPY : 파일을 이미지에 추가
  * VOLUME : 디렉터리 내용을 컨테이너에 저장하지 않고 호스트에 저장하도록 설정
  단, 호스트의 특정 디렉터리와 연결하고자 할 시 docker run 명령에서 -v 옵션 필요함

## Docker 빌드
* Docker 이미지를 만들 war 파일과 Dockerfile 파일을 같은 경로에 둠
!!!!!!!!!!이미지 0!!!!!!!!
* docker build [OPTIONS] PATH | URL | -
  * OPTIONS
    * -t : 생성할 이미지 이름 지정
<pre><code>docker build -t jms_web .</code></pre>
!!!!!!!!!!이미지 2!!!!!!!!

## Docker 이미지 확인
* docker images
!!!!!!!!!!이미지 3!!!!!!!!