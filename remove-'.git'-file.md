어떤 폴더 내에서 'git init' 을 실행하면, 그 폴더는 git의 버전 관리 대상이 되고, '.git' 파일이 생성된다. <br>

파일이 안보여서 그렇지, 사실은 숨겨져 있다. 이럴 때는 git bash를 이용하여 .git 파일의 유무를 확인할 수 있다.

![image](https://user-images.githubusercontent.com/117049994/224897670-e3d3bb46-6051-4118-ba20-41c53fdd4e13.png)

c 드라이브에 있는 js 폴더로 이동해보겠다. git bash 에서는 경로를 붙여넣을 때, Ctrl+V 가 아닌 Shift+Insert를 사용한다.

![image](https://user-images.githubusercontent.com/117049994/224897769-87cfc8d9-34af-4927-a67b-f15a3bef3ed6.png)

js로 이동하자 (master) 라는 문구가 보인다. 이것이 현재 폴더 내부에 .git 파일이 존재하며 버전관리의 대상이 되고 있다는 뜻이다.

![image](https://user-images.githubusercontent.com/117049994/224897927-ba5c7fba-ce37-4460-8392-e871ae82846d.png)

이제 "rm -r .git" 을 입력하면 .git 파일을 제거할 수 있다. 혹시 파일을 제거할 것이냐고 물어보면 y + Enter 치면 제거가 완료될 것이다.

![image](https://user-images.githubusercontent.com/117049994/224898248-c6538b1d-8682-4ba1-b55b-3fcb6b959223.png)

js 디렉토리 옆에 (master) 표시가 없어진 것을 확인할 수 있다.

![image](https://user-images.githubusercontent.com/117049994/224898742-260a99ea-3905-4e7e-bcc1-178c1947fcc3.png)

이러한 행동은 명령 프롬프트(cmd) 에서는 불가능 하고, git bash에서 가능하다.