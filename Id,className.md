# block, page의 id 형식
## block의 id 형식
```
  `block_${pageId}_${middleNumber}_${createTime}`;
```
- pageId : 블록이 있는 페이지의 아이디
- middleNumber: 블럭 아이디의 중간에 들어가는 숫자로 해당 블록이 생성될때의 페이지의 블록 개수를 사용
- createTime: 페이지가 생성된 시간을 string 타입을 변경한 것

## 타입이 page인 block 의 id 형식
```
`page_${middleNumber}_${createTime}`
```
- createTime :페이지가 생성된 시간을 string 타입을 변경한 것
- middleNumber: 타입이 page인 블럭이 있는 페이지의 블록 개수

## page의 id 형식
```
`page_${createTime}`
```
- createTime :페이지가 생성된 시간을 string 타입을 변경한 것

# 글자 일부에 대한 커멘트 클래스 네임
```
const newId = `main_${생성기간}`; 
text__btn-comment ${newId}
```
