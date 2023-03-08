
![image](https://user-images.githubusercontent.com/117049994/223721481-e6a3012f-929d-42b3-9c85-599a5a9400b8.png)

![image](https://user-images.githubusercontent.com/117049994/223720320-7f18f421-cf4b-4786-95a2-c0cf7bacac9d.png)

practice repository 구조도 : 확장자 없는것 = folder / .txt = txt 파일

![image](https://user-images.githubusercontent.com/117049994/223726921-d500722a-dde5-4a81-bcfa-5bf137beba17.png)

1. git pull을 실행할 디렉토리로 이동하고, git을 실행시킨다. 나는 practice 폴더를 사용할 예정이다. 현재 practice 폴더의 원격저장소는 비어있다.


![image](https://user-images.githubusercontent.com/117049994/223721123-10db7d02-449d-4f7c-bdc3-cd541fe35c4c.png)

2. 원격저장소를 추가해준다 (remote add [origin] [https~~repository]). <br> 그리고 fetch 명령을 통해서 원격 저장소의 변경 내용을 가져온다 (git fetch ~~).

![image](https://user-images.githubusercontent.com/117049994/223722227-0231947c-85fa-4807-84b3-b27841629ff6.png)

여기서 fetch는 pull처럼 현재 폴더에 파일들을 직접 가져오는것이 아니라, 변경 내용들을 기록한 보이지 않는 파일을 가져왔다는 정도로 생각하면 편하다.

3. 나는 practice repository에서 aaa디렉토리 안에 있는 AAA 폴더를 가져오려고 한다... <br>
이럴 땐 git checkout [git 에서 내가 지정한 원격저장소이름]/[github에서의 branch 이름] -- [branch 내부에서 원하는 파일의 디렉토리 경로] 를 적어주면 된다. <br>
여기서 git checkout은 특정한 branch를 사용하겠다고 명시하는 것이다. 물론, 지금까지 branch를 명시하지 않아도 master 또는 main branch가 default branch로 등록되어 있었기 때문에 사용할 수 있었지만, 특정한 디렉토리만을 사용하기 위해서는 해당 디렉토리가 있는 branch를 명시해야 한다.

![image](https://user-images.githubusercontent.com/117049994/223723905-10367569-76d4-43e5-9724-144c5196aeff.png)

나는 항상 원격저장소를 추가할 때, <br> git remote add origin https://github.com/asdqweasdzxc/practice.git <br> 를 하는데, 여기서 'origin' 이 정해진 이름이 아닌, github 있는 'practice' repository에게 로컬저장소(git)에서 사용할 새로운 이름을 지어준 것이었다. 믿지 못하겠으면 원격저장소를 remote add 할 때 origin이 아닌 다른 이름을 적어서 사용해보자 <br>
git이 한국, github이 미국이라면 미국에서 이름이 'practice'인 사람이 한국에 놀러왔을 때 '김 기원' 이라는 한국식 이름을 새로 지어주는 것과 같다. <br>

![image](https://user-images.githubusercontent.com/117049994/223727032-761cb987-3910-4c5d-8ec8-1b79e6d4396d.png)

aaa/AAA를 선택했기 때문에 aaa 폴더가 생성되었다.

![image](https://user-images.githubusercontent.com/117049994/223727604-1be442ca-7fb1-4e5a-8ca3-3a31ba963a83.png)


하지만 aaa 폴더 내부의 AAA 폴더만을 지정했기 때문에, AAA폴더는 생성되었지만 같은 폴더 내부에 있었던 atext.txt 파일은 생성되지 않았다.

![image](https://user-images.githubusercontent.com/117049994/223727692-eb67d676-a493-4ceb-8326-5d99acba713d.png)
(github practice repository의 aaa디렉토리 내부 모습 : 정말로 atext.txt가 있었다.)
