<수정사항>

sceneManager -> 로딩씬 수정

soundManager -> 바로 키값으로 찾을수 있게

keyAniManager -> 예외처리(원래는 같은 이름으로 addAnimation하면 덮어씀)

CameraManager -> 추가

              -> 게임중 가장 큰 가로 길이, 세로 길이로 backbuffer크기 지정 해야함

              -> 씬에서 그 씬 배경 크기에 맞게 SetSize(x, y) 함수 사용

	      -> 씬이 시작 할 때에는 SetPos(x, y)로 위치를 변경 해주기

              -> Tab키로 자유 시점 변경

#define GAMESIZEX, GAMESIZEY 추가

commonMacroFunction -> 함수 추가

imagaManager -> 예외처리 및 수정

image 	     -> 알파 렌더 수정

마우스 포인터 위치 표시

Frustum Culling 추가
 



<지켜야할 사항>
1. UI나 뭐든 항상 화면에 나와야 하는 것이라면
   CAMERA->GetX() + 원하는 x좌표
   CAMERA->GetY() + 원하는 y좌표

2. 변수명 - Camel식 
   지역변수 예) gameNode * mainGame; 
   전역변수, 멤버변수 예) gameNode * _mainGame;

   함수명 - Pascal식 
   예) gameNode * MainGame;

3. init, release, update, render는 소문자로 시작

4. 궁금하거나 모르는게 있으면 물어보기
    - 코딩, 프레임워크, 깃허브 등등..

5. 다른 사람 코드를 건들여야 할 때는 말하고 하기

6. 깃허브 올리기전에 무조건 말하기
