#### Index
  <a href="#notion">1. Notion state에서 사용되는 타입들</a>
   * <a href="#notion-state"> 1) Notion state  </a> 
     * <a href="#notion-state-type"> Notion type </a> 
     * <a href="#notion-action-type">Notion Action type </a>
   * <a href="#page-type">  2) Page type</a> 
   * <a href="#trash-type"> 3) Trash type</a>
   * <a href="#block"> 4) Block  </a>
     * <a href="#block-type"> Block type </a>
     * <a href="#color-type"> ColorType </a> 
     * <a href="#bg-color-type"> BgColorType </a>
     * <a href="#block-style-type"> BlockStyle  </a> 
     * <a href="#block-type-type">BlockType </a> 
     * <a href="#icon-type"> IconType</a> 
   * <a href="#comment-type">5) Comment type </a> 

  <a href="#user"> 2. User state에서 사용되는 타입들</a>
   * <a href="user-state-type"> 1) User State type </a>
   *  <a href="user-action-type"> 2) User Action type </a>

 <a href="#side">3. Sides state에서 사용되는 타입들</a>
  *  <a href="side-state-type"> 1) Side State type </a>
  *  <a href="side-action-type"> 2) Side Action type </a>
----
## <div id="notion"> 1.Notion state에서 사용되는 타입들</div>
* Notion 상태? 

&nbsp; &nbsp; Notion state는 사이트에서 생성되는 page,block,comment들 에 대한 데이터를 가지고 있다.

### <div id="notion-state"> 1) Notion state  </div> 
#### <div id="notion-state-type"> Notion type </div> 
  ```typescript
  type Notion = {
    //모든 page와 template의 id
    pagesId: string[] | null;
    //모든 page와 template
    pages: Page[] | null;
    //부모 page가 없는, 최상위에 있는 page들의 id
    firstPagesId: string[] | null;
    //모든 template의 id
    templatesId: string[] | null;
    // 삭제된 page의 id와 page들
    trash: {
      pagesId: string[] | null;
      pages: TrashPage[] | null;
    };
  };
  ```

#### <div id="notion-action-type">Notion Action type </div>
  ```typescript
  type NotionAction =
    | ReturnType<typeof add_block>
    | ReturnType<typeof edit_block>
    | ReturnType<typeof change_block_to_page>
    | ReturnType<typeof change_page_to_block>
    | ReturnType<typeof delete_block>
    | ReturnType<typeof change_to_sub>
    | ReturnType<typeof raise_block>
    | ReturnType<typeof add_page>
    | ReturnType<typeof duplicate_page>
    | ReturnType<typeof edit_page>
    | ReturnType<typeof move_page_to_page>
    | ReturnType<typeof delete_page>
    | ReturnType<typeof restore_page>
    | ReturnType<typeof clean_trash>
    | ReturnType<typeof add_template>
    | ReturnType<typeof cancel_edit_template>
    | ReturnType<typeof delete_template>;
  ```
### <div id="page-type">  2) Page type</div> 
  ```typescript
  type PageType = typeof page | typeof template;
  type Page = {
    id: string;
    type: PageType;
    header: {
      title: string;
      iconType: IconType;
      icon: string | Emoji | null;
      cover: string | null;
      comments: MainCommentType[] | null;
    };
    // block.firstBlock === true인, 부모 block이 없는 블럭을 firstBlock라고 함
    firstBlocksId: string[] | null;
    blocks: Block[] | null;
    blocksId: string[] | null;
    // 해당 page의 자식 page를 subPage라고 함
    subPagesId: string[] | null;
    // 해당 page의 상위 page의 id를 원소로 하는 배열
    parentsId: string[] | null;
    editTime: string;
    createTime: string;
  };
  ```
### <div id="trash-type"> 3) Trash type</div>
  ```typescript
  type TrashPage = Page & {
    subPages: Page[] | null;
  };
  ```
