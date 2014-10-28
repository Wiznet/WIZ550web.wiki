# github를 통한 개발 참여
오픈소스 프로젝트에 코드를 기여하기 위한 방법과 몇가지 규칙을 안내합니다.

## 저장소 fork
- 저장소 오른쪽 상단의 [fork]를 눌러 자신의 저장소에 복제할 수 있습니다.
- 복제한 저장소의 코드를 로컬에 clone 및 XE 원본 저장소를 remote에 추가

```
git clone YOUR-REPOSITORY
git remote add upstream git://github.com/xpressengine/xe-core.git
git checkout --branch develop --track upstream/develop
```

## Pull Request
- pull request를 보낼 때는 목적에 맞는 브랜치를 별도 생성해서 사용

```
git branch NEW-FEATURE upstream/develop
```

## 참고사항
- PR은 develop 브랜치로만 보내주세요. master로 보내지 마세요.
- PR을 위한 별도의 브랜치를 생성해서 사용해주세요.
- merge commit이 포함되지 않도록 rebase를 이용 `git rebase upstream/develop`
- 새로운 브랜치로 기존 커밋을 골라 가져올 수 있습니다. `git cherry-pick COMMIT-HASH`
- 절대 수정이 필요한 부분 외 coding convention을 변경하지 말아주세요.

# Contribution Guide

## Issue 작성
Issue 작성 시 참고해주세요.

* 작성하려는 이슈가 이미 있는지 검색 후 등록해주세요. 비슷한 이슈가 있다면 댓글로 추가 내용을 덧붙일 수 있습니다.
* 이슈에는 하나의 문제 또는 제안을 작성해주세요. 절대 하나의 이슈에 2개 이상의 내용을 적지마세요.
* 이슈는 가능한 상세하고 간결하게 작성해주세요
	* 필요하다면 화면을 캡쳐하여 이미지를 업로드할 수 있습니다

## Pull request(PR)
* `master` 브랜치의 코드는 수정하지마세요
* PR은 `develop` 브랜치만 허용합니다.
* `develop` 브랜치를 부모로한 토픽 브랜치를 활용하면 편리합니다.


## Coding Guidelines
코드를 기여할 때 Coding conventions을 따라야합니다.

* 모든 text 파일의 charset은 BOM이 없는 UTF-8입니다
* newline은 UNIX type을 사용합니다. 일부 파일이 다른 type을 사용하더라도 절대 고치지 마세요!
* 들여쓰기는 1개의 탭으로 합니다
* class 선언과 function, if, foreach, for, while 등 중괄호의 `{}`는 다음 줄에 있어야 합니다
	* 마찬가지로 선언 다음에는 공백을 두지 않습니다. ex) CORRECT `if(...)`, INCORRECT `if (...)`
* **Coding convention에 맞지 않는 코드를 발견 하더라도 목적과 관계 없는 코드는 절대 고치지 마세요**

이 자료는 [xpressengine](https://github.com/xpressengine/xe-core/wiki/How-to-contribute) 를 참고하여 변경한 것입니다.