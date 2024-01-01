### AllComments ,AllCommentsContents
  페이지 내의 모든 comment를 보여주는 component

### BlockComment
comment가 달린 block의 경우 block의 오른편에 나타서 이를 클릭하면 해당 comment를 보여주는 component

### BlockComponent ,BlockContentEditable

  - BlockComponent : EditableBlock component 의 자식 component이자 BlockContentEditable의 부모 component로 block의 type별 다른 html element를 보여줌
  - BlockContentEditable : block 의 content에 대한 component로 content를 수정할 수 있음

### BlockFn
   웹 브라우저 환경에서 block에 마우스를 가져다 내면 block 왼편에 나타나는 component로 block을 생성하는 add 버튼과 Menu를 여는 버튼을 가짐

### BlockStyler
   block 의 일부 내용을 선택 시 나타나고, 일부 내용에 대한 스타일 변경,링크 추가, block의 타입 변경등을 담당

### ColorInform, ColorMenu
  block의 글자 색과 배경색을 변경할 수 있는 버튼인 ColorInform과 이들로 구성된 ColorMenu

### CommandBlock
  - block의 타입을 변경함
  - 웹 브라우저에서 "/"를 선두로 block type을 작성함으로써 block type을 변경할 수 있음

### CommentInput
  - block에 대한 comment 를 작성 또는 수정할 수 있는 component
### CommentBlock , Comment,Comments
  - block에 대한 comment를 보여주고 수정 및 삭제할 수 있는 기능을 제공하는 component들
  - CommentBlock :한개의 comment를 보여주고, CommentTool, CommentToolMore를 통해 comment에 대한 기능을 제공함
  - Comment : CommentBlock으로 이루어지며 하나의 block에 대한 mainComment와 subComment를 보여줌
  - Comments :Comment로 이루어지면 하나의 block에 대한 모든 comment를 보여줌

### CommentTool, CommentToolMore
  comment에 대한 도구 component로 comment의 type을 변경하고 comment를 수정 및 삭제하는 기능을 제공함

### DiscardEditForm
 수정 사항이 있을 때 해당 창을 벗어나려 할 때, 수정 사항을 취소할 것인지 아니면 반영할 것 인지에 대한 알림 창

### EditableBlock
   BlockComponent의 부모 component로 block 의 type, block의 subBlocksId의 여부에 따라 다른 html을 보여줌

### EmojiIcon
   sprite로 담긴 이미지에서 특정 이모지의 이미지를 찾아서 이를 화면에 보여줌

### Export
  - 현재 페이지를 pdf,html,markdown으로 내보낼 수 있는 기능을 담당
  - 현재 페이지를 내보낼 때 해당 페이지의 subPage를 같이 내보낼 것 인지, 해당 페이지 내 이미지들도 같이 내보낼 것인지 선택할 수 있음

### Favorites
  유저의 즐겨찾기 목록을 보여줌

### FontBtn
  페이지에 전체적으로 적용될 수 있는 폰트 스타일에 대한 버튼으로, 클릭 시 페이지의 폰트 스타일이 해당 폰트로 변경됨

### Frame
   page를 화면에 보여줌

### IconModal
   아이콘을 추가,수정 시 사용됨

### ImageContent
  - block 타입이 image인 block의 image 파일을 보여주는 component
  - 이미지 상하좌우에 있는 버튼을 통해 이미지의 사이즈를 조절할 수 있음

### ItemTemplate
  - 페이지로 가는 링크, 해당 페이지의 서브 페이지를 볼 수 있는 토글 버튼과 해당 페이지에 대한 도구 버튼을 담고 있는 component
  - ListTemplate의 자식 component

### LinkLoader
 BlockStyler에서 링크를 추가할 때 사용됨

### ListSub
   type이 "numberListArr" 또는 "bulletListArr"인 block을 화면상에서 구현하는 데 사용됨

### ListTemplate
   즐겨찾기 목록처럼 페이지 목록을 화면에서 구현하는데 사용됨

### Loader
  icon이나 cover에서 image 파일을 사용할 경우 사용되는 component

### Menu
   block에 대한 복제,삭제,이동,타입 변경,comment 추가,color 변경등을 할 수 있는 component

### MobileMenu
  모바일 브라우저에서 특정 블록을 선택하면 해당 블럭에대한 여러 기능을 하는 메뉴 

   - 새로운 블록 추가
   - 해당 블록 삭제
   - 해당 블록에 대한 comment 추가
   - 해당 블록의 type 변경
   - 해당 블록에 대한 폰트 색깔, 배경 색깔 설정
   - Menu 창을 여는 기능

### MobileSideBlockMenu
   MobileBlockMenu 의 sideMenu

### MoveTargetBlock
   block의 위치를 이동 시킬 때, 이동되는 block을 화면상에 보여주는 component

### NonePage
 찾는 페이지가 없을 경우 이를 알리는 component

### NotionHelmet
  페이지별로 해당 페이지에 맞는 title, favicon, meta tag를 제공하는 component

### PageIcon
  page.header.icon을 보여주는 component

### PageItem
  - block에 특정 link를 삽입하는 LinkLoader의 자식 component로 page의 icon,title,path를 담고 있음
  - 클릭 시 block에 해당 페이지애 대한 link가 추가됨

### PageMenu
  block이나 page를 다른 page로 이동시킬 경우 page를 검색할때 검색 결과를 보여주고, block이나 page를 다른 page로 이동시켜줌

### Private
   해당 유저의 notion에 모든 페이지가 화면상에 표시되도록하는 component

### QuickFindBoard
   Sidebar에서 page를 검색하고 page 클릭 시 해당 page를 열 수 있는 기능을 담당함

### RecentPages
  유저가 최근 방문한 페이지에 대한 정보를 담고 있는 component

### Rename
   page의 title이나 icon를 변경할 경우 나타나는 component로 해당 component를 통해 title이나 icon을 변경할 수 있음

### ResolveBtn
  comment를 화면상에서 보여주는 "open" 또는 해당 comment가 해결되어서 화면상에 표시할 필요가 없는 "resolve"상태로 변경하는 버튼

### Result
   유저가 특정 페이지를 검색으로 찾을 때, 해당 검색 결과를 보여주는 component

### ScreenOnly 
  시각적으로는 찾을 수 없지만, 스크린 리더를 통해서 특정 element에 대한 정보를 알 수 있도록 정보를 제공하는 component

### SideBar
  페이지 목록을 볼 수 있고, 페이지를 열 수 있으며 페이지의 icon,title을 수정할 수 있고 페이지를 생성,삭제할 수 있고 Templates,Trash,QuickFindBoard를 열 수 있음

### SideBarMoreFn
 SideBar에서 페이지 오른쪽의 버튼 클릭 시 나타나는 component로 해당 페이지 에 대한 여러 기능들(삭제,이동,즐겨찾기 추가 또는 제거등)을 제공

### Templates
   user의 template들을 보여주고, 수정하고 삭제할 수 있으면 새로운 template를 만들 수 있는 component

### Time
   block이나 page의 생성,수정등의 시간을 보여주는 component

### TopBar
   Editor 상단에 위치하는 component로 페이지 경로 표시와 페이지에 대한 여러 기능을 담당하는 버튼들이 있음

### Trash
  삭제된 page들을 볼 수 있고 삭제된 page를 영구삭제하거나 복원할 수 있는 TrashResultItem을 자식 component로 가짐

### TrashResultItem
 Trash에서 검색한 결과들을 보여주고, 삭제된 page의 영구삭제나 복원하는 기능을 제공