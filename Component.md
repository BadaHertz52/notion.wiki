# block

### BlockBtn

todo, todo done, page, toggle 인 블럭들의 버튼

### BlockContentEditable

블럭 내용의 수정을 담당

### BlockContents ,ListItemMarker ,PageBlockContents,ImageBlockContents ,Contents

블록의 내용에 대한 컴포넌트
```
┣ BlockContents
┃ ┣ ListItemMarker : list 타입의 블럭들의 마커
┃ ┣ PageBlockContents : page 타입 블럭의 내용
┃ ┣ ImageBlockContents : image 타입 블럭의 내용 (이미지 크기 조절하는 버튼과 이미지를 보여주는 ImageBox로 구성 )
┃ ┗ Contents : 그 외의 타입 블럭의 내용
```
### EditableBlock

블럭의 구조와 스타일 관리

### ImageBox

ImageBlockContents 에서 블럭의 이미지를 보여줌

### ListSub

list 타입의 블럭트

### MainBlock

EditableBlock의 자식 요소인 mainBlock을 관리

### MovingTargetBlock

블럭 이동시, 이동되는 블럭을 마우스/터치의 움직임에 따라 화면에 보여주는 컴포넌트

# blockMenu

블럭에 대한 메뉴

### BlockQuickMenu

웹 브라우저 환경에서 블럭에 마우스를 가져다 내면 블럭 왼편에 나타나는 컴포넌트로 블럭을 생성하는 add 버튼과 Menu 컴포넌트를 여는 버튼을 가짐,

메뉴 버튼을 누른채로 마우스를 이동하면, 블럭을 원하는 위치로 이동시킬 수 있음

### BlockStyler

블럭 의 일부 내용을 선택 시 나타나고, 일부 내용에 대한 스타일 변경,링크 추가, 블럭의 타입 변경등을 담당

### BlockStylerSideMenu

BlockStyler의 사이드 메뉴

# color

### ColorInform ,ColorMenu

블럭의 글자 색과 배경색을 변경할 수 있는 버튼인 ColorInform과 이들로 구성된 ColorMenu

# command

### CommandInput

"/"를 선두로 작성 시, CommandMenu 을 열고 글씨를 작성해 블럭 타입을 변경할 수 있음

### CommandMenu

블럭의 타입을 변경하는 메뉴

# comment

### AllComments ,AllCommentsContents

열여져 있는 페이지의 모든 블럭의 커멘트를 보여주는 컴포넌트

### BlockComment

open인 상태인 커멘트가 달린 블럭의 경우, 블럭의 오른편에 나타나서 해당 컴포넌트를 클릭하면 커멘트를 볼 수 있음

### Comment,CommentBlock ,Comments

커멘트를 화면에 보여주는 컴포넌트
```
┣ Comments : 메인 커멘트와 그에 대한 커멘트인 서브 커멘트를 보여줌
┗ Comment : 하나의 커멘트
┗CommentBlock : 커멘트의 내용
```
### CommentInput

커멘트를 추가하거나 편집할 수 있는 컴포넌트

### CommentTool, CommentToolMore

커멘트에 대한 도구로 커멘트 타입 변경, 수정 및 삭제를 할 수 있는 기능을 제공

### ResolveBtn

open인 커멘트를 resolve로 변경 하는 버튼

# containers

## NotionContainer

sideBar,Frame에 필요한 상태과 액션을 관리하는 컨테이너

## TemplatesContainer

template 에 필요한 상태과 액션을 관리하는 컨테이너

# editor

### Editor

사이드 바를 제외한 나머지 부분으로 Frame와 TopBar로 구성됨

# frame

### Frame ,FrameInner

페이지에 대한 컴포넌트

# icon

### EmojiIcon

이모지인 아이콘에 대한 컴포넌트로, 해당 아이콘에 맞는 이모지를 찾아서 화면에 보여줌

### IconMenu

아이콘으로 사용할 수 있는 이모지를 선택할 수 있는 메뉴 컴포넌트

### PageIcon

페이지의 아이콘에 대한 컴포넌트

# linkLoader

### LinkLoader

블록에 링크 삽입 시 사용되는 컴포넌트

### PageItem

블록에 삽입되는 페이지 리스트의 아이템

# menu

### Menu

블럭의 메뉴로 복제,삭제,다른 페이지로 이동,타입 변경,커멘트 추가,컬러 변경등의 기능을 제공

### MobileMenu

모바일 브라우저에서의 블럭 메뉴로 새로운 블록 추가, 삭제 comment 추가, type 변경, 블록 색깔 변경등의 기능을 제공

### MobileSideMenu

MobileMenu의 사이드 메뉴

# modals

ModalPortal : Portal을 이용한 모달 관리

- 모달
  - BlockStylerModal
  - CommandModal
  - DiscardEditModal
  - ExportModal
  - FrameModal
  - IconModal
  - LoaderModal
  - MobileSideMenuModal
  - MovingBlockModal
  - ModalSideBarModal
  - TemplateModal
  - TopBarModal

