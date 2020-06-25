## 프로젝트 명
독거노인, 치매환자를 위한 모니터링 시스템

## 개인별 일정
[agitd](https://github.com/agitated-deduction/elderlyCareSystem/blob/master/web/project_plan_agitd.md) <br>
[chj](https://github.com/agitated-deduction/elderlyCareSystem/blob/master/chj/pjt_plan_chj.md) <br>
[cm](https://github.com/agitated-deduction/elderlyCareSystem/blob/master/cm/project_plan_app.md)<br>
[pjh](https://github.com/agitated-deduction/elderlyCareSystem/blob/master/pjh/project_plan_pjh.txt)<br>


## git 사용법
1. 레포지토리 관리자가 사용자를 추가 한다.
2. 초대받은 사용자는 메일에서 초대 수락한다.
3. 새폴더 만들고  폴더 경로내에서 <br>
```sh
git clone https://github.com/agitated-deduction/elderlyCareSystem.git
```
4. 사용할 자신의 새로운 브랜치를 생성하고, 파일을 푸쉬한다. <br>
저는 이름을 brch_chj 으로 했는데 brch_ 로 통일하면 좋을것 같습니다.

```sh
git checkout -b <brch_chj> 
git add .
git commit -m 'plan'
git remote add origin https://github.com/agitated-deduction/elderlyCareSystem.git
git pull  
git push --set-upstream origin brch_chj
```

