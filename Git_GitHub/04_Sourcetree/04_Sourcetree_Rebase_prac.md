# Sourcetree_Rebase_prac

### Sourcetree Rebase 실습

> 재배치로 커밋 이력을 정리하고, GitHub 저장소에 연동해 원격에서도 해 보는 실습이다.

[재배치 상세 설명](./01_Sourcetree_Guide.md#재배치)

<br>


### Sourcetree 재배치

<br>

#### dev 커밋

03 폴더에 이어서 진행한다. 파일을 고치고 커밋해 develop을 위로 올린다.

![dev 커밋](../../.github/images/Rebase/01_Rebase_image.png)


<br>

---


#### feature 하위 브랜치 생성, 커밋

dev를 선택한 상태에서 `깃 플로우...`, `새 기능 시작`으로 `f1`을 만든다.

![새 기능 시작](../../.github/images/Rebase/02_Rebase_image.png)

파일을 고쳐 f1에 커밋한다.

![f1 커밋](../../.github/images/Rebase/03_Rebase_image.png)

<br>

#### feature 하위 브랜치 재생성, 커밋

dev를 더블클릭해 위치를 옮긴 다음 같은 방법으로 `f2`를 만든다.

![새 기능 시작](../../.github/images/Rebase/04_Rebase_image.png)

파일을 고쳐 f2에 커밋한다.

![f2 커밋](../../.github/images/Rebase/05_Rebase_image.png)

<br>

---

<br>

#### dev 브랜치 완료 커밋

`dev`를 더블클릭해 옮긴 뒤 파일을 고치고 커밋한다.

![dev 커밋](../../.github/images/Rebase/06_Rebase_image.png)

<br>

#### f1 브랜치 완료

| 작업 | 방향 |
| --- | --- |
| 재배치 | 병합할 브랜치 → dev |
| 병합 | dev → 병합할 브랜치 |

<br>

**재배치**: `f1`을 더블클릭한 뒤 `dev` 커밋에서 오른쪽 마우스, `재배치`, `확인`을 누른다.

![재배치](../../.github/images/Rebase/07_Rebase_image.png)

![재배치 확인](../../.github/images/Rebase/08_Rebase_image.png)

![형상 확인](../../.github/images/Rebase/09_Rebase_image.png)

**병합**: `dev`를 더블클릭한 뒤 `f1` 커밋에서 오른쪽 마우스, `병합`을 누르고 `fast-forward가 가능해도 새 커밋 생성`을 체크해 확인한다. 체크하지 않으면 한 줄로 정렬되어 분기를 알아볼 수 없다.

![병합](../../.github/images/Rebase/10_Rebase_image.png)

![병합 확정](../../.github/images/Rebase/11_Rebase_image.png)


`f2`도 같은 방식으로 마무리한다.

#### 최종 흐름 확인

![최종 형상 확인](../../.github/images/Rebase/12_Rebase_image.png)

<br>

---

<br>

### Sourcetree GitHub 원격 재배치

GitHub에서 README가 없는 저장소를 만들고 주소를 복사한다.

1. 복제할 폴더를 만들고 `생성`에서 폴더 경로를 넣는다.
2. `원격`, `추가`를 누른다.
3. `디폴트 원격`을 체크하고 GitHub 주소를 붙여 넣은 뒤 `확인`을 누른다.

![원격 저장소 정보](../../.github/images/Rebase/13_Rebase_image.png)

파일을 넣어 커밋하고 `깃 플로우...`로 dev를 만든 뒤 `push`를 눌러 모든 브랜치를 올린다.

![원격 저장소 push](../../.github/images/Rebase/14_Rebase_image.png)

<br>

---


#### feature 하위 브랜치 생성, 커밋

위와 같은 방법으로 `func1`, `func2`를 만든다.

<br>

**func 커밋**

두 브랜치에 한 번씩 커밋한다.

![func1 커밋](../../.github/images/Rebase/15_Rebase_image.png)

<br>

**dev 완료 커밋**

![dev 커밋](../../.github/images/Rebase/16_Rebase_image.png)

<br>

**재배치**

두 브랜치를 차례로 재배치하고 병합한다.

1. **병합할 브랜치**에 HEAD를 두고 **dev** 위치에서 오른쪽 마우스, `재배치`를 누른다.
2. 한 칸 올라가면 **dev**에 HEAD를 두고 **병합할 브랜치**에서 오른쪽 마우스, `병합`을 누른다. `새 커밋으로 생성`을 체크해야 분기가 남는다.

![01_Sourcetree_image](../../.github/images/Sourcetree/01_Sourcetree_image.png)

모두 마치면 pull, push 순서로 GitHub에 반영한다.