# notion

### Notion

SideBar,Editor의 부모 컴포넌트

### NotionHelmet

페이지별로 해당 페이지에 맞는 title, favicon, meta tag를 제공하는 component

# page

### EmptyPageContent

블럭이 없는 페이지의 내용에 대한 컴포넌트

### NonePage

유저가 작성한 페이지가 없는 경우를 위한 컴포넌트

### PageHeader

페이지의 아이콘,커버,타이들에 대한 컴포넌트

# pageMenu

### PageBtnList

PageButton 의 모음

### PageButton

이동할 수 있는 페이지에 대한 버튼

### PageMenu

블럭이나 페이지를 다른 페이지로 이동시킬 경우 페이지를 검색할때 검색 결과를 보여주고, 다른 페이지로 이동시켜줌

# result

### Result, ResultList

유저가 특정 페이지를 검색으로 찾을 때, 해당 검색 결과를 보여주는 컴포넌트

# sideBar

### Favorites

유저의 즐겨찾기 목록

### NewPageBtn

새로운 페이지를 생성할 수 있는 버튼

### PageList , PageListItem

페이지 목록

### Private

유저의 모든 페이지를 화면상에 표시

### QuickFindBoard

사이드바에서 페이지를 검색하고, 특정 페이지를 열 수 있는 기능을 제공하는 컴포넌트

### QuickFindBoardOptionBtn

QuickFindBoard에서의 검색 옵션에 대한 컴포넌트

### RecentPages

유저가 최근 방문한 페이지

### SideBar

페이지 목록을 볼 수 있고, 페이지를 열 수 있으며 페이지의 아이콘 또는 타이틀을 수정할 수 있고 페이지를 생성,삭제할 수 있고 Templates,Trash,QuickFindBoard를 열 수 있음

### SideBarFnGroup

사이드바에서 제공하는 기능들에 대한 버튼 모음

### SideBarMoreFn

웹 브라우저 환경에서 사이드바의 페이지 오른쪽의 버튼 클릭 시 나타나는 component로 해당 페이지 에 대한 여러 기능들(삭제,이동,즐겨찾기 추가 또는 제거등)을 제공

# templates

### NewTemplateBtn

새로운 템플릿을 생성할 수 있는 버튼

### Template

### TemplateAlert

템플릿 수정 또는 삭제에 대한 경고창

### TemplateDeleteAlert

템플릿 삭제에 대한 경고창

### TemplateEditAlert

템플릿 수정에 대한 경고창

### Templates

유저의 템플릿들을 보여주고, 수정하고 삭제할 수 있으면 새로운 템플릿을 만들 수 있는 컴포넌트로 TemplateSide, Template로 구성됨

### TemplateSide

사용할 수 있는 템플릿 목록

### UseTemplateBtn

해당 버튼 클릭 시, 해당 템플릿을 페이지에 사용할 수 있음

# topBar

### FontBtn

페이지에 전체적으로 적용될 수 있는 폰트 스타일에 대한 버튼으로, 클릭 시 페이지의 폰트 스타일이 해당 폰트로 변경됨

### TopBar

Editor 상단에 위치해 페이지 경로 표시와 페이지에 대한 여러 기능을 담당하는 버튼들이 있음

### TopBarTool ,TopBarToolMore

TopBar에서 제공하는 기능에 대한 버튼을 담고 있는 컴포넌트

# trash

### Trash

삭제된 페이지 목록과 삭제된 페이지를 영구삭제하거나 복원할 수 있는 기능을 제공

### TrashResultItem

삭제된 페이지를 영구삭제하거나 복원할 수 있는 버튼

# DiscardEditForm

템블릿의 수정된 사항이 있는 채로, 템플릿 창을 닫는 경우 수정된 사항을 취소하고 이전으로 복구할 것 인지 수정된 사항을 반영할 것 인지를 묻는 컴포넌트

# Export

현재 페이지를 pdf,html,markdown으로 내보낼 수 있는 기능을 담당,
현재 페이지를 내보낼 때 해당 페이지의 subPage를 같이 내보낼 것 인지, 해당 페이지 내 이미지들도 같이 내보낼 것인지 선택할 수 있음

# Img

이미지 파일을 webp,jpeg로 변환하는 컴포넌트

# Loader

아이콘이나 페이지 커버에서 이미지 파일을 사용할 경우 사용되는 컴포넌트

# Rename

사이드 바의 페이지 목록이나 페이지 타입인 블록에서 페이지의 타이틀이나 아이콘을 변경할 때 사용되는 컴포넌트

# ScreenOnly

시각적으로는 찾을 수 없지만, 스크린 리더를 통해서 특정 요소에 대한 정보를 알 수 있도록 정보를 제공하는 컴포넌트

# Time

브럭이나 페이지의 생성 또는 수정등의 시간을 보여주는 컴포넌트
