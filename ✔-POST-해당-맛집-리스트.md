|Method|Path|Description|
|------|------|-------|
|POST|/list/all|전체 맛집 리스트

<img src="https://user-images.githubusercontent.com/69340410/109389479-2a5cc700-7950-11eb-9758-da907eb92567.png" height="685" width="395">

## Request
- 요청 Header
```json
{
    "Content-Type": "application/json"
}
```
- 요청 Body (**❗❗ 원하는 카테고리 데이터 요청 ❗❗**)
```json
{
    "categories":["양식", "일식"],
    "ewhaTypes":["정문"]
}
```

## Response
- 응답 Body
### 😊 Success
```json
[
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
        "id": 7,
        "name": "빵사이에낀과일",
        "category": "양식",
        "address": "서울 서대문구 이화여대길 57",
        "phone": "02-364-8002",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcT84DuSBYAD1pGFeIu_eDJ4lDnstZQShSJ-iHRo22qebVJt1a4tylVFgqs",
        "menu": {
            "menuName": "떡볶이",
            "price": 4000
        },
        "url": "https://www.mangoplate.com/restaurants/srT9h0at5K"
    },
    {
        "id": 14,
        "name": "연어초밥",
        "category": "일식",
        "address": "서울 서대문구 연세로2길 94 1층 3호",
        "phone": "02-313-2611",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSvchxDcO2S3TE0MKPRfFlkR2BXqQJjwYMbASjp2LDJsPAT0dONzY9YOpd0",
        "menu": {
            "menuName": "연어초밥",
            "price": 8900
        },
        "url": "https://www.diningcode.com/profile.php?rid=pKwznLHG5e0u"
    },
    {
        "id": 15,
        "name": "긴자료코",
        "category": "일식",
        "address": "서울 서대문구 이화여대5길 28",
        "phone": "02-309-5861",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRRvvnzU65Q36i91ygDqVa9-_SpSRRE9lqRCDVIZwIM73j0RGCPBCyH9_I",
        "menu": {
            "menuName": "데미그라스 돈까스",
            "price": 9000
        },
        "url": "https://www.diningcode.com/profile.php?rid=NRwiACAAyd3R"
    },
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
    },
    {
        "id": 19,
        "name": "까이식당",
        "category": "양식",
        "address": "서울특별시 서대문구 대현동 이화여대2가길 24",
        "phone": "070-7570-0871",
        "ewhaType": "정문",
        "imageUrl": "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=w750&src=https%3A%2F%2Fmyplace-phinf.pstatic.net%2F20201127_215%2F1606450816480VQhbG_JPEG%2Fupload_9a15d964c7f5524105cfce4ec946e18e.jpg",
        "menu": {
            "menuName": "치킨라이스",
            "price": 7000
        },
        "url": "https://www.diningcode.com/profile.php?rid=ym46javxTsgT"
    },
    {
        "id": 22,
        "name": "모미지식당",
        "category": "일식",
        "address": "서울시 서대문구 대현동 56-36",
        "phone": "070-4154-2000",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcQcxOieMnvtwy6qfbWdLwWSAbgEOvT2o4UL-2SZvu5ahW_9gFZpj0MY5J0",
        "menu": {
            "menuName": "소고기 가지 덮밥",
            "price": 8500
        },
        "url": "https://www.diningcode.com/profile.php?rid=t9xSgF49klnA"
    },
    {
        "id": 33,
        "name": "호밀밭",
        "category": "양식",
        "address": "서울특별시 서대문구 신촌역로 43",
        "phone": "02-392-5345",
        "ewhaType": "정문",
        "imageUrl": "https://mp-seoul-image-production-s3.mangoplate.com/10362_1423660784616?fit=around|512:512&crop=512:512;*,*&output-format=jpg&output-quality=80",
        "menu": {
            "menuName": "밀크빙수",
            "price": 5500
        },
        "url": "https://www.mangoplate.com/restaurants/uzBwbTsLla"
    },
    {
        "id": 49,
        "name": "파파노다이닝",
        "category": "일식",
        "address": "서울특별시 서대문구 이화여대길 88-14",
        "phone": "02-364-0604",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTcihpXdMuRd_XYu6V1853BehBnF-S0PuxH9eL6Y-gyaL8MgtU2igYcX5s",
        "menu": {
            "menuName": "샤케동정식",
            "price": 9000
        },
        "url": "https://www.diningcode.com/profile.php?rid=jkFHNXT6sw0R"
    },
    {
        "id": 51,
        "name": "마더린러 베이글",
        "category": "양식",
        "address": "서울특별시 서대문구 이화여대5길 5",
        "phone": "070-7758-3030",
        "ewhaType": "정문",
        "imageUrl": "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=w750&src=https%3A%2F%2Fmyplace-phinf.pstatic.net%2F20200610_185%2F1591762987887kEceT_JPEG%2Fupload_79aa4ecc4433e95377495528c4049bf4.jpg",
        "menu": {
            "menuName": "훈제연어 샌드위치(NOVA)",
            "price": 7400
        },
        "url": "https://www.diningcode.com/profile.php?rid=2tXiZ2DDKt0w"
    },
    {
        "id": 54,
        "name": "아건",
        "category": "양식",
        "address": "서울특별시 서대문구 이화여대길 63",
        "phone": "02-364-8771",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTZJDYs8vpHh6TMui9TKjmE4QNnYECRQPs5z0ahyjYR-RN0wyYE5UF7PABm",
        "menu": {
            "menuName": "런치세트 1인",
            "price": 8900
        },
        "url": "https://www.diningcode.com/profile.php?rid=H6zF7nHCyEhG"
    },
    {
        "id": 111,
        "name": "낭만식탁",
        "category": "일식",
        "address": "서울특별시 서대문구 이화여대5길 6",
        "phone": "02-312-1238",
        "ewhaType": "정문",
        "imageUrl": "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcRwn9veHsr4DdU7qE1zMrdiw2o0e-yA4jsuWRUAJaWimi7Z2R4K9qDqZnZ7",
        "menu": {
            "menuName": "갈릭버터 쉬림프",
            "price": 8000
        },
        "url": "https://www.diningcode.com/profile.php?rid=Y4NPZifrDC0n"
    }
]
```

### 😢 Fail
```json
{
    "success": false,
    "message": "해당 맛집이 없습니다"
}
```
<img src="https://user-images.githubusercontent.com/69340410/109389973-3ea1c380-7952-11eb-8029-ac37c87d1777.png" height="685" width="395">
