# Eclipse_Git

- [Java 프로젝트와 클래스](#java-프로젝트와-클래스)
- [인코딩 설정](#인코딩-설정)
- [Git 저장소 만들기](#git-저장소-만들기)
- [Git 뷰 열기와 커밋](#git-뷰-열기와-커밋)
- [브랜치 만들기](#브랜치-만들기)
- [브랜치 병합](#브랜치-병합)
- [GitHub 원격 저장소 연결](#github-원격-저장소-연결)
- [프로젝트 가져오기](#프로젝트-가져오기)
- [충돌 해결](#충돌-해결)
- [협업 연습](#협업-연습)

<br>

---

### Java 프로젝트와 클래스

> Git으로 관리할 Java 프로젝트와 클래스를 만든다.

<br>

`File, New, Java Project`에서 이름은 `fullstack_support`, JRE는 `JavaSE-21`로 두고 프로젝트를 만든다.

![Java 프로젝트와 클래스](../../.github/images/Eclipse/NewJavaProject.png)

<br>

`src`에서 오른쪽 마우스, `New, Package`를 선택한다.

![Java 프로젝트와 클래스](../../.github/images/Eclipse/NewPackageMenu.png)

<br>

이름을 `Ch00`으로 해 패키지를 만든다. 같은 이름이 있으면 `Package already exists.` 오류가 난다.

![Java 프로젝트와 클래스](../../.github/images/Eclipse/NewPackageDialog.png)

<br>

만든 `Ch00`에서 `New, Class`를 선택한다.

![Java 프로젝트와 클래스](../../.github/images/Eclipse/NewClassMenu.png)

<br>

이름은 `C01Master`로 하고 `main` 메서드를 체크해 클래스를 만든다.

![Java 프로젝트와 클래스](../../.github/images/Eclipse/NewClassDialog.png)

<br>

---

### 인코딩 설정

> 한글이 깨지지 않게 인코딩을 UTF-8로 바꾼다.

<br>

`Window, Preferences...`를 연다.

![인코딩 설정](../../.github/images/Eclipse/WindowPreferencesMenu.png)

<br>

`General, Workspace`에서 `Text file encoding`을 `UTF-8`로 바꾸고 적용한다.

![인코딩 설정](../../.github/images/Eclipse/EncodingSetting.png)

<br>

`C01Master`에 출력문을 작성한다.

![인코딩 설정](../../.github/images/Eclipse/CodeEditor.png)

<br>

---

### Git 저장소 만들기

> 프로젝트를 Git 저장소로 만든다.

<br>

`Team, Share Project...`에서 `Use or create repository in parent folder of project`를 체크하고 `Create Repository`를 누른다.

![Git 저장소 만들기](../../.github/images/Eclipse/CreateRepository.png)

<br>

`Repository` 열에 `.git`이 생기면 `Finish`를 누른다.

![Git 저장소 만들기](../../.github/images/Eclipse/ShareProjectDone.png)

<br>

프로젝트 이름 옆에 저장소와 브랜치가 표시되고, 커밋 전 파일에는 `?`가 붙는다.

![Git 저장소 만들기](../../.github/images/Eclipse/ProjectTree.png)

<br>

---

### Git 뷰 열기와 커밋

> Git 화면을 열고 첫 커밋을 만든다.

<br>

`Window, Show View, Other...`를 선택한다.

![Git 뷰 열기와 커밋](../../.github/images/Eclipse/ShowViewMenu.png)

<br>

`Git Repositories`와 `Git Staging`을 연다.

![Git 뷰 열기와 커밋](../../.github/images/Eclipse/ShowViewDialog.png)

<br>

파일을 `Staged Changes`로 옮기고 메시지를 써서 커밋하면 `master` 브랜치가 생긴다.

![Git 뷰 열기와 커밋](../../.github/images/Eclipse/GitStagingView.png)

<br>

---

### 브랜치 만들기

> 작업용 브랜치 `develop`을 만들어 커밋한다.

<br>

프로젝트에서 `Team, Switch To, New Branch...`를 선택한다.

![브랜치 만들기](../../.github/images/Eclipse/TeamMenu.png)

<br>

`master`를 바탕으로 `develop`을 만들고, `Check out new branch`를 체크해 바로 이동한다.

![브랜치 만들기](../../.github/images/Eclipse/CreateBranchDevelop.png)

<br>

`develop`에서 `New, Class`를 선택한다.

![브랜치 만들기](../../.github/images/Eclipse/NewClassMenuDevelop.png)

<br>

`C02Develop` 클래스를 만든다.

![브랜치 만들기](../../.github/images/Eclipse/NewClassDialogDevelop.png)

<br>

출력문을 작성하고 `V0.1 Develop`으로 커밋한다.

![브랜치 만들기](../../.github/images/Eclipse/DevelopCode.png)

<br>

---

### 브랜치 병합

> `develop`의 작업을 `master`에 병합한다.

<br>

`Team, Switch To, master`로 이동한 뒤 `Team, Merge...`에서 `develop`을 고르고 `create a merge commit`을 선택한다.

![브랜치 병합](../../.github/images/Eclipse/MergeDialog.png)

<br>

`Already-up-to-date`는 이미 반영되어 있다는 결과다.

![브랜치 병합](../../.github/images/Eclipse/MergeResult.png)

<br>

`Team, Show in History`로 커밋 흐름을 확인한다.

![브랜치 병합](../../.github/images/Eclipse/ShowInHistoryMenu.png)

<br>

---

### GitHub 원격 저장소 연결

> GitHub 저장소를 연결해 커밋을 올린다.

<br>

README 없는 저장소를 GitHub에 만든 뒤, `Remotes`에서 `Create Remote...`를 선택한다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/RemotesMenu.png)

<br>

이름은 `origin`, 설정은 `Configure push`를 고른다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/NewRemote.png)

<br>

`Change...`를 누른다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/ConfigurePush.png)

<br>

저장소 주소와 로그인 정보를 넣고 `Store in Secure Store`를 체크한다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/SourceGitRepository.png)

<br>

<span style="color:brown">`Password`에는 계정 비밀번호가 아니라 Personal Access Token을 넣는다. 토큰은 문서나 저장소에 남기지 않는다.</span>

<br>

`Save`로 설정을 저장한다. `Save and Push`는 바로 올린다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/ConfigurePushDone.png)

<br>

`Git Staging`에서 `Push HEAD...`를 누른다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/CommitMessage.png)

<br>

`master`를 원격의 `master`로 지정하고 `Configure upstream`을 체크한 뒤 푸시한다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/PushBranch.png)

<br>

`[new branch]`가 나오면 성공이다. `develop`도 따로 푸시한다.

![GitHub 원격 저장소 연결](../../.github/images/Eclipse/PushResult.png)

<br>

---

### 프로젝트 가져오기

> 기존 프로젝트를 Eclipse로 가져온다.

<br>

`File, Import...`를 선택한다.

![프로젝트 가져오기](../../.github/images/Eclipse/FileImportMenu.png)

<br>

`Existing Projects into Workspace`를 고른다.

![프로젝트 가져오기](../../.github/images/Eclipse/ImportWizard.png)

<br>

프로젝트 폴더를 지정하고 목록에서 체크한 뒤 `Finish`를 누른다.

![프로젝트 가져오기](../../.github/images/Eclipse/ImportExistingProjects.png)

<br>

---

### 충돌 해결

> 같은 부분을 두 브랜치에서 다르게 고쳐 충돌을 만들고 해결한다.

<br>

`Window, Show View, Other...`를 선택한다.

![충돌 해결](../../.github/images/Eclipse/ShowViewMenuConflict.png)

<br>

`Git Repositories`와 `Git Staging`을 연다.

![충돌 해결](../../.github/images/Eclipse/ShowViewDialogConflict.png)

<br>

`develop`에서 `C01Master`에 `V0.2 develop` 출력문을 넣어 커밋하고, `master`의 같은 자리에는 `V0.2 Master`를 넣어 커밋한다.

![충돌 해결](../../.github/images/Eclipse/ConflictCodeMaster.png)

<br>

`master`에 `develop`을 병합한다.

![충돌 해결](../../.github/images/Eclipse/MergeDialogConflict.png)

<br>

결과가 `Conflicting`으로 나온다.

![충돌 해결](../../.github/images/Eclipse/MergeConflictResult.png)

<br>

| **표시** | **의미** |
| --- | --- |
| `<<<<<<< HEAD` | 현재 브랜치(`master`)의 내용 시작 |
| `=======` | 두 내용의 구분 |
| `>>>>>>> refs/heads/develop` | 병합하려는 브랜치(`develop`)의 내용 끝 |

<br>

파일에 생긴 위 표시를 지우고 남길 코드만 정리해 저장한다.

![충돌 해결](../../.github/images/Eclipse/ConflictMarkers.png)

<br>

파일을 Staged로 올려 커밋한다. 병합 메시지는 자동으로 채워진다.

![충돌 해결](../../.github/images/Eclipse/CommitResolved.png)

<br>

`History`에서 병합 커밋을 확인한다.

![충돌 해결](../../.github/images/Eclipse/HistoryAfterMerge.png)

<br>

`Push HEAD...`로 올린다.

![충돌 해결](../../.github/images/Eclipse/PushHead.png)

<br>

---

### 협업 연습

> 팀 저장소를 받아 본인 브랜치에서 작업한다.

<br>

| **순서** | **설명** |
| --- | --- |
| 1 | 협업용 워크스페이스 폴더를 정해 Eclipse 실행 |
| 2 | 저장소를 `git clone`한 뒤 `Existing Projects into Workspace`로 열기 |
| 3 | 원격 브랜치 `origin/develop`을 로컬 브랜치로 받기 |
| 4 | 본인 브랜치 `feature/이름` 만들기 |
| 5 | 작업한 뒤 `Git Staging`에서 커밋, 푸시 |
| 6 | GitHub에서 이슈에 브랜치를 연결하고, 풀리퀘스트로 확인받아 병합한 뒤 이슈 닫기 |

<br>

협업용 폴더를 워크스페이스로 지정해 Eclipse를 연다.

![협업 연습](../../.github/images/Eclipse/WorkspaceLauncher.png)

<br>

`git clone`한 폴더를 프로젝트로 가져온다.

![협업 연습](../../.github/images/Eclipse/ImportExistingProjectsCollab.png)

<br>

원격 브랜치를 체크아웃할 때 `Check out as New Local Branch`를 선택한다.

![협업 연습](../../.github/images/Eclipse/CheckoutRemoteBranch.png)

<br>

`origin/develop`을 바탕으로 로컬 `develop`을 만든다.

![협업 연습](../../.github/images/Eclipse/CreateBranchFromRemote.png)

<br>

이어서 본인 브랜치 `feature/이름`을 만든다. `Remote Tracking`에서 팀원 브랜치를 확인할 수 있다.

![협업 연습](../../.github/images/Eclipse/GitRepositoriesBranches.png)

<br>

작업한 뒤 `Commit and Push`로 올리고, GitHub에서 풀리퀘스트를 만들어 병합한다.

![협업 연습](../../.github/images/Eclipse/CollabCode.png)

<br>

---

<br>

**Eclipse_Git 요약**

<aside>

> Team 메뉴: Share Project(.git 생성), Switch To(브랜치), Merge, Show in History <br>
Git Repositories와 Git Staging 뷰로 변경 확인과 커밋 <br>
원격은 Remotes의 Create Remote(origin)로 연결하고 토큰으로 인증 <br>
충돌 표시(<<<<<<<, =======, >>>>>>>)를 직접 정리하고 커밋 <br>
협업: clone, import, 원격 브랜치 check out, 본인 브랜치, 이슈, 풀리퀘스트

</aside>

<br>

### Link
[EGit 사용 설명서](https://wiki.eclipse.org/EGit/User_Guide)
