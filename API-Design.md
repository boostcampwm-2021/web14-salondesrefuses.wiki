# OpenAPI
[스웨거](http://salondesrefuses.kro.kr/swagger/)

# ~~공통 v0.1.0~~ 스웨어 연동 이후 deprecated 됨.

- path 최상단 prefix `/api` 로 한다.

# 메인

## 메인 케러셀 랜덤 전시회 조회 API

- 랜덤으로 전시회 데이터를 5개 조회

```
GET /exhibitions/random
```

- Response body

```
[
	{
		id: Number,
		title: String,
		artist: {
			id: Number,
			name: String,
			nickname: String,
		}
		description: String,
		started_at: Datetime,
		end_at: Datetime,
	},
*	...*
]
```

## 랜덤한 경매 작품 조회 API

- 랜덤으로 경매중인 데이터 3개 조회

```
GET /art-works/random?status=onSale
```

- Query parameter
    - status - onSale 조회할 작품의 상태
- Response body

```
[
	{
		id: Number,
		artist: {
			id: Number,
			name: String,
			nickname: String,
		},
		title: String,
		type: String,
		price: String,
		description: String,
		status: Enum [경매 안등록, 경매 등록, 경매 완료],
		nft_token: String,
		croped_image_path: String,
	},
	...
]
```

---

# 전시회

## 랜덤으로 전시회 데이터를 15개 조회 API

- random - 같은게 뽑힐 수 있다는 문제발생
- 심도있는 고민 필요..

## 전시회 시작일 기준 최신 전시회 데이터를 15개 조회 API

- 기준 일이 같으면 전시회 id 내림차순

```
GET /exhibitions/newest?page=1
```

- Query parameter
    - page - 가져올 페이지 숫자 15개씩 가져옴
- Response body

```
[
	{
		id: Number,
		title: String,
		artist: {
			id: Number,
			name: String, 
			nickname: String,
		}
		category: [ String, ...]
		art_work_count: Number
		description: String,
		started_at: Datetime,
		end_at: Datetime,
	},
	...
]
```

## 전시회 마감일 기준으로 마감 임박 전시회 데이터 15개 조회 API

- 기준 일이 같으면 전시회 id 내림차순

```
GET /exihibitions/deadline?page=0
```

- Query parameter
    - page - 가져올 페이지 숫자, 15개씩 가져옴

```
[
	{
		id: Number,
		title: String,
		artist: {
			id: Number,
			name: String,
			nickname: String,
			avatar: String
		}
		category: [ String, ...]
		art_works_count: Number
		description: String,
		started_at: Datetime,
		end_at: Datetime,
	},
	...
]
```

## 전시회 등록 API

- 전시회 내용과 작품들을 저장
- 작품 먼저 등록 후 전시회 등록 방법 우선
- 작품 은 전시회 종료시 사라지지 않음.

```
POST /exhibitions
```

- Request body

```
{
	title: String,
	artist_id: Number,
	description: String,
	started_at: Datetime,
	end_at: Datetime,
	thumbnail: Multipart/Form,
  협업 : String
	art_works: [
		{
			title: String,
			artist_id: Number,
			type: String,
			price: String,
			description: String,
			status: default는 경매 미등록
			nft_token: 미정 => 어떤 컴포넌트에서 경매를 지정할지 논의 필요
			image: Multipart/Form,
		},
		...
	],
  // editor 부분 저장 
}
```

## 전시회 세부 조회 API

- 전시회를 전시하기 위한 세부 데이터 조회

```
GET /exhibitions/:id
```

- path parameter
    - id : 전시회 id
- Request body

```
{
	title: String,
	artist: {
		id: Number,
		name: String,
		nickname: String,
		avatar: String
  },
	description: String,
	started_at: Datetime,
	end_at: Datetime,
	thumbnail: String
  협업 : String
	art_works: [
		{
			title: String,
			type: String,
			price: String,
			description: String,
			status: default는 경매 미등록
			nft_token: 미정 => 어떤 컴포넌트에서 경매를 지정할지 논의 필요
			origin_image_path: String
		},
		...
	],
  전시회 전시 방법이 명확하지 않아서 그부분 제외
}
```

---

# 옥션

## 최신순으로 작품 데이터 15개를 조회하는 API

- 경매중인 작품 데이터 15개 조회

```
GET /art-works/newest?status=onSale&page=0
```

- Query Parameter
    - status - 조회할 작품의 상태
    - page - 가져올 페이지 숫자, 레코드 15개씩 가져옴
- Reponse Body

```jsx
[
	{
		id: Number,
		artist: {},
		name: String,
		type: String,
		price: String,
		description: String,
		status: Enum,
		nft_token: String,
		cropped_image_path: String,
	},
	...
]
```

## 경매 작품 상세 조회 API

- 경매중인 작품의 상세 데이터 조회
- prices는 소켓은

```
GET /art-works/:id
```

- Path Parameter
    - id - 작품 id
- Response Body

```
{
	id: Number,
	exhibition_id: Number,
	artist: {},
	name: String,
	type: String,
	price: String,
	description: String,
	status: Enum,
	nft_token: String,
	origin_image_path: String,
	cropped_image_path: String,
	started_at: Datetime,
	end_at: Datetime,
	auction_histories: [
		{
			event,
			price,
			from,
			to,
			created_at,
		},
		...
	]
}
```

## 입찰 내역 저장 Socket

- 소켓 통신
- 경매중인 작품을 입찰했을 때, 해당 내역을 저장

```
POST /art-works/:id/auction-history
```

- Path Variable
    - id - 작품 id
- Request Body

```jsx
{
	auction_id: Number,
	bidder_name: String,
	price: String,
	bidded_at: Datetime,
}
```

---

# 로그인

공부해보고 작성해야 할 듯 합니다.

## Google Login Redirect API

## Google Login Callback API

## Kakao Login Redirect API

## Kakao Login Callback API

---

# 마이페이지

## 내 프로필 조회 API

- 내 프로필 페이지를 전시하기 위한 데이터 조회
- 본인 확인 절차 필요

```
GET /users/:id
```

- Path variable
    - id - 사용자 id
- Response Body

```
{
	id: Number,
	nickname: String,
	sns_id: String,
	description: String,
	avatar: String,
}
```

## 내 프로필 수정 API

- 내 프로필 페이지 데이터 수정
- 본인 확인 절차 필요

```
PUT /user/:id
```

왜 PATCH가 아니라 PUT인가요?

→ 유저의 데이터중 description만 바뀌었다면 description만 바뀌도록 request body에 description만 포함했다면 PATCH라고 생각했을 텐데 개발 편의성을 위해서 변경된 것이 description뿐이라도 nickname, sns_id등 모두 포함하는 API이기 때문입니다. 

- Path variable
    - id - 사용자 id
- Request Body

```
{
	nickname: String,
	sns_id: String,
	description: String,
}
```

## 거래 중인 작품 조회 API

- 본인 확인 절차 필요
- 전부 한번에 보여줄까? / 인피니티 스크롤 할까?

```
GET /users/:id/art-works/transaction?page=1
```

## 입찰된 작품 조회 API

- 본인 확인 절차 필요
- 전부 한번에 보여줌

```
GET /users/:id/art-works/bid
```

## 내 전시회 조회 API

- 본인 확인 절차 필요

```
GET /users/:id/exhibitions
```

## 내 작품 조회 API

- 본인 확인 절차 필요

```
GET /users/:id/art-works
```

## 좋아요 누른 작품 조회 API

- 본인 확인 절차 필요

```
GET /users/:id/
```

---

# 작품 좋아요

## 작품 좋아요 조회 API

- 작품 좋아요 한 리스트 조회

```
GET /users/:id/art-works/interest 
```

- Response body

```
[
  art_work_id, ...
]
```

## 작품 좋아요 등록 API

- 작품을 좋아요 하는 API

```
POST /users/:id/art-works/interest
```