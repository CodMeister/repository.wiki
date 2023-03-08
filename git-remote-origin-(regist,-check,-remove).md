![image](https://user-images.githubusercontent.com/115082613/223023203-4399e9b8-23e9-48a9-bcfd-2e592d037795.png)

이미 원격저장소를 보유하고 있기 때문에 오류가 발생한 모습이다...

이를 확인하기 위해서 git remote -v 명령을 수행하면 된다.

![image](https://user-images.githubusercontent.com/115082613/223654136-644cada0-9dbc-46e6-9967-52e3fc92bfb3.png)

내 원격 저장소의 목록이다. babo, origin 원격 저장소가 있다.

이럴 때에는 git remote rm origin 명령을 통해 원격 저장소를 제거할 수 있다.

![image](https://user-images.githubusercontent.com/115082613/223654507-04d4bf97-39b8-4831-85b8-83c9ff7ea57b.png)

origin 원격저장소가 삭제된 모습이다. babo 원격저장소는 살아있다.

다시 team_1 repository를 origin 원격 저장소로 등록하겠다.

![image](https://user-images.githubusercontent.com/115082613/223654898-5b3dd10c-ba11-4f6a-b8c8-aeb9911e9627.png)

team_1 repository가 다시 등록되었다.