### <div id="block"> 4) Block</div>
#### <div id-"block-type> Block type </div>
```ts
  type Block = {
    id: string;
    contents: string;
    firstBlock: boolean;
    //해당 block의 자식block을 subBlock이라 함
    subBlocksId: string[] | null;
    //해당 block의 모든 상위 block의 id
    parentBlocksId: string[] | null;
    type: BlockType;
    iconType: IconType;
    icon: string | Emoji | null;
    editTime: string;
    createTime: string;
    style: BlockStyle;
    comments: MainCommentType[] | null;
  };
  ```

 #### <div id="color-type"> ColorType </div> 
 * ColorType?  block의 글자색에 대한 타입입니다

  ```typescript
 
  type ColorType =
    | typeof defaultColor
    | typeof grey
    | typeof orange
    | typeof green
    | typeof blue
    | typeof red;
```
#### <div id="bg-color-type"> BgColorType </div>
 * BgColorType ? block의 배경색에 대한 타입입니다
```ts
  
  type BgColorType =
    | typeof bg_default
    | typeof bg_grey
    | typeof bg_yellow
    | typeof bg_green
    | typeof bg_blue
    | typeof bg_pink;
```
 #### <div id="block-style-type"> BlockStyle  </div> 
 * BlockStyle?  block의 스타일(색상,배경색,너비와 높이)에 대한 타입입니다
```ts
 
  type BlockStyle = {
    color: ColorType;
    bgColor: BgColorType;
    width: undefined | string;
    height: undefined | string;
  };
```
 #### <div id="block-type-type">BlockType </div> 
*BlockType ?  block의 유형 또는 종류
```ts
 
  type BlockType =
    | typeof text
    | typeof toggle
    | typeof todo
    | typeof todo_done
    | typeof image
    | typeof bookmark
    | typeof h1
    | typeof h2
    | typeof h3
    | typeof page
    | typeof numberList
    | typeof bulletList
    | typeof numberListArr
    | typeof bulletListArr;
```
  #### <div id="icon-type"> IconType</div> 
* IconType? block의 icon에 대한 타입으로 block의 type이 page인 경우 해당 page의 icon과 동일합니다. 
```ts
  type IconType = typeof img | typeof emoji | null;
```
  ### <div id="comment-type">5) Comment type </div> 
  💡 comments는 block에 대한 직접적인 comment인 mainComment과 mainComment에 대한 comment인 subComment로 분리됩니다.
```ts
  type SubCommentType = {
    id: string;
    userName: string;
    content: string;
    editTime: string;
    createTime: string;
  };

  type MainCommentType = SubCommentType & {
    type: "open" | "resolve";
    selectedText: null | string;
    subComments: SubCommentType[] | null;
    subCommentsId: string[] | null;
  };
```

## <div id="user"> 2.User state에서 사용되는 타입들 </div>
* User state?
 해당 Notion을 사용하는 유저에 대한 데이터 (유저명,이메일,즐겨찾기 목록과 최근 방문한 페이지 목록)를 가집니다.

### <div id="user-state-type"> 1) User State type </div>

```typescript
type UserState = {
  userName: string;
  userEmail: string;
  favorites: string[] | null;
  //최근에 방문한 page의 id
  recentPagesId: string[] | null;
};
```
### <div id="user-action-type"> 2) User Action type </div>

```typescript
type UserAction =
  | ReturnType<typeof add_favorites>
  | ReturnType<typeof remove_favorites>
  | ReturnType<typeof add_recent_page>
  | ReturnType<typeof clean_recent_page>;
```

## <div id="Side"> 3. Side state에서 사용되는 타입들 </div>

### <div id="side-state-type"> 1) Side State type </div>

  ```typescript
  type SideAppear =
    | typeof lock
    | typeof float
    | typeof floatHide
    | typeof close;

  type Side = {
    appear: SideAppear;
  };
  ```

### <div id="side-action-type"> Side Action type </div>

  ```typescript
  type SideAction = ReturnType<typeof change_side>;
  ```

