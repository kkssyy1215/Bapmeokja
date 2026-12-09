# 통합 테스트 API 요청·응답 로그

- 생성 시각: 2026-12-10 02:02:12
- 대상 서버: `http://127.0.0.1:8080/v1`
- 총 요청 수: 138

민감 값(비밀번호, 토큰, 기기 토큰)은 `***`로 가렸습니다. 긴 응답은 잘라서 표시했습니다.

## 1. `GET /v1/auth/check/username?value=qaad512b147` → 200 (24ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "isDuplicated": false
  },
  "message": "사용 가능합니다.",
  "timestamp": "2026-12-09T17:01:50.502676216Z"
}
```

## 2. `GET /v1/auth/check/email?value=qaad512b147%40example.com` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "isDuplicated": false
  },
  "message": "사용 가능합니다.",
  "timestamp": "2026-12-09T17:01:50.510638925Z"
}
```

## 3. `GET /v1/auth/check/email?value=not-an-email` → 400 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "이메일 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:01:50.516210633Z"
}
```

## 4. `GET /v1/auth/check/nickname?value=%ED%81%90%EC%97%90%EC%9D%B4d512b1` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "isDuplicated": false
  },
  "message": "사용 가능합니다.",
  "timestamp": "2026-12-09T17:01:50.521455341Z"
}
```

## 5. `POST /v1/auth/register` → 201 (457ms)

Request
```json
{
  "username": "qaad512b147",
  "email": "qaad512b147@example.com",
  "nickname": "큐에이d512b1",
  "name": "테스트",
  "password": "***",
  "passwordConfirm": "***",
  "agreeTerms": true,
  "agreePrivacy": true
}
```
Response
```json
{
  "success": true,
  "data": {
    "userId": "u_996",
    "nickname": "큐에이d512b1",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:01:50.978868008Z"
}
```

## 6. `POST /v1/auth/register` → 201 (457ms)

Request
```json
{
  "username": "qab35febe2d",
  "email": "qab35febe2d@example.com",
  "nickname": "큐에이35febe",
  "name": "테스트",
  "password": "***",
  "passwordConfirm": "***",
  "agreeTerms": true,
  "agreePrivacy": true
}
```
Response
```json
{
  "success": true,
  "data": {
    "userId": "u_997",
    "nickname": "큐에이35febe",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:01:51.601129550Z"
}
```

## 7. `POST /v1/auth/register` → 409 (6ms)

Request
```json
{
  "username": "qaad512b147",
  "email": "qaad512b147@example.com",
  "nickname": "큐에이d512b1",
  "name": "테스트",
  "password": "***",
  "passwordConfirm": "***",
  "agreeTerms": true,
  "agreePrivacy": true
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "이미 사용 중인 아이디입니다.",
  "errorCode": "AUTH_002",
  "timestamp": "2026-12-09T17:01:51.608603175Z"
}
```

## 8. `POST /v1/auth/register` → 400 (7ms)

Request
```json
{
  "username": "qawa6c616e6",
  "email": "qawa6c616e6@example.com",
  "nickname": "큐에이a6c616",
  "name": "테스트",
  "password": "***",
  "passwordConfirm": "***",
  "agreeTerms": true,
  "agreePrivacy": true
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "비밀번호는 영문, 숫자, 특수문자를 포함하여 8자 이상이어야 합니다.",
  "errorCode": "VALID_003",
  "timestamp": "2026-12-09T17:01:51.616299384Z"
}
```

## 9. `POST /v1/auth/register` → 400 (3ms)

Request
```json
{
  "username": "qam99b955a0",
  "email": "qam99b955a0@example.com",
  "nickname": "큐에이99b955",
  "name": "테스트",
  "password": "***",
  "passwordConfirm": "***",
  "agreeTerms": true,
  "agreePrivacy": true
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "비밀번호가 일치하지 않습니다.",
  "errorCode": "VALID_004",
  "timestamp": "2026-12-09T17:01:51.620518092Z"
}
```

## 10. `POST /v1/auth/register` → 400 (2ms)

Request
```json
{
  "username": "qatd47e220c",
  "email": "qatd47e220c@example.com",
  "nickname": "큐에이d47e22",
  "name": "테스트",
  "password": "***",
  "passwordConfirm": "***",
  "agreeTerms": false,
  "agreePrivacy": true
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "이용약관 및 개인정보처리방침에 동의해주세요.",
  "errorCode": "VALID_005",
  "timestamp": "2026-12-09T17:01:51.623177592Z"
}
```

## 11. `GET /v1/auth/check/username?value=qaad512b147` → 200 (3ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "isDuplicated": true
  },
  "message": "이미 사용 중입니다.",
  "timestamp": "2026-12-09T17:01:51.627371425Z"
}
```

## 12. `POST /v1/auth/login` → 200 (454ms)

Request
```json
{
  "username": "qaad512b147",
  "password": "***"
}
```
Response
```json
{
  "success": true,
  "data": {
    "accessToken": "***",
    "refreshToken": "***",
    "isNewUser": true,
    "userId": "u_996",
    "nickname": "큐에이d512b1"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:01:52.080658384Z"
}
```

## 13. `POST /v1/auth/login` → 401 (453ms)

Request
```json
{
  "username": "qaad512b147",
  "password": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "아이디 또는 비밀번호를 확인해주세요.",
  "errorCode": "AUTH_001",
  "timestamp": "2026-12-09T17:01:52.534271176Z"
}
```

## 14. `POST /v1/auth/login` → 200 (457ms)

Request
```json
{
  "username": "qab35febe2d",
  "password": "***"
}
```
Response
```json
{
  "success": true,
  "data": {
    "accessToken": "***",
    "refreshToken": "***",
    "isNewUser": true,
    "userId": "u_997",
    "nickname": "큐에이35febe"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:01:52.991924176Z"
}
```

## 15. `POST /v1/auth/token/refresh` → 200 (14ms)

Request
```json
{
  "refreshToken": "***"
}
```
Response
```json
{
  "success": true,
  "data": {
    "accessToken": "***",
    "refreshToken": "***"
  },
  "message": "토큰이 재발급되었습니다.",
  "timestamp": "2026-12-09T17:01:53.006161009Z"
}
```

## 16. `POST /v1/auth/token/refresh` → 401 (3ms)

Request
```json
{
  "refreshToken": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "유효하지 않은 토큰입니다. 다시 로그인해주세요.",
  "errorCode": "AUTH_003",
  "timestamp": "2026-12-09T17:01:53.011271176Z"
}
```

## 17. `GET /v1/users/profile` → 401 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "유효하지 않은 토큰입니다. 다시 로그인해주세요.",
  "errorCode": "AUTH_003",
  "timestamp": "2026-12-09T17:01:53.015593926Z"
}
```

## 18. `GET /v1/users/profile` → 401 (1ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "유효하지 않은 토큰입니다. 다시 로그인해주세요.",
  "errorCode": "AUTH_003",
  "timestamp": "2026-12-09T17:01:53.017901468Z"
}
```

## 19. `POST /v1/users/profile/initial` → 200 (4ms)

Request
```json
{
  "gender": "F",
  "age": 23,
  "height": 162.0,
  "weight": 55.0,
  "activityLevel": "LIGHT",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 1800,
    "carbGoalGram": 225,
    "proteinGoalGram": 113,
    "fatGoalGram": 50,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:01:53.022790176Z"
}
```

## 20. `POST /v1/users/profile/initial` → 400 (12ms)

Request
```json
{
  "gender": "F",
  "age": 0,
  "height": 162.0,
  "weight": 55.0,
  "activityLevel": "LIGHT",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "must be greater than or equal to 1",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:01:53.119487718Z"
}
```

## 21. `POST /v1/users/profile/initial` → 200 (6ms)

Request
```json
{
  "gender": "M",
  "age": 23,
  "height": 175.0,
  "weight": 70.0,
  "activityLevel": "LIGHT",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2300,
    "carbGoalGram": 288,
    "proteinGoalGram": 144,
    "fatGoalGram": 64,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:01:53.126538301Z"
}
```

## 22. `GET /v1/nothing/here` → 404 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "요청한 정보를 찾을 수 없습니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:01:53.131998343Z"
}
```

## 23. `DELETE /v1/users/profile` → 405 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "지원하지 않는 요청 방식입니다.",
  "errorCode": "VALID_012",
  "timestamp": "2026-12-09T17:01:53.135255551Z"
}
```

## 24. `POST /v1/diet/analyze` → 415 (2ms)

Request
```json
{
  "image": "x"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "지원하지 않는 요청 형식입니다.",
  "errorCode": "VALID_013",
  "timestamp": "2026-12-09T17:01:53.138187343Z"
}
```

## 25. `GET /v1/users/profile` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이d512b1",
    "name": "테스트",
    "email": "qaad512b147@example.com",
    "gender": "F",
    "age": 23,
    "height": 162.0,
    "weight": 55.0,
    "activityLevel": "LIGHT",
    "goal": "MAINTAIN",
    "dailyCalorieGoal": 1800,
    "carbGoalGram": 225,
    "proteinGoalGram": 113,
    "fatGoalGram": 50,
    "isPreciseMode": false,
    "notification": {
      "pushEnabled": true,
      "waterReminderEnabled": true,
      "breakfastTime": "08:00",
      "lunchTime": "12:00",
      "dinnerTime": "18:30",
      "expiryAlertEnabled": true
    },
    "defaultBudget": {
      "diningOut": 10000,
      "homeCooking": 8000
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:01:53.142943926Z"
}
```

