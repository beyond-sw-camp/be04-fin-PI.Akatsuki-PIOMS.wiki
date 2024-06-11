### -Strategy-

**main**

배포 및 최종본, 출시 버전 브랜치

**develop (from main)**

다음 버전을 개발하는 브랜치 

**release (from develop)**

이전 버전 관리를 위한 브랜치

**feature (from develop)**

기능을 개발하는 브랜치

**hotfix (from main)**

출시 버전에서 발생한 버그를 수정하는 브랜치 

### -Branch 예시-

```bash
전체 lowcase로 작성
main
develop
****feature
hotfix
release(대기 - 버전별 관리를 위함)

ex : feature/login
디벨롭(develop) 브랜치에서 새 브랜치를 판다 ->? feature/category

브랜치 구조
main tag 1.1
ㄴ develop
   ㄴ release(폴더)
      ㄴ 0.1
      ㄴ 0.2
   ㄴ feature(폴더)
      ㄴ 기등들
      ㄴ login
      ㄴ category
ㄴ hotfix

```

### -실제 개발 환경에서 사용한 branch 전략-
![image](https://github.com/beyond-sw-camp/be04-fin-PI.Akatsuki-PIOMS/assets/101622086/93a40075-ed9e-46e6-94eb-1824ba65e48c)
