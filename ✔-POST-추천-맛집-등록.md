|Method|Path|Description|
|------|------|-------|
|POST|/register|추천 맛집 등록
---
<img src="https://user-images.githubusercontent.com/69340410/109026208-d90bc800-7702-11eb-86d9-6447c6959db4.png" height="695" width="424">

### Google Custom Search API, Jsoup 라이브러리
- Google Custom Search API : 맛집 대표 사진 URL 가져오기
- Jsoup : 해당 맛집의 연락처, 대표 메뉴와 가격, 주소 가져오기
<br><br>
**대상 사이트** : 식신봇, 망고플레이트, 다이닝 코드

## Request
- 요청 Header
```json
{
    "Content-Type": "application/json"
}
```
- 요청 Body 
```json
{
    "name":"품어떡",
    "category":"한식",
    "ewhaType":"정문"
}
```
## Response
### 😊 Success
- 응답 Body
```json
{
    "success": true
}
```
![image](https://user-images.githubusercontent.com/69340410/109027679-656aba80-7704-11eb-8318-d831cd245b5b.png)

### 😢 Fail
```json
{
    "success": false,
    "message": "이미 존재하는 맛집입니다."
}
```