## 26. `PUT /v1/users/profile` → 200 (6ms)

Request
```json
{
  "weight": 53.5,
  "goal": "LOSE"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 1300,
    "carbGoalGram": 163,
    "proteinGoalGram": 81,
    "fatGoalGram": 36,
    "isPreciseMode": false
  },
  "message": "프로필이 수정되었습니다.",
  "timestamp": "2026-12-09T17:01:53.149220718Z"
}
```

## 27. `PUT /v1/users/settings/notification` → 200 (12ms)

Request
```json
{
  "pushEnabled": true,
  "breakfastTime": "08:30",
  "lunchTime": "12:30",
  "dinnerTime": "19:00"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "알림 설정이 저장되었습니다.",
  "timestamp": "2026-12-09T17:01:53.242216926Z"
}
```

## 28. `PUT /v1/users/settings/notification` → 400 (3ms)

Request
```json
{
  "breakfastTime": "25:99"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "알림 시각은 HH:mm 형식으로 입력해주세요.",
  "errorCode": "VALID_010",
  "timestamp": "2026-12-09T17:01:53.245702801Z"
}
```

## 29. `PUT /v1/users/settings/budget` → 200 (7ms)

Request
```json
{
  "diningOut": 12000,
  "homeCooking": 8000
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "예산 기본값이 저장되었습니다.",
  "timestamp": "2026-12-09T17:01:53.253628051Z"
}
```

## 30. `PUT /v1/users/settings/budget` → 400 (4ms)

Request
```json
{
  "diningOut": -1
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "must be greater than or equal to 0",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:01:53.331731384Z"
}
```

## 31. `POST /v1/users/devices` → 200 (10ms)

Request
```json
{
  "deviceToken": "***",
  "platform": "IOS"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "디바이스가 등록되었습니다.",
  "timestamp": "2026-12-09T17:01:53.342432384Z"
}
```

## 32. `POST /v1/users/devices` → 400 (3ms)

Request
```json
{
  "deviceToken": "***",
  "platform": "WINDOWS"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:01:53.346234843Z"
}
```

## 33. `GET /v1/home/dashboard` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이d512b1",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 1300,
    "calorieConsumed": 0,
    "calorieRemaining": 1300,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 163,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "protein": {
      "goalGram": 81,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "fat": {
      "goalGram": 36,
      "consumedGram": 0.0,
      "percentage": 0
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:01:53.351093426Z"
}
```

## 34. `POST /v1/diet/analyze` → 200 (11258ms)

Request
```json
{
  "form": {},
  "files": {
    "image": "salad.png (image/png, 89306B)"
  }
}
```
Response
```json
{
  "success": true,
  "data": {
    "analyzeId": "anl_d78898f761824ac2",
    "foodName": "소고기 쌀국수",
    "totalCalorie": 450,
    "totalCarb": 65.0,
    "totalProtein": 25.0,
    "totalFat": 10.0,
    "items": [
      {
        "itemId": "itm_fe8cc5710f824dd9",
        "name": "소고기 쌀국수",
        "weightGram": 600.0,
        "calorie": 450,
        "carb": 65.0,
        "protein": 25.0,
        "fat": 10.0
      }
    ]
  },
  "message": "AI 분석이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:04.608758376Z"
}
```

## 35. `POST /v1/diet/analyze` → 400 (3ms)

Request
```json
{
  "form": {
    "note": "no image"
  },
  "files": {}
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "이미지를 첨부해주세요.",
  "errorCode": "VALID_020",
  "timestamp": "2026-12-09T17:02:04.694680167Z"
}
```

## 36. `POST /v1/diet/analyze` → 400 (2ms)

Request
```json
{
  "form": {},
  "files": {
    "image": "anim.gif (image/gif, 6B)"
  }
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "jpg, jpeg, png, heic 이미지만 업로드할 수 있습니다.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:04.697296042Z"
}
```

## 37. `GET /v1/diet/items/itm_fe8cc5710f824dd9` → 200 (12ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "itemId": "itm_fe8cc5710f824dd9",
    "name": "소고기 쌀국수",
    "totalWeightGram": 600.0,
    "totalCalorie": 450,
    "carb": 65.0,
    "protein": 25.0,
    "fat": 10.0,
    "sodium": 1200.0,
    "cholesterol": 50.0,
    "ingredients": [
      {
        "name": "소고기 쌀국수",
        "weightGram": 600.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.708564751Z"
}
```

## 38. `GET /v1/diet/items/itm_fe8cc5710f824dd9` → 404 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 음식 항목입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:04.715889376Z"
}
```

## 39. `GET /v1/diet/items/item_does_not_exist` → 404 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 음식 항목입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:04.721085001Z"
}
```

## 40. `POST /v1/diet/records` → 201 (9ms)

Request
```json
{
  "analyzeId": "anl_d78898f761824ac2",
  "mealType": "LUNCH",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": [
    {
      "itemId": "itm_fe8cc5710f824dd9",
      "name": "소고기 쌀국수",
      "weightGram": 600.0,
      "calorie": 450,
      "carb": 65.0,
      "protein": 25.0,
      "fat": 10.0
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_db90c10f8ab44db4",
    "eatenAt": "2026-12-09T17:02:04Z",
    "totalCalorie": 450
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:04.730783084Z"
}
```

## 41. `POST /v1/diet/records` → 404 (7ms)

Request
```json
{
  "analyzeId": "anl_d78898f761824ac2",
  "mealType": "LUNCH",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": [
    {
      "itemId": "itm_fe8cc5710f824dd9",
      "name": "소고기 쌀국수",
      "weightGram": 600.0,
      "calorie": 450,
      "carb": 65.0,
      "protein": 25.0,
      "fat": 10.0
    }
  ]
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 분석 결과입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:04.818183334Z"
}
```

## 42. `POST /v1/diet/records/manual` → 201 (7ms)

