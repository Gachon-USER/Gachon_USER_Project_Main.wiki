# POSTMAN API LIST PAGE : 

- API Document Page : 

POSTMAN Document : <a href="https://documenter.getpostman.com/view/19534544/2s93m7XMUt#eefe3fb6-f8d5-4024-b511-f7d2dcd14ed8">API LIST Page</a>

# Java Spring API

## 로그인 및 회원가입 기능

1. 회원가입란에 정보를 입력하고 회원가입을 실시& 파이어베이스 Authentication에 등록

<img width="1063" alt="238175978-b22f502b-e53f-450c-a581-c665805d02a6" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/0eed18da-e567-4675-add7-17b4e88169f3">


2.안드로이드 app 에서 그 정보들을 JSON 형태로 서버단에 보낸다


```json
{"user_info":
{
            "UID":"example.com",
            "email":"example@gmail.com",
            "password":"123456",
            "auth":"user"
}
}
```


3. 서버에서는 그 정보를 받아 DB에 저장

<img width="860" alt="스크린샷 2023-05-24 오후 7 08 29" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/d017538c-2f18-4299-bf08-01f1c41f86de">


## 식재료 리스트 관리(Using jpa)

### 1)쿼리(RecipeList을 예시로)

- JPQL을 이용하여 id값을 입력 하면 해당하는 data들을 DB에서 retrieve 해줌

<img width="902" alt="%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-04-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3 06 04" src="https://user-images.githubusercontent.com/97214215/231841953-24bc7f48-fcfb-414c-acd7-061dfaa13b3e.png">

### 2) API요청 예시
-레시피 전체 리스트

<img width="857" alt="스크린샷 2023-05-25 오후 2 33 58" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/4f58ebce-fa3f-41d4-a7a8-f82ae8f9dac9">

<img width="765" alt="스크린샷 2023-05-25 오후 2 32 16" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/05c5a712-f803-4b64-a0b3-803e444cd4e7">

-레시피 재료

<img width="855" alt="스크린샷 2023-05-25 오후 2 35 40" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/197c67b5-8b2d-47a6-9508-7dc4cd38d905">

<img width="819" alt="스크린샷 2023-05-25 오후 2 37 31" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/91f57d6c-e581-4061-a554-1e052b5c65eb">

-레시피 순서

<img width="852" alt="스크린샷 2023-05-25 오후 2 40 25" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/044a0f1f-96df-49d3-899c-8e6a10a90668">

<img width="865" alt="스크린샷 2023-05-25 오후 2 40 40" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/e1cee116-87d3-436a-8c12-e1489ccbb447">



## 사용자 레시피를 등록 기능

어플리케이션에서 사용자가 레시피를 등록할 수 있도록 API개발 하였다

![Untitled 4](https://user-images.githubusercontent.com/97214215/231841411-9b2bae14-76e6-4568-80c4-b6f4c96a419e.png)


사용자가 위의 화면에서 레시피의 정보들을 입력하면 어플리케이션에서 json으로 변환된 정보들이 parameter로 Access Point [http://ec2-43-200-41-187.ap-northeast-2.compute.amazonaws.com:8080/](http://ec2-43-200-41-187.ap-northeast-2.compute.amazonaws.com:8080/)android/saveRecipe 로 post요청됨

<img width="1033" alt="스크린샷 2023-05-25 오후 3 22 30" src="https://github.com/Gachon-USER/Gachon_USER_Project_Main/assets/97214215/6023c6d0-d281-493d-9fb3-88c894c5d2a5">


api서버로 넘겨져온 recipe정보들은 jpa인터페이스를 이용하여 데이터 베이스에저장

<img width="861" alt="%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-04-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9 08 51" src="https://user-images.githubusercontent.com/97214215/231841766-f4f20340-9af6-4679-8143-06cfcc79a5b4.png">

# Python FLASK API

## 음성 인식 챗봇 API 구현.

자체 학습한 명령어 임베딩 및 인텐트, 엔티티 구별 모델에 대한 API 구현

(해당 모델 학습 관련 내용은 ChatBot 페이지 확인)

- ChatBot Document Page : 

ChatBot : <a href="https://github.com/Gachon-USER/Project_Main/wiki/AI-ChatBot">ChatBot Page</a>

- API 제작시 사용한 프레임 워크 : Python Flask 기반의 Flask restx 를 활용

Flask : <a href="https://flask.palletsprojects.com/en/2.3.x/"> Flask </a>

Flask-RESTX : <a href="https://flask-restx.readthedocs.io/en/latest/"> Flask-RESTX </a>


- API 사용시 클라이언트로부터 입력받는 내용 (http/body)

```json
{"chatString":"사용자 명령어 stt 결과"}
```

- API 요청 예시 :

![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/postman_request_chat_timer.png)
![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/postman_request_chat_next.png)
![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/postman_request_chat_before.png)
![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/request_repeat.png)



이때 chatString 내용을 각각 KoBERT 모델, 및 임베딩 → 엔티티 모델에 입력하여 모델 예측 결과를 도출

- API 에서 클라이언트로 보내는 return 값

```json
{
            "intent":"intent_result(명령어 의도분류 결과)",
            "entity":"entity_result(명령어 엔티티 분류 결과)",
            "append":"entity_num(명령어 엔티티 분류 결과에 따른 제어용 변수)",
            "text":"text(명령어 임베딩 결과)"
}
```

- API 요청 return 예시 :

![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/timer_result.png)
![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/next_result.png)
![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/before_result.png)
![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/repeat_result.png)

## 추천 시스템 API 구현.

컨텐츠 베이스 및 협업 필터링 기반 필터링 함수들을 API화.

현재 서비스중인 프로그램의 데이터베이스에서 현재 존재하는 레시피 데이터, 사용자 평점 데이터를 추출하여 데이터셋화 하여 이를 기반으로 유사도 테이블 형성 및 추천 리스트를 생성하는 함수들을 API 를 통해 접근 가능하도록 설계함.

음성인식과 동일한 Python Flask 기반의 Flask restx 를 활용하여 recommend_api를 제작.

- API 사용시 클라이언트로부터 입력받는 내용 (http/body)

```json
{"last_ID" : 0,"user_ID" : 3,"type" : 0,"num" : 5}
```

예시 : 

![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/recommand.png)

last_ID : 사용자가 마지막으로 사용한 아이템에 대한 고유 ID값 → content 기반 추천 시스템에 사용.

user_ID : 사용자 고유 ID 값 → collaborate_filtering 기반 추천시스템에 사용.

type : 추천 시스템의 type을 결정하는 값 (content 기반 시스템의 2가지 종류중 1택)

num : 사용자가 요청하는 추천 리스트의 갯수.

- API 에서 클라이언트로 보내는 return 값

```json
{
            "content_base":"content_result (content 기반 추천 ID 리스트 : int arr)",
            "user_base":"user_result (collaborate_filtering 기반 추천 ID 리스트 : int arr)",
            "num":"request_num (사용자가 요청한 추천 리스트 갯수)"
}
```

예시 : 

![Untitled](https://github.com/Gachon-USER/Gachon_USER_Project_Main/blob/main/img_data/recommand_result.png)
