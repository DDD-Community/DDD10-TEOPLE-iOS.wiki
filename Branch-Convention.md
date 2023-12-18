0. 상위 브랜치에 merge할 때에는 반드시 rebase를 진행한다.
1. 브랜치는 크게 `main`, `develop`, `support` 3종류로 구분합니다.
   - `main`: 최초 개발 환경 설정 및 배포 상태(release)만을 관리하는 브랜치
   - `develop`: 출시 및 배포 전 기능 개발을 위한 브랜치
   - `support`: feature, docs, fix, hotfix 등 issue 단위 개발을 위한 브랜치
2. `develop`브랜치를 **Default branch**로 관리한다.
3. support 브랜치의 **사용 목적 및 작업 내용 달성 시, 상위 브랜치로 merge 후 삭제**한다.
4. 모든 브랜치 이름은 **알파벳 소문자만 사용**한다. 
   - 단, support 브랜치의 경우, 이슈 번호를 표기할 때만 숫자를 사용한다.
5. support브랜치는 사용 목적, 이슈 번호, 작업 내용 요약을 Branch naming으로 설정한다.
   - 사용 예시: `사용 목적/이슈 번호/작업 내용 요약`
6. support브랜치의 사용 목적은 Issue 구분을 따른다.
6. support브랜치의 이름에 띄어쓰기가 필요한 경우, `_`(underscore)를 사용한다.
   - 사용 예시: `make_MainViewController`
8. 브랜치 관계도는 아래와 같다.
   ```
   main 
     |
     └── develop
           |
           └── support
   ```


미정
- Release 브랜치를 별도 관리하는 것이 좋을지.