Request
```json
{
  "mealType": "BREAKFAST",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": [
    {
      "name": "그릭요거트",
      "weightGram": 150,
      "calorie": 140,
      "carb": 8,
      "protein": 15,
      "fat": 5
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_44987aa155534204"
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:04.826424792Z"
}
```

## 43. `POST /v1/diet/records/manual` → 400 (3ms)

Request
```json
{
  "mealType": "BREAKFAST",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": []
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "must not be empty",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:04.829754209Z"
}
```

## 44. `POST /v1/diet/records/manual` → 400 (3ms)

Request
```json
{
  "mealType": "BREAKFAST",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": [
    {
      "name": "그릭요거트",
      "weightGram": 150,
      "calorie": -10,
      "carb": 8,
      "protein": 15,
      "fat": 5
    }
  ]
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "must be greater than or equal to 0",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:04.833147251Z"
}
```

## 45. `GET /v1/diet/calendar?year=2026&month=12` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "year": 2026,
    "month": 12,
    "recordedDates": [
      "2026-12-10"
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.837746626Z"
}
```

## 46. `GET /v1/diet/calendar?year=2026&month=13` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "연도와 월의 범위를 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:04.840497251Z"
}
```

## 47. `GET /v1/diet/records?date=2026-12-10` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "date": "2026-12-10",
    "totalCalorie": 590,
    "records": [
      {
        "recordId": "rec_db90c10f8ab44db4",
        "mealType": "LUNCH",
        "eatenAt": "2026-12-09T17:02:04Z",
        "thumbnailUrl": "/uploads/diet/98efeae1cfee4513a46c073f3f61185e.png",
        "foodName": "소고기 쌀국수",
        "totalWeightGram": 600.0,
        "totalCalorie": 450,
        "carb": 65.0,
        "protein": 25.0,
        "fat": 10.0
      },
      {
        "recordId": "rec_44987aa155534204",
        "mealType": "BREAKFAST",
        "eatenAt": "2026-12-09T17:02:04Z",
        "foodName": "그릭요거트",
        "totalWeightGram": 150.0,
        "totalCalorie": 140,
        "carb": 8.0,
        "protein": 15.0,
        "fat": 5.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.844544459Z"
}
```

## 48. `GET /v1/diet/records?date=2026-13-40` → 400 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:04.850810417Z"
}
```

## 49. `GET /v1/diet/calendar?year=abc&month=12` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:04.853394292Z"
}
```

## 50. `GET /v1/diet/records/rec_db90c10f8ab44db4` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_db90c10f8ab44db4",
    "analyzeId": "anl_d78898f761824ac2",
    "mealType": "LUNCH",
    "eatenAt": "2026-12-09T17:02:04Z",
    "thumbnailUrl": "/uploads/diet/98efeae1cfee4513a46c073f3f61185e.png",
    "foodName": "소고기 쌀국수",
    "totalWeightGram": 600.0,
    "totalCalorie": 450,
    "carb": 65.0,
    "protein": 25.0,
    "fat": 10.0,
    "items": [
      {
        "itemId": "itm_fe8cc5710f824dd9",
        "name": "소고기 쌀국수",
        "weightGram": 600.0,
        "calorie": 450,
        "carb": 65.0,
        "protein": 25.0,
        "fat": 10.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.857914001Z"
}
```

## 51. `GET /v1/diet/records/rec_db90c10f8ab44db4` → 404 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 식단 기록입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:04.863703209Z"
}
```

## 52. `PUT /v1/diet/records/rec_44987aa155534204` → 200 (8ms)

Request
```json
{
  "mealType": "DINNER",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": [
    {
      "name": "그릭요거트",
      "weightGram": 200,
      "calorie": 190,
      "carb": 10,
      "protein": 20,
      "fat": 7
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_44987aa155534204"
  },
  "message": "식단이 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:04.871942376Z"
}
```

## 53. `PUT /v1/diet/records/rec_44987aa155534204` → 404 (6ms)

Request
```json
{
  "mealType": "DINNER",
  "eatenAt": "2026-12-09T17:02:04Z",
  "items": [
    {
      "name": "그릭요거트",
      "weightGram": 200,
      "calorie": 190,
      "carb": 10,
      "protein": 20,
      "fat": 7
    }
  ]
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 식단 기록입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:04.945549167Z"
}
```

## 54. `GET /v1/diet/foods/search?keyword=%EB%8B%AD` → 200 (16ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "foods": [
      {
        "foodId": "food_004",
        "name": "닭가슴살",
        "baseWeightGram": 100.0,
        "calorie": 165,
        "carb": 0.0,
        "protein": 31.0,
        "fat": 3.6
      }
    ],
    "totalCount": 1,
    "page": 0,
    "size": 20,
    "hasNext": false
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.960405126Z"
}
```

## 55. `GET /v1/diet/foods/search?keyword=%EC%A1%B4%EC%9E%AC%ED%95%98%EC%A7%80%EC%95%8A%EB%8A%94%EC%9D%8C%EC%8B%9D%EB%AA%85xyz` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "foods": [],
    "totalCount": 0,
    "page": 0,
    "size": 20,
    "hasNext": false
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.969146042Z"
}
```

## 56. `GET /v1/home/dashboard` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이d512b1",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 1300,
    "calorieConsumed": 640,
    "calorieRemaining": 660,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 163,
      "consumedGram": 75.0,
      "percentage": 46
    },
    "protein": {
      "goalGram": 81,
      "consumedGram": 45.0,
      "percentage": 56
    },
    "fat": {
      "goalGram": 36,
      "consumedGram": 17.0,
      "percentage": 47
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.976168584Z"
}
```

## 57. `GET /v1/statistics/daily?date=2026-12-10` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "date": "2026-12-10",
    "calorieGoal": 1300,
    "calorieConsumed": 640,
    "caloriePercentage": 49,
    "carb": {
      "goalGram": 163,
      "consumedGram": 75.0,
      "percentage": 46
    },
    "protein": {
      "goalGram": 81,
      "consumedGram": 45.0,
      "percentage": 56
    },
    "fat": {
      "goalGram": 36,
      "consumedGram": 17.0,
      "percentage": 47
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:04.982519709Z"
}
```

## 58. `GET /v1/statistics/weekly?startDate=2026-12-07` → 200 (8ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "startDate": "2026-12-07",
    "endDate": "2026-12-13",
    "daily": [
      {
        "date": "2026-12-07",
        "calorieConsumed": 0,
        "calorieGoal": 1300,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-08",
        "calorieConsumed": 0,
        "calorieGoal": 1300,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-09",
        "calorieConsumed": 0,
        "calorieGoal": 1300,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-10",
        "calorieConsumed": 640,
        "calorieGoal": 1300,
        "carbPercentage": 46,
        "proteinPercentage": 56,
        "fatPercentage": 47
      },
      {
        "date": "2026-12-11",
        "calorieConsumed": 0,
        "calorieGoal": 1300,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-12",
        "calorieConsumed": 0,
        "calorieGoal": 1300,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-13",
        "calorieConsumed": 0,
        "calorieGoal": 1300,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      }
    ],
    "weeklyAvgCalorie":
... (생략)
```

