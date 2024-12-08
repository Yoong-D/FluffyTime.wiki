# Fluffy Time Git & GitHub 규칙

## Git 브랜치 전략
### main
- 라이브 서버에 제품으로 출시되는 브랜치
- 배포를 위한 브랜치
- 배포 가능한 상태만을 관리

### dev
- 다음 출시 버전을 대비하여 개발하는 브랜치
- 병합을 위한 브랜치

### feature
- 추가 기능 개발 브랜치
- 각자 개발할 공간인 브랜치

<br>

        각자 개발할 기능을 위한 feature 브랜치 생성 후, 개발을 완료하면 dev 브랜치에 머지



## 브랜치 merge 규칙

1. main 브랜치에는 모든 feature 브랜치를 merge한 후의 상태인 dev 브랜치만을 merge한다
2. main 브랜치에 merge 시에는 팀원 모두의 approve를 받아야한다
3. dev 브랜치에 신규 기능 및 버그 개선 상태를 merge 시에는 팀원 한 명의 approve를 받아야한다
4. feature 브랜치에 merge 시에는 충돌 상태만 확인 후 바로 merge 가능하다

<br>

## 브랜치 이름 규칙

팀원은 각각 구현할 기능을 맡아 알아보기 쉽도록 원격 브랜치 이름을 설정한다
<br>
ex) feature/[기능]
<br>
<br>
이후 상세 기능에 대한 브랜치는 로컬 브랜치를 생성한다
<br>
ex) feature/[기능]-[상세_기능]

| 브랜치 맨 앞 | 설명 |
|---|---|
| feature | 새로운 기능 추가 | 
| fix | 버그 개선 | 
| design | css 레이아웃 수정 | 

<br>
로컬 환경에서 기능 구현 후 자신의 원격 브랜치(feature/[기능])에 push한다
<br>
git push origin feature/[기능]


## Git Commit 컨벤션

gitmoji -c : [커밋에 맞는 gitmoji를 선택합니다]

Enter the commit title : [커밋타입: 작업내용]

Enter the commit message: [자세한 커밋 메시지]



| 아이콘 | 코드 | 설명 | 원문 |
|--------|------|--------------|------------|
| 🎨     | `:art:` | 코드의 구조/형태 개선 | Improve structure/format of the code |
| ⚡️    | `:zap:` | 성능 개선 | Improve performance |
| 🔥     | `:fire:` | 코드/파일 삭제 | Remove code or files |
| 🐛     | `:bug:` | 버그 수정 | Fix a bug |
| 🚑     | `:ambulance:` | 긴급 수정 | Critical hotfix |
| ✨     | `:sparkles:` | 새 기능 | Introduce new features |
| 📝     | `:memo:` | 문서 추가/수정 | Add or update documentation |
| 💄     | `:lipstick:` | UI/스타일 파일 추가/수정 | Add or update the UI and style files |
| 🎉     | `:tada:` | 프로젝트 시작 | Begin a project |
| ✅     | `:white_check_mark:` | 테스트 추가/수정 | Add or update tests |
| 🔒     | `:lock:` | 보안 이슈 수정 | Fix security issues |
| 🔖     | `:bookmark:` | 릴리즈/버전 태그 | Release / Version tags |
| 💚     | `:green_heart:` | CI 빌드 수정 | Fix CI Build |
| 📌     | `:pushpin:` | 특정 버전 의존성 고정 | Pin dependencies to specific versions |
| 👷    | `:construction_worker:` | CI 빌드 시스템 추가/수정 | Add or update CI build system |
| 📈     | `:chart_with_upwards_trend:` | 분석, 추적 코드 추가/수정 | Add or update analytics or track code |
| ♻️    | `:recycle:` | 코드 리팩토링 | Refactor code |
| ➕    | `:heavy_plus_sign:` | 의존성 추가 | Add a dependency |
| ➖    | `:heavy_minus_sign:` | 의존성 제거 | Remove a dependency |
| 🔧     | `:wrench:` | 구성 파일 추가/삭제 | Add or update configuration files |
| 🔨    | `:hammer:` | 개발 스크립트 추가/수정 | Add or update development scripts |
| 🌐    | `:globe_with_meridians:` | 국제화/현지화 | Internationalization and localization |
| 💩    | `:poop:` | 똥싼 코드 | Write bad code that needs to be improved |
| ⏪    | `:rewind:` | 변경 내용 되돌리기 | Revert changes |
| 🔀    | `:twisted_rightwards_arrows:` | 브랜치 합병 | Merge branches |
| 📦    | `:package:` | 컴파일된 파일 추가/수정 | Add or update compiled files or packages |
| 👽    | `:alien:` | 외부 API 변화로 인한 수정 | Update code due to external API changes |
| 🚚    | `:truck:` | 리소스 이동, 이름 변경 | Move or rename resources (e.g., files paths routes) |
| 📄    | `:page_facing_up:` | 라이센스 추가/수정 | Add or update license |
| 💡    | `:bulb:` | 주석 추가/수정 | Add or update comments in source code |
| 🍻    | `:beers:` | 술 취해서 쓴 코드 | Write code drunkenly |
| 🗃    | `:card_file_box:` | 데이터베이스 관련 수정 | Perform database related changes |
| 🔊    | `:loud_sound:` | 로그 추가/수정 | Add or update logs |
| 🙈    | `:see_no_evil:` | .gitignore 추가/수정 | Add or update a .gitignore file |

```
#   [커밋 타입]  리스트
#   feat      : 기능 (새로운 기능)
#   fix       : 버그 (버그 수정)
#   design    : CSS 등 사용자 UI 디자인 변경
#   refactor  : 리팩토링
#   style     : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   docs      : 문서 (문서 추가, 수정, 삭제)
#   test      : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   chore     : 기타 변경사항 (빌드 스크립트 수정 등)
#   post      : 블로그 포스트 추가 (신규 포스트 작성 및 수정)
#   rename    : 파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는 경우
#   remove    : 파일을 삭제하는 작업만 수행한 경우
```

## Git Issue 컨벤션
```
### Title: [feature/(기능)] (이슈 설명)
이슈 제목을 작성해주세요.

### Issue: ✨FEATURE
Feature 작업 사항을 입력해주세요.
- 간단한 기능 명세를 이 부분에 작성합니다.

### Description
설명을 작성하세요.
- 기능이 필요한 이유, 이 기능이 해결할 문제 등을 상세히 기술합니다.
- 기능 구현 시 고려할 사항이나 제약 조건이 있다면 포함합니다.

### ETC
기타사항
- 작업과 관련된 추가 정보나 참고할 리소스 링크를 여기에 기재합니다.
- 팀원 간에 논의된 내용이나 메모를 남길 수 있습니다.
```

```
### Title: [bug/(기능)] (이슈 설명)
이슈 제목을 작성하세요. 

### Issue: 🐛BUG
Bug 내용을 작성해주세요.
- 간단한 버그 명세를 이 부분에 작성합니다.

### Description
설명을 작성하세요. 
- 재현 방법을 구체적으로 작성합니다.
- 기대 결과를 작성합니다.
- 실제 결과를 작성합니다.

### ETC
기타 사항
- 관련 로그, 스크린샷 등을 첨부하거나, 추가로 고려해야 할 사항이 있다면 작성합니다.
```




