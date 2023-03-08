
브랜치를 생성했다면 깃과 깃허브를 사용해보자.

https://git-scm.com/downloads 에 접속하여 깃을 설치한다.﻿

![image](https://user-images.githubusercontent.com/115082613/216533660-d2a922c9-1d94-48a9-afb4-04e0d6e5f6f9.png)

설치가 완료되면, 이러한 파일들이 생긴다. 보통 커맨드를 통해서 git을 제어할 때에는 명령 프롬프트, git cmd, git bash 등을 사용하는 것 같다.

나는 거의 명령 프롬프트를 쓴다. (잘 모르니까)

간단하게 add, commit, push 정도를 다뤄보도록 하자.

명령 프롬프트를 실행한 다음,

![image](https://user-images.githubusercontent.com/115082613/216543747-58b7fddb-26c7-4d45-a650-1d901e70eea9.png)

1 - cd [사용하고 싶은 경로(폴더)] 를 통해서 경로를 변경하자.

2 - git init 명령어를 통해 깃을 실행하자.

![image](https://user-images.githubusercontent.com/115082613/223022804-93f5540c-99f4-40fc-92c7-6391d825fd66.png)

dir을 통해 내부 파일을 확인해보면 a, b, commentApp 폴더가 존재하고 있다.

team1 repository 들어와 <> Code를 클릭해보면 Https 링크가 뜬다.

![image](https://user-images.githubusercontent.com/115082613/223651921-4cf74737-44ef-4e75-9d24-6317862c025c.png)

복사 버튼을 눌러서 링크를 복사한다.

![image](https://user-images.githubusercontent.com/115082613/223023114-e488c03a-fa7d-497e-9d7d-cecd1fb042ea.png)

cmd에서 git remote add origin [복사한 링크]

를 입력한다. 실제로 git을 사용할 때 본문의 []는 모두 생략하면 된다.

![image](https://user-images.githubusercontent.com/115082613/223023203-4399e9b8-23e9-48a9-bcfd-2e592d037795.png)

나는 이미 team_1 repository를 원격저장소로 추가를 해서 오류가 떴다.

(https://github.com/CodMeister/repository/wiki/git-remote-origin-(%EC%9B%90%EA%B2%A9-%EC%A0%80%EC%9E%A5%EC%86%8C-%EB%93%B1%EB%A1%9D,-%EC%A1%B0%ED%9A%8C,-%EC%82%AD%EC%A0%9C-) 원격 저장소 등록, 조회, 삭제 링크 )





프로젝트에 추가하고 싶은 폴더를 

git add [폴더] 해준다. 여기서 [] 안에는 폴더뿐만 아니라 파일도 가능하다.

![image](https://user-images.githubusercontent.com/115082613/223023488-2c31f46e-d2cf-4a20-ba9f-fe85c56a4184.png)

원하는 폴더를 모두 add한 후에는 commit 해준다. -m 은 메시지를 의미하며 '' 안에는 원하는 메시지를 띄어쓰기 없이 작성한다.

![image](https://user-images.githubusercontent.com/115082613/223023646-dbeb0e5d-cdf0-4b32-b2bf-5ecf8b12b607.png)

여기에 톰캣과 같은 서버 설정 파일은 올리면 안된다. 프로젝트를 공유하는 사람들의 주소가 모두 다르기 때문에 다른 사람의 설정에 덮어쓰기 된다면, 해당 폴더를 받은 사람은 서버 설정을 제거하고 다시 설정해줘야 하기 대문이다.

마지막에 push를 해주면 github에 해당 파일들이 모두 올라간다.

![image](https://user-images.githubusercontent.com/115082613/223023914-40ff3d60-0247-46c4-8034-3dbe782bd227.png)

깃헙에 업로드를 할 때,
git push -u origin +master 를 사용하는 이유는 프로젝트 내부에 java 파일 뿐만 아니라 xml, jsp, html, resource 등 다양한 파일들이 섞여 있기 때문에
강제 업로드를 해야하기 때문이다.

![image](https://user-images.githubusercontent.com/115082613/223024165-e4ab1202-fd6e-47b7-864e-bdec6c701414.png)