## 59. `GET /v1/statistics/monthly?year=2026&month=12` → 200 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "year": 2026,
    "month": 12,
    "daily": [
      {
        "date": "2026-12-01",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-02",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-03",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-04",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-05",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-06",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-07",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-08",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-09",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-10",
        "calorieConsumed": 640,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-11",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-12",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-13",
        "calorieConsumed": 0,
        "calorieGoal": 1300
      },
      {
        "date": "2026-12-14",
        "cal
... (생략)
```

## 60. `GET /v1/ai/feedback/daily?date=2026-12-10` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "period": "2026-12-10",
    "periodType": "DAILY",
    "calorieAnalysis": {
      "consumed": 640,
      "goal": 1300,
      "comment": "오늘 목표 칼로리보다 660kcal 부족하게 섭취했습니다."
    },
    "nutritionBalance": {
      "carbPercentage": 46,
      "proteinPercentage": 56,
      "fatPercentage": 47,
      "comment": "탄수화물·단백질·지방 섭취가 부족합니다."
    },
    "suggestions": [
      "현미밥, 고구마, 통곡물처럼 천천히 소화되는 탄수화물을 식사에 더해보세요.",
      "견과류, 아보카도, 올리브유 같은 불포화지방을 적당량 더해보세요."
    ],
    "overallFeedback": "탄수화물 섭취가 가장 부족합니다. 다음 식사에서 해당 영양소를 먼저 보충해보세요."
  },
  "message": "AI 피드백 생성 완료",
  "timestamp": "2026-12-09T17:02:05.001379459Z"
}
```

## 61. `GET /v1/ai/feedback/weekly?startDate=2026-12-07` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "period": "2026-12-07 ~ 2026-12-13",
    "periodType": "WEEKLY",
    "calorieAnalysis": {
      "avgConsumed": 640,
      "goal": 1300,
      "comment": "이번 주 평균 목표 칼로리보다 660kcal 부족하게 섭취했습니다."
    },
    "nutritionBalance": {
      "avgCarbPercentage": 46,
      "avgProteinPercentage": 56,
      "avgFatPercentage": 47,
      "comment": "탄수화물·단백질·지방 섭취가 부족합니다."
    },
    "suggestions": [
      "현미밥, 고구마, 통곡물처럼 천천히 소화되는 탄수화물을 식사에 더해보세요.",
      "견과류, 아보카도, 올리브유 같은 불포화지방을 적당량 더해보세요."
    ],
    "overallFeedback": "탄수화물 섭취가 가장 부족합니다. 다음 식사에서 해당 영양소를 먼저 보충해보세요."
  },
  "message": "AI 피드백 생성 완료",
  "timestamp": "2026-12-09T17:02:05.006059251Z"
}
```

## 62. `GET /v1/ai/feedback/monthly?year=2026&month=12` → 200 (3ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "period": "2026-12-01 ~ 2026-12-31",
    "periodType": "MONTHLY",
    "calorieAnalysis": {
      "avgConsumed": 640,
      "goal": 1300,
      "comment": "이번 달 평균 목표 칼로리보다 660kcal 부족하게 섭취했습니다."
    },
    "nutritionBalance": {
      "avgCarbPercentage": 46,
      "avgProteinPercentage": 56,
      "avgFatPercentage": 47,
      "comment": "탄수화물·단백질·지방 섭취가 부족합니다."
    },
    "suggestions": [
      "현미밥, 고구마, 통곡물처럼 천천히 소화되는 탄수화물을 식사에 더해보세요.",
      "견과류, 아보카도, 올리브유 같은 불포화지방을 적당량 더해보세요."
    ],
    "overallFeedback": "탄수화물 섭취가 가장 부족합니다. 다음 식사에서 해당 영양소를 먼저 보충해보세요."
  },
  "message": "AI 피드백 생성 완료",
  "timestamp": "2026-12-09T17:02:05.009900126Z"
}
```

## 63. `GET /v1/statistics/daily?date=yesterday` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:05.012191584Z"
}
```

## 64. `GET /v1/ai/feedback/monthly?year=2026&month=0` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "연도와 월의 범위를 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:05.014979126Z"
}
```

## 65. `GET /v1/menu/recommend/summary` → 200 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "date": "2026-12-10",
    "calorieRemaining": 660,
    "calorieGoal": 1300,
    "calorieConsumed": 640,
    "carb": {
      "percentage": 46
    },
    "protein": {
      "percentage": 56
    },
    "fat": {
      "percentage": 47
    },
    "defaultBudget": {
      "diningOut": 12000,
      "homeCooking": 8000
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:05.020214417Z"
}
```

## 66. `GET /v1/menu/recommend/dining-out?budget=15000` → 200 (13ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "recommendedCategories": [
      {
        "categoryId": "cat_005",
        "categoryName": "간편식",
        "reason": "탄수화물 보충과 균형 잡힌 식사에 도움이 됩니다.",
        "estimatedCost": 3000,
        "isWithinBudget": true,
        "itemId": "menu_107",
        "menuName": "불닭 삼각김밥 2개"
      },
      {
        "categoryId": "cat_010",
        "categoryName": "분식",
        "reason": "탄수화물 보충과 균형 잡힌 식사에 도움이 됩니다.",
        "estimatedCost": 3400,
        "isWithinBudget": true,
        "itemId": "menu_077",
        "menuName": "참치 주먹밥 2개"
      },
      {
        "categoryId": "cat_005",
        "categoryName": "간편식",
        "reason": "탄수화물 보충과 균형 잡힌 식사에 도움이 됩니다.",
        "estimatedCost": 3500,
        "isWithinBudget": true,
        "itemId": "menu_012",
        "menuName": "주먹밥 세트"
      },
      {
        "categoryId": "cat_005",
        "categoryName": "간편식",
        "iconUrl": "https://images.unsplash.com/photo-1498654896293-37aacf113fd9?auto=format&fit=crop&w=600&q=80",
        "reason": "탄수화물 보충과 균형 잡힌 식사에 도움이 됩니다.",
        "estimatedCost": 3800,
        "isWithinBudget": true,
        "itemId": "menu_009",
        "menuName": "참치 야채 김밥"
      },
      {
        "categoryId": "cat_005",
        "categoryName": "간편식",
        "reason": "탄수화물 보충과 균형 잡힌 식사에 도움이 됩니다.",
        "estimatedCost": 3900,
        "isWithinBudget": true,
        "itemId": "menu_017",
        "menuName": "컵 떡볶이"
      },
      {
        "categoryId": "cat_005",
        "cate
... (생략)
```

