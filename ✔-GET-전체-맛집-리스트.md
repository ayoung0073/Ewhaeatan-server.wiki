|Method|Path|Description|
|------|------|-------|
|GET|/list/all|전체 맛집 리스트
---
<img src="https://user-images.githubusercontent.com/69340410/109029018-c3e46880-7705-11eb-9b2a-4167a9c70b73.png" height="685" width="395">

## Response
### 😊 Success
- 응답 Body
```json
[
    {
        "id": 1,
        "name": "카페티아라",
        "category": "양식",
        "address": "서울 서대문구 성산로 553 동문빌딩",
        "phone": "02-313-4268",
        "ewhaType": "후문",
        "imageUrl": "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRSOsoyspfuPU5xeUoC0le0-fKby2gJ2kBy9LB9--xCr0NypUea0punhnae",
        "menu": {
            "menuName": "알리오올리오",
            "price": 7500
        },
        "url": "https://www.diningcode.com/profile.php?rid=nj6n06FJaBbv"
    },
    {
        "id": 3,
        "name": "유야케도쿄",
        "category": "일식",
        "address": "서울 서대문구 이화여대3길 28",
        "phone": "02-6401-7991",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcTVgfkPFYuK_U9dX_3BsxPpRW3c1ig96Ew5LDJKVRryAvHY-IgrTkJhp8E",
        "menu": {
            "menuName": "유야케등심돈까스",
            "price": 7900
        },
        "url": "https://www.diningcode.com/profile.php?rid=lV0R4OUazOwH"
    },
    {
        "id": 4,
        "name": "버거앤치즈",
        "category": "양식",
        "address": "서울 서대문구 이화여대5길 8",
        "phone": "02-3291-5050",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcSJz1KTiju-7hkjvN3tE5MAktBKPdQxq-3LeDHAgNV3zP9Z0LMOx3IOlog",
        "menu": {
            "menuName": "붹붹버거",
            "price": 5500
        },
        "url": "https://www.diningcode.com/profile.php?rid=fVnHieAILvH3"
    },
    {
        "id": 5,
        "name": "고냉지",
        "category": "한식",
        "address": "서울 서대문구 연세로2마길 30",
        "phone": "02-313-0845",
        "ewhaType": "신촌",
        "imageUrl": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTASHqoQVZBYCBjUOvKoU-86pGyw286tWjsxbUPtyOPyf_zDQZq6gdgflDc",
        "menu": {
            "menuName": "고냉지 정식",
            "price": 13000
        },
        "url": "https://www.diningcode.com/profile.php?rid=KQ5zWfaxuyt6"
    },
]
```
