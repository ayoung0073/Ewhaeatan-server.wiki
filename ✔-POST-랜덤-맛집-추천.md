|Method|Path|Description|
|------|------|-------|
|POST|/random|랜덤 맛집 추천
---
![image](https://user-images.githubusercontent.com/69340410/105575548-c6bf0700-5daf-11eb-924c-5eabf2c231dd.jpg)
## Request
- 요청 Header
```json
{
    "Content-Type": "application/json"
}
```
- 요청 Body (**❗❗ 원하지 않는 카테고리 데이터 요청 ❗❗**)
```json
{
    "categories":["일식", "중식"],
    "ewhaType":"정문"
}
```
## Response
### 😊 Success
- 응답 Body
```json
{
    "id": 17,
    "name": "반서울",
    "category": "양식",
    "address": "서울특별시 서대문구 대현동 이화여대길 87 2층",
    "phone": "070-8882-0110",
    "ewhaType": "정문",
    "imageUrl": "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQs5zGvNVIRZrnQ_AirC361kkESWIzLod5DtRTXuu9eFqNJ3ZnMNPIIAbE",
    "menu": {
        "menuName": "5가지 버섯을 이용한 크림 파스타",
        "price": 13000
    },
    "url": "https://www.diningcode.com/profile.php?rid=pOcPRLp95mWC"
}
```
<img src="https://user-images.githubusercontent.com/69340410/109022824-8c72bd80-76ff-11eb-9567-0d3c047ffe81.png" height="695" width="424">

### 😢 Fail
```json
{
    "success": false,
    "message": "해당 맛집이 없습니다"
}
```
<img src="https://user-images.githubusercontent.com/69340410/109024761-6c43fe00-7701-11eb-802e-b7edfc5d1876.png" height="685" width="395">