## 67. `GET /v1/menu/categories/cat_005/items?budget=15000` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "categoryName": "간편식",
    "items": [
      {
        "itemId": "menu_107",
        "name": "불닭 삼각김밥 2개",
        "calorie": 408.0,
        "carb": 72.0,
        "protein": 12.0,
        "fat": 8.0,
        "avgPrice": 3000,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_012",
        "name": "주먹밥 세트",
        "calorie": 390.0,
        "carb": 68.0,
        "protein": 12.0,
        "fat": 7.0,
        "avgPrice": 3500,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_009",
        "name": "참치 야채 김밥",
        "imageUrl": "https://images.unsplash.com/photo-1498654896293-37aacf113fd9?auto=format&fit=crop&w=600&q=80",
        "calorie": 420.0,
        "carb": 62.0,
        "protein": 16.0,
        "fat": 11.0,
        "avgPrice": 3800,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_017",
        "name": "컵 떡볶이",
        "calorie": 430.0,
        "carb": 84.0,
        "protein": 9.0,
        "fat": 6.0,
        "avgPrice": 3900,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_020",
        "name": "고구마와 달걀 세트",
        "calorie": 330.0,
        "carb": 46.0,
        "protein": 15.0,
        "fat": 9.0,
        "avgPrice": 3900,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_013",
        "name": "유부초밥 세트",
        "calorie": 410.0,
        "carb": 70.0,
        "protein": 11.0,
        "fat": 9.0,
        "avgPrice": 4000,
 
... (생략)
```

## 68. `GET /v1/menu/categories/cat_none/items` → 404 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 메뉴 카테고리입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.048657001Z"
}
```

## 69. `GET /v1/menu/items/menu_107` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "itemId": "menu_107",
    "name": "불닭 삼각김밥 2개",
    "calorie": 408.0,
    "carb": 72.0,
    "protein": 12.0,
    "fat": 8.0,
    "ingredients": [
      {
        "name": "밥",
        "weightGram": 170.0
      },
      {
        "name": "닭고기",
        "weightGram": 30.0
      },
      {
        "name": "소스",
        "weightGram": 20.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:05.056545542Z"
}
```

## 70. `GET /v1/menu/items/menu_none` → 404 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 메뉴입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.062947417Z"
}
```

## 71. `GET /v1/menu/nearby-stores?lat=37.4985&lng=127.028&categoryId=cat_001&radius=1000` → 403 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "위치 정보 동의가 필요한 기능입니다.",
  "errorCode": "AUTH_020",
  "timestamp": "2026-12-09T17:02:05.070741876Z"
}
```

## 72. `POST /v1/users/location-consent` → 200 (8ms)

Request
```json
{
  "agreed": true
}
```
Response
```json
{
  "success": true,
  "data": {
    "locationConsentGranted": true
  },
  "message": "설정이 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:05.079117167Z"
}
```

## 73. `POST /v1/users/location-consent` → 400 (4ms)

Request
```json
{}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "must not be null",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:05.083724084Z"
}
```

## 74. `GET /v1/menu/nearby-stores?lat=37.4985&lng=127.028&categoryId=cat_001&radius=1000` → 200 (218ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "stores": [
      {
        "storeId": "kakao_1966702420",
        "name": "오트보트",
        "address": "서울 강남구 테헤란로4길 6",
        "lat": 37.4976616530141,
        "lng": 127.029277989673,
        "distance": 146,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/1966702420"
      },
      {
        "storeId": "kakao_1785716874",
        "name": "프레퍼스 다이어트푸드 강남직영점",
        "address": "서울 강남구 테헤란로1길 30",
        "lat": 37.5002894076549,
        "lng": 127.02752951251,
        "distance": 203,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/1785716874"
      },
      {
        "storeId": "kakao_1299177397",
        "name": "폴인포케 강남역점",
        "address": "서울 강남구 테헤란로1길 32",
        "lat": 37.5003948408765,
        "lng": 127.027462827992,
        "distance": 216,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/1299177397"
      },
      {
        "storeId": "kakao_63121054",
        "name": "오샐러드 강남점",
        "address": "서울 강남구 강남대로84길 15",
        "lat": 37.49682718044277,
        "lng": 127.02983969550976,
        "distance": 247,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/63121054"
      },
      {
        "storeId": "kakao_1071075387",
    
... (생략)
```

## 75. `GET /v1/menu/nearby-stores?lat=37.4985&lng=127.028&categoryId=cat_001&radius=1500&keyword=%EC%97%B0%EC%96%B4+%EC%95%84%EB%B3%B4%EC%B9%B4%EB%8F%84+%ED%8F%AC%EC%BC%80` → 200 (104ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "stores": [
      {
        "storeId": "kakao_1966702420",
        "name": "오트보트",
        "address": "서울 강남구 테헤란로4길 6",
        "lat": 37.4976616530141,
        "lng": 127.029277989673,
        "distance": 146,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/1966702420"
      },
      {
        "storeId": "kakao_1785716874",
        "name": "프레퍼스 다이어트푸드 강남직영점",
        "address": "서울 강남구 테헤란로1길 30",
        "lat": 37.5002894076549,
        "lng": 127.02752951251,
        "distance": 203,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/1785716874"
      },
      {
        "storeId": "kakao_1299177397",
        "name": "폴인포케 강남역점",
        "address": "서울 강남구 테헤란로1길 32",
        "lat": 37.5003948408765,
        "lng": 127.027462827992,
        "distance": 216,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/1299177397"
      },
      {
        "storeId": "kakao_63121054",
        "name": "오샐러드 강남점",
        "address": "서울 강남구 강남대로84길 15",
        "lat": 37.49682718044277,
        "lng": 127.02983969550976,
        "distance": 247,
        "menus": [],
        "source": "kakao",
        "category": "샐러드",
        "placeUrl": "http://place.map.kakao.com/63121054"
      },
      {
        "storeId": "kakao_1071075387",
    
... (생략)
```

## 76. `GET /v1/menu/nearby-stores?lat=123&lng=127.028&categoryId=cat_001&radius=1000` → 400 (21ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:05.429139793Z"
}
```

## 77. `GET /v1/menu/nearby-stores?lat=north&lng=127.028&categoryId=cat_001&radius=1000` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:05.432429543Z"
}
```

## 78. `POST /v1/fridge/ingredients` → 201 (8ms)

Request
```json
{
  "ingredients": [
    {
      "name": "닭가슴살",
      "quantity": 2,
      "unit": "팩",
      "expiryDate": "2026-12-10"
    },
    {
      "name": "두부",
      "quantity": 1,
      "unit": "모"
    },
    {
      "name": "현미밥",
      "quantity": 1,
      "unit": "공기"
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "registeredCount": 3
  },
  "message": "재료가 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:05.441037209Z"
}
```

## 79. `POST /v1/fridge/ingredients` → 400 (4ms)

Request
```json
{
  "ingredients": [
    {
      "name": "우유",
      "quantity": 0,
      "unit": "개"
    }
  ]
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "수량은 0보다 커야 합니다.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:05.519448959Z"
}
```

## 80. `GET /v1/fridge/ingredients` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "ingredients": [
      {
        "ingredientId": "ing_773a4c839c52407c",
        "name": "닭가슴살",
        "quantity": 2.0,
        "unit": "팩",
        "expiryDate": "2026-12-10",
        "isExpiringSoon": true
      },
      {
        "ingredientId": "ing_a80577c4c4ea4a5f",
        "name": "현미밥",
        "quantity": 1.0,
        "unit": "공기",
        "isExpiringSoon": false
      },
      {
        "ingredientId": "ing_dcf3df2c40bd44a9",
        "name": "두부",
        "quantity": 1.0,
        "unit": "모",
        "isExpiringSoon": false
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:05.524699543Z"
}
```

## 81. `PUT /v1/fridge/ingredients/ing_dcf3df2c40bd44a9` → 200 (9ms)

Request
```json
{
  "quantity": 3,
  "unit": "모"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "재료가 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:05.534170501Z"
}
```

## 82. `PUT /v1/fridge/ingredients/ing_dcf3df2c40bd44a9` → 404 (7ms)

Request
```json
{
  "quantity": 9,
  "unit": "모"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 재료입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.622093584Z"
}
```

## 83. `GET /v1/menu/recommend/home-cooking?budget=10000` → 200 (14ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "recommendedCategories": [
      {
        "categoryId": "hcat_086",
        "categoryName": "달걀찜과 밥",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
        "estimatedCost": 1900,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_095",
        "categoryName": "두부 부침과 양념장",
        "reason": "냉장고에 있는 재료를 활용할 수 있습니다.",
        "estimatedCost": 2100,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_042",
        "categoryName": "양배추 달걀볶음",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
        "estimatedCost": 2200,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_088",
        "categoryName": "스크램블 토스트",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
        "estimatedCost": 2300,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_093",
        "categoryName": "김치전",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
        "estimatedCost": 2300,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_094",
        "categoryName": "감자전",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
        "estimatedCost": 2300,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_020",
        "categoryName": "순두부 달걀국",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
        "estimatedCost": 2400,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_004",
        "categoryName": "달걀 볶음밥",
       
... (생략)
```

## 84. `GET /v1/menu/recipes?categoryId=hcat_086&budget=10000` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "categoryName": "달걀찜과 밥",
    "recipes": [
      {
        "recipeId": "recipe_089",
        "name": "달걀찜과 밥",
        "calorie": 410.0,
        "carb": 62.0,
        "protein": 18.0,
        "fat": 10.0,
        "cookingTimeMinutes": 15,
        "difficulty": "EASY",
        "estimatedCost": 1900,
        "isWithinBudget": true
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:05.644105376Z"
}
```

## 85. `GET /v1/menu/recipes?categoryId=hcat_none` → 404 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 레시피 카테고리입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.650028084Z"
}
```

## 86. `GET /v1/menu/recipes/recipe_089` → 200 (11ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "recipeId": "recipe_089",
    "name": "달걀찜과 밥",
    "calorie": 410.0,
    "carb": 62.0,
    "protein": 18.0,
    "fat": 10.0,
    "cookingTimeMinutes": 15,
    "difficulty": "EASY",
    "estimatedCost": 1900,
    "ingredients": [
      {
        "name": "달걀",
        "amount": "3개",
        "alternatives": []
      },
      {
        "name": "밥",
        "amount": "150g",
        "alternatives": []
      },
      {
        "name": "대파",
        "amount": "15g",
        "alternatives": []
      }
    ],
    "steps": [
      {
        "stepNo": 1,
        "description": "달걀을 풀어 간을 합니다."
      },
      {
        "stepNo": 2,
        "description": "나머지 재료를 준비합니다."
      },
      {
        "stepNo": 3,
        "description": "약불에서 부드럽게 익혀 담습니다."
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:05.659039626Z"
}
```

## 87. `GET /v1/menu/recipes/recipe_none` → 404 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 레시피입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.665788918Z"
}
```

## 88. `POST /v1/menu/recommend/leftover` → 200 (53ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "categoryName": "남은 재료 추천",
    "recipes": [
      {
        "recipeId": "recipe_022",
        "name": "된장국과 현미밥",
        "calorie": 400.0,
        "carb": 66.0,
        "protein": 16.0,
        "fat": 8.0,
        "cookingTimeMinutes": 20,
        "difficulty": "EASY",
        "estimatedCost": 2700,
        "isWithinBudget": true
      },
      {
        "recipeId": "recipe_001",
        "name": "닭가슴살 달걀 볶음밥",
        "imageUrl": "https://images.unsplash.com/photo-1512058564366-18510be2db19?auto=format&fit=crop&w=1000&q=80",
        "calorie": 535.0,
        "carb": 66.0,
        "protein": 39.0,
        "fat": 12.0,
        "cookingTimeMinutes": 20,
        "difficulty": "EASY",
        "estimatedCost": 5200,
        "isWithinBudget": true
      },
      {
        "recipeId": "recipe_060",
        "name": "닭가슴살 두부 샐러드",
        "calorie": 298.0,
        "carb": 16.0,
        "protein": 36.0,
        "fat": 10.0,
        "cookingTimeMinutes": 15,
        "difficulty": "EASY",
        "estimatedCost": 5400,
        "isWithinBudget": true
      },
      {
        "recipeId": "recipe_098",
        "name": "두부 부침과 양념장",
        "calorie": 280.0,
        "carb": 12.0,
        "protein": 22.0,
        "fat": 16.0,
        "cookingTimeMinutes": 15,
        "difficulty": "EASY",
        "estimatedCost": 2100,
        "isWithinBudget": true
      },
      {
        "recipeId": "recipe_104",
        "name": "계란 두부찜",
        "calorie": 262.0,
    
... (생략)
```

## 89. `GET /v1/menu/recipes/recipe_089/shopping-list` → 200 (9ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "recipeId": "recipe_089",
    "recipeName": "달걀찜과 밥",
    "estimatedTotalCost": 1900,
    "shoppingItems": [
      {
        "name": "달걀",
        "requiredAmount": "3개",
        "inFridge": false,
        "products": [
          {
            "mallName": "네이버쇼핑",
            "productName": "달걀 상품 보기",
            "price": 633,
            "productUrl": "https://search.shopping.naver.com/search/all?query=%EB%8B%AC%EA%B1%80"
          },
          {
            "mallName": "쿠팡",
            "productName": "달걀 상품 보기",
            "price": 633,
            "productUrl": "https://www.coupang.com/np/search?q=%EB%8B%AC%EA%B1%80"
          }
        ]
      },
      {
        "name": "밥",
        "requiredAmount": "150g",
        "inFridge": false,
        "products": [
          {
            "mallName": "네이버쇼핑",
            "productName": "밥 상품 보기",
            "price": 633,
            "productUrl": "https://search.shopping.naver.com/search/all?query=%EB%B0%A5"
          },
          {
            "mallName": "쿠팡",
            "productName": "밥 상품 보기",
            "price": 633,
            "productUrl": "https://www.coupang.com/np/search?q=%EB%B0%A5"
          }
        ]
      },
      {
        "name": "대파",
        "requiredAmount": "15g",
        "inFridge": false,
        "products": [
          {
            "mallName": "네이버쇼핑",
            "productName": "대파 상품 보기",
            "price": 633,
            "productUrl": "https://search.sho
... (생략)
```

## 90. `GET /v1/menu/recipes/recipe_none/shopping-list` → 404 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 레시피입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.735466418Z"
}
```

## 91. `DELETE /v1/fridge/ingredients/ing_dcf3df2c40bd44a9` → 404 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 재료입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:05.740815043Z"
}
```

## 92. `DELETE /v1/fridge/ingredients/ing_dcf3df2c40bd44a9` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "재료가 삭제되었습니다.",
  "timestamp": "2026-12-09T17:02:05.747001501Z"
}
```

## 93. `POST /v1/community/analyze-image` → 200 (2455ms)

Request
```json
{
  "form": {},
  "files": {
    "image": "rice.png (image/png, 89306B)"
  }
}
```
Response
```json
{
  "success": true,
  "data": {
    "foodName": "소고기 쌀국수",
    "calorie": 450,
    "carb": 65.0,
    "protein": 25.0,
    "fat": 10.0
  },
  "message": "AI 분석이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:08.286054044Z"
}
```

## 94. `POST /v1/community/analyze-image` → 400 (7ms)

Request
```json
{
  "form": {},
  "files": {
    "image": "a.txt (text/plain, 5B)"
  }
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "jpg, jpeg, png, heic 이미지만 업로드할 수 있습니다.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:08.294594377Z"
}
```

## 95. `POST /v1/community/posts` → 201 (23ms)

Request
```json
{
  "form": {
    "content": "QA 통합 테스트 게시글",
    "calorie": 620,
    "carb": 86,
    "protein": 27,
    "fat": 18
  },
  "files": {
    "image": "bap.png (image/png, 89306B)"
  }
}
```
Response
```json
{
  "success": true,
  "data": {
    "postId": "post_24b3c4a7e84c45ef"
  },
  "message": "게시글이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:08.317951169Z"
}
```

## 96. `POST /v1/community/posts` → 201 (8ms)

Request
```json
{
  "form": {
    "content": "음식 이름 저장 확인",
    "foodName": "닭가슴살 포케",
    "calorie": 521
  },
  "files": {}
}
```
Response
```json
{
  "success": true,
  "data": {
    "postId": "post_ea3f0efabfba4e0b"
  },
  "message": "게시글이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:08.406886294Z"
}
```

## 97. `DELETE /v1/community/posts/post_ea3f0efabfba4e0b` → 200 (10ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "게시글이 삭제되었습니다.",
  "timestamp": "2026-12-09T17:02:08.485643794Z"
}
```

## 98. `POST /v1/community/posts` → 400 (3ms)

Request
```json
{
  "form": {
    "content": "   "
  },
  "files": {}
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "게시글 내용을 입력해주세요.",
  "errorCode": "VALID_010",
  "timestamp": "2026-12-09T17:02:08.490014211Z"
}
```

## 99. `GET /v1/community/posts?page=0&size=20` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "postId": "post_24b3c4a7e84c45ef",
        "title": "QA 통합 테스트 게시글",
        "authorNickname": "큐에이d512b1",
        "createdAt": "2026-12-09T17:02:08.309024Z",
        "thumbnailUrl": "/v1/uploads/community/4f10b95e4d3646c482b797c24781fb4d.png",
        "likeCount": 0,
        "commentCount": 0,
        "isLiked": false
      },
      {
        "postId": "post_9fcfb99d6d4740ca",
        "title": "답글 테스트 1796835649171",
        "authorNickname": "e2emxgdjw5vlo",
        "createdAt": "2026-12-09T17:00:51.510540Z",
        "likeCount": 0,
        "commentCount": 0,
        "isLiked": false
      },
      {
        "postId": "post_0643cd1bd98c4b85",
        "title": "수정 후 글",
        "authorNickname": "e2emxgdjsxd7d",
        "createdAt": "2026-12-09T17:00:48.324382Z",
        "thumbnailUrl": "/v1/uploads/community/8b37d8db00f6431a99a2d3f3a309cf58.jpg",
        "likeCount": 0,
        "commentCount": 1,
        "isLiked": false
      },
      {
        "postId": "post_b66dae7b47bf4338",
        "title": "E2E 글 1796835636652",
        "authorNickname": "e2emxgdjmi4wo",
        "createdAt": "2026-12-09T17:00:39.003332Z",
        "likeCount": 1,
        "commentCount": 1,
        "isLiked": false
      },
      {
        "postId": "post_bbd66455a5fe42f7",
        "title": "답글 테스트 1794971832000",
        "authorNickname": "e2emwljvtmo68",
        "createdAt": "2026-11-18T03:17:14.369745Z",
        "likeCount": 0,
       
... (생략)
```

## 100. `GET /v1/community/posts?page=0&size=999` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:08.500252002Z"
}
```

## 101. `GET /v1/community/posts?page=first` → 400 (1ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "입력값의 범위 또는 형식을 확인해주세요.",
  "errorCode": "VALID_011",
  "timestamp": "2026-12-09T17:02:08.502456044Z"
}
```

## 102. `GET /v1/community/posts/post_24b3c4a7e84c45ef` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "postId": "post_24b3c4a7e84c45ef",
    "content": "QA 통합 테스트 게시글",
    "imageUrl": "/v1/uploads/community/4f10b95e4d3646c482b797c24781fb4d.png",
    "authorNickname": "큐에이d512b1",
    "createdAt": "2026-12-09T17:02:08.309024Z",
    "likeCount": 0,
    "isLiked": false,
    "commentCount": 0,
    "nutritionInfo": {
      "foodName": "식사",
      "calorie": 620,
      "carb": 86.0,
      "protein": 27.0,
      "fat": 18.0
    },
    "comments": []
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:08.508593836Z"
}
```

## 103. `GET /v1/uploads/community/4f10b95e4d3646c482b797c24781fb4d.png` → 200 (3ms)

Request
```json
(없음)
```
Response
```json
<89306 bytes>
```

## 104. `GET /v1/uploads/community/..%2F..%2Fetc%2Fpasswd` → 400 (2ms)

Request
```json
(없음)
```
Response
```json
<435 bytes>
```

## 105. `PUT /v1/community/posts/post_24b3c4a7e84c45ef` → 403 (5ms)

Request
```json
{
  "content": "남의 글 수정 시도"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "본인의 게시글만 수정할 수 있습니다.",
  "errorCode": "AUTH_020",
  "timestamp": "2026-12-09T17:02:08.520202127Z"
}
```

## 106. `PUT /v1/community/posts/post_24b3c4a7e84c45ef` → 200 (6ms)

Request
```json
{
  "content": "QA 수정된 게시글"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "게시글이 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:08.526253794Z"
}
```

## 107. `POST /v1/community/posts/post_24b3c4a7e84c45ef/comments` → 201 (7ms)

Request
```json
{
  "content": "맛있어 보여요"
}
```
Response
```json
{
  "success": true,
  "data": {
    "commentId": "cmt_38b07acf756e45b2"
  },
  "message": "댓글이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:08.533764127Z"
}
```

## 108. `POST /v1/community/posts/post_24b3c4a7e84c45ef/comments` → 400 (2ms)

Request
```json
{
  "content": ""
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "댓글 내용을 입력해주세요.",
  "errorCode": "VALID_010",
  "timestamp": "2026-12-09T17:02:08.537152461Z"
}
```

## 109. `PUT /v1/community/posts/post_24b3c4a7e84c45ef/comments/cmt_38b07acf756e45b2` → 200 (5ms)

Request
```json
{
  "content": "정말 맛있어 보여요"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "댓글이 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:08.543233711Z"
}
```

## 110. `PUT /v1/community/posts/post_24b3c4a7e84c45ef/comments/cmt_38b07acf756e45b2` → 403 (8ms)

Request
```json
{
  "content": "남의 댓글 수정"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "본인의 댓글만 수정할 수 있습니다.",
  "errorCode": "AUTH_020",
  "timestamp": "2026-12-09T17:02:08.629693419Z"
}
```

## 111. `PUT /v1/community/posts/post_24b3c4a7e84c45ef/comments/cmt_38b07acf756e45b2` → 400 (3ms)

Request
```json
{
  "content": "  "
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "댓글 내용을 입력해주세요.",
  "errorCode": "VALID_010",
  "timestamp": "2026-12-09T17:02:08.633316794Z"
}
```

## 112. `POST /v1/community/posts/post_24b3c4a7e84c45ef/comments` → 201 (9ms)

Request
```json
{
  "content": "감사해요!",
  "parentCommentId": "cmt_38b07acf756e45b2"
}
```
Response
```json
{
  "success": true,
  "data": {
    "commentId": "cmt_7f5a7081d3dc482a"
  },
  "message": "댓글이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:08.642903336Z"
}
```

## 113. `POST /v1/community/posts/post_24b3c4a7e84c45ef/likes` → 200 (10ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "isLiked": true,
    "likeCount": 1
  },
  "message": "좋아요가 처리되었습니다.",
  "timestamp": "2026-12-09T17:02:08.723294711Z"
}
```

## 114. `GET /v1/community/posts?page=0&size=20` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "postId": "post_24b3c4a7e84c45ef",
        "title": "QA 수정된 게시글",
        "authorNickname": "큐에이d512b1",
        "createdAt": "2026-12-09T17:02:08.309024Z",
        "thumbnailUrl": "/v1/uploads/community/4f10b95e4d3646c482b797c24781fb4d.png",
        "likeCount": 1,
        "commentCount": 2,
        "isLiked": true
      },
      {
        "postId": "post_9fcfb99d6d4740ca",
        "title": "답글 테스트 1796835649171",
        "authorNickname": "e2emxgdjw5vlo",
        "createdAt": "2026-12-09T17:00:51.510540Z",
        "likeCount": 0,
        "commentCount": 0,
        "isLiked": false
      },
      {
        "postId": "post_0643cd1bd98c4b85",
        "title": "수정 후 글",
        "authorNickname": "e2emxgdjsxd7d",
        "createdAt": "2026-12-09T17:00:48.324382Z",
        "thumbnailUrl": "/v1/uploads/community/8b37d8db00f6431a99a2d3f3a309cf58.jpg",
        "likeCount": 0,
        "commentCount": 1,
        "isLiked": false
      },
      {
        "postId": "post_b66dae7b47bf4338",
        "title": "E2E 글 1796835636652",
        "authorNickname": "e2emxgdjmi4wo",
        "createdAt": "2026-12-09T17:00:39.003332Z",
        "likeCount": 1,
        "commentCount": 1,
        "isLiked": false
      },
      {
        "postId": "post_bbd66455a5fe42f7",
        "title": "답글 테스트 1794971832000",
        "authorNickname": "e2emwljvtmo68",
        "createdAt": "2026-11-18T03:17:14.369745Z",
        "likeCount": 0,
        "co
... (생략)
```

## 115. `POST /v1/community/posts/post_24b3c4a7e84c45ef/likes` → 200 (10ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "isLiked": false,
    "likeCount": 0
  },
  "message": "좋아요가 처리되었습니다.",
  "timestamp": "2026-12-09T17:02:08.741401836Z"
}
```

## 116. `GET /v1/community/posts/post_24b3c4a7e84c45ef` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "postId": "post_24b3c4a7e84c45ef",
    "content": "QA 수정된 게시글",
    "imageUrl": "/v1/uploads/community/4f10b95e4d3646c482b797c24781fb4d.png",
    "authorNickname": "큐에이d512b1",
    "createdAt": "2026-12-09T17:02:08.309024Z",
    "likeCount": 0,
    "isLiked": false,
    "commentCount": 2,
    "nutritionInfo": {
      "foodName": "식사",
      "calorie": 620,
      "carb": 86.0,
      "protein": 27.0,
      "fat": 18.0
    },
    "comments": [
      {
        "commentId": "cmt_38b07acf756e45b2",
        "authorNickname": "큐에이35febe",
        "content": "정말 맛있어 보여요",
        "createdAt": "2026-12-09T17:02:08.530950Z"
      },
      {
        "commentId": "cmt_7f5a7081d3dc482a",
        "authorNickname": "큐에이d512b1",
        "content": "감사해요!",
        "createdAt": "2026-12-09T17:02:08.639856Z",
        "parentCommentId": "cmt_38b07acf756e45b2"
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:08.748587086Z"
}
```

## 117. `DELETE /v1/community/posts/post_24b3c4a7e84c45ef/comments/cmt_38b07acf756e45b2` → 403 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "본인의 댓글만 삭제할 수 있습니다.",
  "errorCode": "AUTH_020",
  "timestamp": "2026-12-09T17:02:08.754040086Z"
}
```

## 118. `DELETE /v1/community/posts/post_24b3c4a7e84c45ef/comments/cmt_38b07acf756e45b2` → 200 (8ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "댓글이 삭제되었습니다.",
  "timestamp": "2026-12-09T17:02:08.762279336Z"
}
```

## 119. `DELETE /v1/community/posts/post_24b3c4a7e84c45ef` → 403 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "본인의 게시글만 삭제할 수 있습니다.",
  "errorCode": "AUTH_020",
  "timestamp": "2026-12-09T17:02:08.767095628Z"
}
```

## 120. `DELETE /v1/community/posts/post_24b3c4a7e84c45ef` → 200 (7ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "게시글이 삭제되었습니다.",
  "timestamp": "2026-12-09T17:02:08.775274378Z"
}
```

## 121. `GET /v1/community/posts/post_24b3c4a7e84c45ef` → 404 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 게시글입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:08.779888169Z"
}
```

