1. 브랜치 생성 방법

![branch1](https://user-images.githubusercontent.com/115082613/216514548-c604eb76-b11d-4725-b338-9b6f4ad05a4b.jpg)

1 - repository에서 master 또는 main 브랜치를 클릭

<보통 새로운 repository를 만들면 기본으로 생성되는 branch는 main인데, git에서는 주 branch를 master로 판단하기 때문에 설정에서 branch 이름을 main에서 master로 바꾸는게 좋다.>

![image](https://user-images.githubusercontent.com/115082613/223647138-0c5cca93-4ebb-4607-b97b-d1bd358ace9c.png)

![image](https://user-images.githubusercontent.com/115082613/223647283-e7ee0f9e-cf74-4094-b5cd-c46461dbb9fe.png)

![image](https://user-images.githubusercontent.com/115082613/223647737-78038773-c1d7-48fe-92df-b9b6c3c6bc80.png)

![image](https://user-images.githubusercontent.com/115082613/223647770-ab6a2a77-93e4-43c7-b248-3b77d4284909.png)


2 - 하단의 View all branches 클릭

![image](https://user-images.githubusercontent.com/115082613/216514786-c56aa28e-2fc2-45c1-8613-ebf04be60900.png)

new branch 클릭

![image](https://user-images.githubusercontent.com/115082613/216515052-30aa7638-258c-4747-bde5-333727e991df.png)

1 - branch name 작성 후

(1-1) - branch source에서는 기본값이 되는 브랜치를 선택해주면 된다.
- 만약 master를 선택한다면, branch1은 master 브랜치에 있는 디렉토리들을 그대로 보유한채로 생성된다.

2 - create branch 클릭

![image](https://user-images.githubusercontent.com/115082613/216516711-c32316f3-3ee7-4a27-9d4e-7036a952aad3.png)

branch가 생성된 모습이다.

--------------------------------------------------------------------------------------------------

브랜치를 생성했다면 깃과 깃허브를 사용해보자.

https://git-scm.com/downloads 에 접속하여 깃을 설치한다.﻿

![image](https://user-images.githubusercontent.com/115082613/216533660-d2a922c9-1d94-48a9-afb4-04e0d6e5f6f9.png)

설치가 완료되면, 이러한 파일들이 생긴다. 보통 커맨드를 통해서 git을 제어할 때에는 명령 프롬프트, git cmd, git bash 등을 사용하는 것 같다.(나도 잘 모른다)

간단하게 add, commit, push, pull 정도를 다뤄보도록 하자.

명령 프롬프트를 실행한 다음,

![image](https://user-images.githubusercontent.com/115082613/216543747-58b7fddb-26c7-4d45-a650-1d901e70eea9.png)

1 - cd : [사용하고 싶은 경로(폴더)] 를 통해서 경로를 변경하자.

2 - git init 명령어를 통해 깃을 실행하자.

![image](https://user-images.githubusercontent.com/115082613/223022804-93f5540c-99f4-40fc-92c7-6391d825fd66.png)

dir을 통해 내부 파일을 확인해보면 a, b, commentApp 폴더가 존재하고 있다.

team1 repository 들어와 <> Code를 클릭해보면 Https 링크가 뜬다.

![image](https://user-images.githubusercontent.com/115082613/223023002-799a9c9a-e2c8-46ba-babb-21941ffb56c9.png)

복사 버튼을 눌러서 링크를 복사한다.

![image](https://user-images.githubusercontent.com/115082613/223023114-e488c03a-fa7d-497e-9d7d-cecd1fb042ea.png)

cmd에서 git remote add origin [복사한 링크]

를 입력한다. 실제로 git을 사용할 때 본문의 []는 모두 생략하면 된다.

![image](https://user-images.githubusercontent.com/115082613/223023203-4399e9b8-23e9-48a9-bcfd-2e592d037795.png)

나는 이미 추가를 해놔서 오류가 떴다.

프로젝트에 추가하고 싶은 폴더를 

git add [폴더] 해준다. 여기서 [] 안에는 폴더뿐만 아니라 파일도 가능하다.

![image](https://user-images.githubusercontent.com/115082613/223023488-2c31f46e-d2cf-4a20-ba9f-fe85c56a4184.png)

원하는 폴더를 모두 add한 후에는 commit 해준다. -m 은 메시지를 의미하며 '' 안에는 원하는 메시지를 띄어쓰기 없이 작성한다.

![image](https://user-images.githubusercontent.com/115082613/223023646-dbeb0e5d-cdf0-4b32-b2bf-5ecf8b12b607.png)

여기에 톰캣과 같은 서버 설정 파일은 올리면 안된다. 프로젝트를 공유하는 사람들의 주소가 모두 다르기 때문에 다른 사람의 설정에 덮어쓰기 된다면, 해당 폴더를 받은 사람은 서버 설정을 제거하고 다시 설정해줘야 하기 대문이다.

마지막에 push를 해주면 github에 해당 파일들이 모두 올라간다.

![image](https://user-images.githubusercontent.com/115082613/223023914-40ff3d60-0247-46c4-8034-3dbe782bd227.png)

git push -u origin +master 를 사용하는 이유는 프로젝트 내부에 java 파일 뿐만 아니라 xml, jsp, html, resource 등 다양한 파일들이 섞여 있기 때문에 강제 업로드를 해야하기 때문이다.

![image](https://user-images.githubusercontent.com/115082613/223024165-e4ab1202-fd6e-47b7-864e-bdec6c701414.png)

