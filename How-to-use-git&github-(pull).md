github에서 pull 하는 방법에 대해서 알아보자.

여기서는 연습용 repository (practice)를 사용하겠다.

push용 폴더(practice) , pull용 폴더(pullpractice)

![image](https://user-images.githubusercontent.com/117049994/223667881-b5162f2b-c15c-41d9-8fe8-25290221411d.png)

qwe.txt 파일이 있다.

--------------------------------------------------------------------------------------------------------------

![image](https://user-images.githubusercontent.com/117049994/223667966-cc85ff67-bf3a-4fc7-a0d5-4cf8e38b5e29.png)

파일을 다운받고 싶은 폴더로 이동한다. 내가 사용할 폴더는 C:\pullpractice

폴더로 이동한 다음 git을 실행해주자!

![image](https://user-images.githubusercontent.com/117049994/223668757-b350218b-1768-4f7b-b731-e96c86e09d75.png)



![image](https://user-images.githubusercontent.com/117049994/223668845-2d2cbcfa-d752-4d05-b288-170b1d3292a1.png)

원격저장소 목록에 아무것도 없다!


![image](https://user-images.githubusercontent.com/117049994/223668969-82d24e68-e270-4c5f-a199-e52bddb0137d.png)

원격저장소에 repository를 추가해주고 목록을 확인해보자!

'git pull origin master' 를 실행해주자!

![image](https://user-images.githubusercontent.com/117049994/223669195-a5014f9e-7e89-42e7-b26e-dba3e6274080.png)

폴더에 파일이 추가되었다!

![image](https://user-images.githubusercontent.com/117049994/223669576-a2bfac7f-8e16-4f41-9571-89149db4ff19.png)

이번엔 폴더 단위로 push, pull 해보자!

![image](https://user-images.githubusercontent.com/117049994/223670332-4ae585b6-e3a5-4026-87d1-11bb9639e468.png)

practice 폴더로 이동해서 dir 폴더를 add, commit, push 해보자! 
dir 폴더에는 텍스트파일 3개를 등록해놓았다. 각각의 파일명은 qwe.txt , asd.txt, zxc.txt

![image](https://user-images.githubusercontent.com/117049994/223670628-7795aa88-a6a3-4225-832d-d17d760c3c74.png)

![image](https://user-images.githubusercontent.com/117049994/223671012-706b3404-481f-4a69-8434-66b47f94a4de.png)

github에도 dir폴더가 잘 등록되었다!

![image](https://user-images.githubusercontent.com/117049994/223671279-a7e0ba64-3fc8-49b1-a841-27339b1f731c.png)

내부 파일들도 잘 옮겨진 모습이다. 이제 pullpractice 폴더로 이동해서 dir 폴더를 받아보자!

![image](https://user-images.githubusercontent.com/117049994/223671503-8f97e60d-4123-4389-812a-a77919e7234d.png)

C:\pullpractice : 폴더를 이동하고

git pull origin master : 원격 저장소로부터 파일을 끌어왔다.

![image](https://user-images.githubusercontent.com/117049994/223671658-b01f894b-8446-4d28-91a8-83dc1603130a.png)

pullpractice 폴더에도 dir이 들어온 모습이다...

![image](https://user-images.githubusercontent.com/117049994/223671778-4f106fac-3a5d-48aa-893d-372b38392dad.png)

dir 내부에 있던 파일들도 잘 들어왔다.