## 122. `GET /v1/location/approximate` → 200 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "대략적인 위치를 알 수 없습니다.",
  "timestamp": "2026-12-09T17:02:08.782001919Z"
}
```

## 123. `GET /v1/location/approximate` → 401 (1ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "유효하지 않은 토큰입니다. 다시 로그인해주세요.",
  "errorCode": "AUTH_003",
  "timestamp": "2026-12-09T17:02:08.784346794Z"
}
```

## 124. `DELETE /v1/diet/records/rec_db90c10f8ab44db4` → 404 (3ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 식단 기록입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:08.787479794Z"
}
```

## 125. `DELETE /v1/diet/records/rec_db90c10f8ab44db4` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "식단이 삭제되었습니다.",
  "timestamp": "2026-12-09T17:02:08.792400253Z"
}
```

## 126. `GET /v1/diet/records/rec_db90c10f8ab44db4` → 404 (2ms)

Request
```json
(없음)
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "존재하지 않는 식단 기록입니다.",
  "errorCode": "NOTFOUND_001",
  "timestamp": "2026-12-09T17:02:08.795286044Z"
}
```

## 127. `PUT /v1/users/password` → 401 (450ms)

Request
```json
{
  "currentPassword": "***",
  "newPassword": "***",
  "newPasswordConfirm": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "현재 비밀번호가 올바르지 않습니다.",
  "errorCode": "AUTH_010",
  "timestamp": "2026-12-09T17:02:09.244728878Z"
}
```

