## gitlab flow

**main branch** 매주 스프린트 결과물을 태깅으로만 사용하는 브랜치입니다. 직접 commit 하지 않습니다. 오직 pr을 통해서 코드를 머지합니다. 태깅 0.0.1

**dev branch** main branch에서 파생되는 브렌치로 개발되는 feat 브랜치들이 merge 되는 브랜치입니다. 팀에서 유지되는 가장 최신의 코드 입니다. 직접 commit 하지 않습니다. 오직 pr을 통해서 코드를 머지합니다.

**feat branch** feat branch는 dev branch에서 파생되는 브랜치로 각 기능 단위로 나뉜 브랜치입니다. 실제 브랜치명은 `feat/#{이슈 번호}-feature` 입니다. e.g. `feat/#23-login`

**fix branch** fix branch는 dev branch에서 파생되는 브랜치로 긴급한 버그 수정을 담당하는 브랜치입니다. 실제 브랜침 명은 `fix/#{이슈 번호}-fix 내용` 입니다. e.g. `fix/#123-mainpage-css`