# Sourcetree_GitFlow_prac

### Sourcetree GitFlow 실습

> Sourcetree에서 GitFlow 전략으로 브랜치를 나누어 관리하는 실습이다.

<br>


#### 파일 연결 & master 생성

처음에는 브랜치가 하나도 없으므로 Sourcetree에 폴더를 연결하고 한 번 커밋해 master 브랜치를 만든다.

![master 생성](../../.github/images/Sourcetree/00_Sourcetree_image.png)

<br>

---

<br>

#### 깃플로우

`깃 플로우...` 버튼을 눌러 저장소를 초기화한다.

![깃 플로우...](../../.github/images/Sourcetree/02_Sourcetree_image.png)

<br>

#### dev 커밋

만들어진 develop에서 파일을 고치고 커밋한다.

![dev 커밋](../../.github/images/Sourcetree/02_1_Sourcetree_image.png)

<br>

---

<br>

#### feature 하위 브랜치 생성, 커밋

dev를 선택한 상태에서 `깃 플로우...`, `새 기능 시작`을 누른다.

![다음 Flow 동작](../../.github/images/Sourcetree/03_Sourcetree_image.png)

feature의 하위 브랜치 `func1`을 만든다.

![새 기능 시작](../../.github/images/Sourcetree/04_Sourcetree_image.png)

파일을 고쳐 func1에 커밋한다.

![func1 커밋](../../.github/images/Sourcetree/04_1_Sourcetree_image.png)

<br>

#### feature 하위 브랜치 재생성, 커밋

dev를 더블클릭해 위치를 옮긴 다음 같은 방법으로 `func2`를 만든다.

![새 기능 시작2](../../.github/images/Sourcetree/05_Sourcetree_image.png)

파일을 고쳐 func2에 커밋한다.

![func2 커밋](../../.github/images/Sourcetree/05_1_Sourcetree_image.png)

<br>

---

<br>

#### dev 브랜치 완료 커밋

`dev`를 더블클릭해 옮긴 뒤 파일을 고치고 커밋한다. dev 브랜치는 삭제하지 않는다.

![dev 커밋](../../.github/images/Sourcetree/06_Sourcetree_image.png)

<br>

#### func1 브랜치 완료(dev로 merge)

<br>

- **방법1** `깃 플로우...` 메뉴 사용

`func1`을 더블클릭한 뒤 `깃 플로우...`, `기능 마무리`, 확인을 누른다. 원래는 브랜치를 삭제하지만 여기서는 확인하려고 남겨 두었다.

![func1 브랜치 완료](../../.github/images/Sourcetree/07_Sourcetree_image.png)

새 커밋이 생기는 non-ff 방식으로 병합된다.

![non-ff 병합](../../.github/images/Sourcetree/08_Sourcetree_image.png)

#### func2 브랜치 완료(dev로 merge)

- **방법2** 직접 병합

`dev`를 더블클릭한 뒤 `func2` 커밋에서 오른쪽 마우스, `병합`, 확인을 누른다.

![func2 브랜치 병합](../../.github/images/Sourcetree/09_Sourcetree_image.png)


> `fast-forward가 가능해도 새 커밋 생성`을 체크하면 non-ff, 체크하지 않으면 ff 병합이 된다.

![병합 확정](../../.github/images/Sourcetree/10_Sourcetree_image.png)

<br>

---

<br>

#### 전체 흐름 확인

![흐름 확인](../../.github/images/Sourcetree/11_Sourcetree_image.png)