## 128. `PUT /v1/users/password` → 400 (451ms)

Request
```json
{
  "currentPassword": "***",
  "newPassword": "***",
  "newPasswordConfirm": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "비밀번호가 일치하지 않습니다.",
  "errorCode": "VALID_004",
  "timestamp": "2026-12-09T17:02:09.697012795Z"
}
```

## 129. `PUT /v1/users/password` → 200 (902ms)

Request
```json
{
  "currentPassword": "***",
  "newPassword": "***",
  "newPasswordConfirm": "***"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "비밀번호가 변경되었습니다.",
  "timestamp": "2026-12-09T17:02:10.599749295Z"
}
```

## 130. `POST /v1/auth/token/refresh` → 401 (5ms)

Request
```json
{
  "refreshToken": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "유효하지 않은 토큰입니다. 다시 로그인해주세요.",
  "errorCode": "AUTH_003",
  "timestamp": "2026-12-09T17:02:10.605817253Z"
}
```

## 131. `POST /v1/auth/login` → 200 (455ms)

Request
```json
{
  "username": "qaad512b147",
  "password": "***"
}
```
Response
```json
{
  "success": true,
  "data": {
    "accessToken": "***",
    "refreshToken": "***",
    "isNewUser": false,
    "userId": "u_996",
    "nickname": "큐에이d512b1"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:11.060424254Z"
}
```

## 132. `POST /v1/auth/logout` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "로그아웃 되었습니다.",
  "timestamp": "2026-12-09T17:02:11.067779504Z"
}
```

## 133. `POST /v1/auth/token/refresh` → 401 (3ms)

Request
```json
{
  "refreshToken": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "유효하지 않은 토큰입니다. 다시 로그인해주세요.",
  "errorCode": "AUTH_003",
  "timestamp": "2026-12-09T17:02:11.072000004Z"
}
```

## 134. `DELETE /v1/users/account` → 401 (450ms)

Request
```json
{
  "currentPassword": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "현재 비밀번호가 올바르지 않습니다.",
  "errorCode": "AUTH_010",
  "timestamp": "2026-12-09T17:02:11.521539629Z"
}
```

## 135. `DELETE /v1/users/account` → 200 (460ms)

Request
```json
{
  "currentPassword": "***"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "회원 탈퇴가 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:11.982548587Z"
}
```

## 136. `POST /v1/auth/login` → 401 (4ms)

Request
```json
{
  "username": "qaad512b147",
  "password": "***"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "아이디 또는 비밀번호를 확인해주세요.",
  "errorCode": "AUTH_001",
  "timestamp": "2026-12-09T17:02:12.071777379Z"
}
```

## 137. `POST /v1/auth/login` → 200 (452ms)

Request
```json
{
  "username": "qab35febe2d",
  "password": "***"
}
```
Response
```json
{
  "success": true,
  "data": {
    "accessToken": "***",
    "refreshToken": "***",
    "isNewUser": false,
    "userId": "u_997",
    "nickname": "큐에이35febe"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:12.524751421Z"
}
```

## 138. `DELETE /v1/users/account` → 200 (458ms)

Request
```json
{
  "currentPassword": "***"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "회원 탈퇴가 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:12.982381255Z"
}
```
