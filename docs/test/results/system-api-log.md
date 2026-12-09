# 시스템 테스트 API 요청·응답 로그

- 생성 시각: 2026-12-10 02:02:46
- 대상 서버: `http://127.0.0.1:8080/v1`
- 총 요청 수: 113

민감 값(비밀번호, 토큰, 기기 토큰)은 `***`로 가렸습니다. 긴 응답은 잘라서 표시했습니다.

## 1. `GET /v1/auth/check/username?value=qas1ea6fc493` → 200 (21ms)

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
  "timestamp": "2026-12-09T17:02:13.340371880Z"
}
```

## 2. `GET /v1/auth/check/email?value=qas1ea6fc493%40example.com` → 200 (8ms)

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
  "timestamp": "2026-12-09T17:02:13.348271380Z"
}
```

## 3. `GET /v1/auth/check/nickname?value=%ED%81%90%EC%97%90%EC%9D%B4ea6fc4` → 200 (6ms)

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
  "timestamp": "2026-12-09T17:02:13.355448338Z"
}
```

## 4. `POST /v1/auth/register` → 201 (458ms)

Request
```json
{
  "username": "qas1ea6fc493",
  "email": "qas1ea6fc493@example.com",
  "nickname": "큐에이ea6fc4",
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
    "userId": "u_998",
    "nickname": "큐에이ea6fc4",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:13.813643630Z"
}
```

## 5. `POST /v1/auth/login` → 200 (462ms)

Request
```json
{
  "username": "qas1ea6fc493",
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
    "userId": "u_998",
    "nickname": "큐에이ea6fc4"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:14.277222672Z"
}
```

## 6. `POST /v1/users/profile/initial` → 200 (8ms)

Request
```json
{
  "gender": "M",
  "age": 25,
  "height": 175.0,
  "weight": 72.0,
  "activityLevel": "LIGHT",
  "goal": "LOSE"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 1900,
    "carbGoalGram": 238,
    "proteinGoalGram": 119,
    "fatGoalGram": 53,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:14.286256088Z"
}
```

## 7. `POST /v1/auth/login` → 200 (454ms)

Request
```json
{
  "username": "qas1ea6fc493",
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
    "userId": "u_998",
    "nickname": "큐에이ea6fc4"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:14.741109339Z"
}
```

## 8. `GET /v1/home/dashboard` → 200 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이ea6fc4",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 1900,
    "calorieConsumed": 0,
    "calorieRemaining": 1900,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 238,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "protein": {
      "goalGram": 119,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "fat": {
      "goalGram": 53,
      "consumedGram": 0.0,
      "percentage": 0
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:14.747007839Z"
}
```

## 9. `DELETE /v1/users/account` → 200 (456ms)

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
  "timestamp": "2026-12-09T17:02:15.203286922Z"
}
```

## 10. `POST /v1/auth/register` → 201 (454ms)

Request
```json
{
  "username": "qas24fd677ed",
  "email": "qas24fd677ed@example.com",
  "nickname": "큐에이4fd677",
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
    "userId": "u_999",
    "nickname": "큐에이4fd677",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:15.658034797Z"
}
```

## 11. `POST /v1/auth/login` → 200 (455ms)

Request
```json
{
  "username": "qas24fd677ed",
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
    "userId": "u_999",
    "nickname": "큐에이4fd677"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:16.113348173Z"
}
```

## 12. `POST /v1/users/profile/initial` → 200 (7ms)

Request
```json
{
  "gender": "F",
  "age": 24,
  "height": 163.0,
  "weight": 56.0,
  "activityLevel": "MODERATE",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 56,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:16.121451048Z"
}
```

## 13. `POST /v1/diet/analyze` → 200 (11928ms)

Request
```json
{
  "form": {},
  "files": {
    "image": "chicken_lunch.png (image/png, 89306B)"
  }
}
```
Response
```json
{
  "success": true,
  "data": {
    "analyzeId": "anl_7d276470e41c41ca",
    "foodName": "소고기 쌀국수",
    "totalCalorie": 450,
    "totalCarb": 70.0,
    "totalProtein": 22.0,
    "totalFat": 8.0,
    "items": [
      {
        "itemId": "itm_f7a89609e9294ab2",
        "name": "쌀국수",
        "weightGram": 500.0,
        "calorie": 450,
        "carb": 70.0,
        "protein": 22.0,
        "fat": 8.0
      }
    ]
  },
  "message": "AI 분석이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:28.048744678Z"
}
```

## 14. `GET /v1/diet/items/itm_f7a89609e9294ab2` → 200 (11ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "itemId": "itm_f7a89609e9294ab2",
    "name": "쌀국수",
    "totalWeightGram": 500.0,
    "totalCalorie": 450,
    "carb": 70.0,
    "protein": 22.0,
    "fat": 8.0,
    "sodium": 1200.0,
    "cholesterol": 40.0,
    "ingredients": [
      {
        "name": "쌀국수",
        "weightGram": 500.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:28.061649428Z"
}
```

## 15. `POST /v1/diet/records` → 201 (15ms)

Request
```json
{
  "analyzeId": "anl_7d276470e41c41ca",
  "mealType": "LUNCH",
  "eatenAt": "2026-12-09T17:02:28Z",
  "items": [
    {
      "itemId": "itm_f7a89609e9294ab2",
      "name": "쌀국수",
      "weightGram": 750.0,
      "calorie": 675,
      "carb": 70.0,
      "protein": 22.0,
      "fat": 8.0
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_0360136cea8d4e9f",
    "eatenAt": "2026-12-09T17:02:28Z",
    "totalCalorie": 675
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:28.077930845Z"
}
```

## 16. `GET /v1/home/dashboard` → 200 (8ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이4fd677",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 2000,
    "calorieConsumed": 675,
    "calorieRemaining": 1325,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 250,
      "consumedGram": 70.0,
      "percentage": 28
    },
    "protein": {
      "goalGram": 125,
      "consumedGram": 22.0,
      "percentage": 18
    },
    "fat": {
      "goalGram": 56,
      "consumedGram": 8.0,
      "percentage": 14
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:28.086824678Z"
}
```

## 17. `GET /v1/diet/calendar?year=2026&month=12` → 200 (5ms)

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
  "timestamp": "2026-12-09T17:02:28.093448303Z"
}
```

## 18. `GET /v1/diet/records?date=2026-12-10` → 200 (8ms)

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
    "totalCalorie": 675,
    "records": [
      {
        "recordId": "rec_0360136cea8d4e9f",
        "mealType": "LUNCH",
        "eatenAt": "2026-12-09T17:02:28Z",
        "thumbnailUrl": "/uploads/diet/0e438d599e974b36ba5c69053d79bf87.png",
        "foodName": "쌀국수",
        "totalWeightGram": 750.0,
        "totalCalorie": 675,
        "carb": 70.0,
        "protein": 22.0,
        "fat": 8.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:28.101036012Z"
}
```

## 19. `GET /v1/statistics/daily?date=2026-12-10` → 200 (6ms)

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
    "calorieGoal": 2000,
    "calorieConsumed": 675,
    "caloriePercentage": 34,
    "carb": {
      "goalGram": 250,
      "consumedGram": 70.0,
      "percentage": 28
    },
    "protein": {
      "goalGram": 125,
      "consumedGram": 22.0,
      "percentage": 18
    },
    "fat": {
      "goalGram": 56,
      "consumedGram": 8.0,
      "percentage": 14
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:28.108797845Z"
}
```

## 20. `DELETE /v1/users/account` → 200 (467ms)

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
  "timestamp": "2026-12-09T17:02:28.575658179Z"
}
```

## 21. `POST /v1/auth/register` → 201 (464ms)

Request
```json
{
  "username": "qas335d1c930",
  "email": "qas335d1c930@example.com",
  "nickname": "큐에이35d1c9",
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
    "userId": "u_1000",
    "nickname": "큐에이35d1c9",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:29.040157221Z"
}
```

## 22. `POST /v1/auth/login` → 200 (458ms)

Request
```json
{
  "username": "qas335d1c930",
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
    "userId": "u_1000",
    "nickname": "큐에이35d1c9"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:29.498875971Z"
}
```

## 23. `POST /v1/users/profile/initial` → 200 (7ms)

Request
```json
{
  "gender": "F",
  "age": 24,
  "height": 163.0,
  "weight": 56.0,
  "activityLevel": "MODERATE",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 56,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:29.506783721Z"
}
```

## 24. `GET /v1/diet/foods/search?keyword=%EB%8B%AC%EA%B1%80` → 200 (6ms)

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
        "foodId": "food_003",
        "name": "달걀",
        "baseWeightGram": 100.0,
        "calorie": 143,
        "carb": 0.7,
        "protein": 12.6,
        "fat": 9.5
      }
    ],
    "totalCount": 1,
    "page": 0,
    "size": 20,
    "hasNext": false
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:29.513045387Z"
}
```

## 25. `POST /v1/diet/records/manual` → 201 (7ms)

Request
```json
{
  "mealType": "BREAKFAST",
  "eatenAt": "2026-12-09T17:02:29Z",
  "items": [
    {
      "name": "달걀",
      "weightGram": 100,
      "calorie": 143,
      "carb": 0.7,
      "protein": 12.6,
      "fat": 9.5
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_d868c702c6034eef"
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:29.521240429Z"
}
```

## 26. `PUT /v1/diet/records/rec_d868c702c6034eef` → 200 (7ms)

Request
```json
{
  "mealType": "DINNER",
  "eatenAt": "2026-12-09T17:02:29Z",
  "items": [
    {
      "name": "달걀",
      "weightGram": 200,
      "calorie": 286,
      "carb": 0.7,
      "protein": 12.6,
      "fat": 9.5
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_d868c702c6034eef"
  },
  "message": "식단이 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:29.528621262Z"
}
```

## 27. `GET /v1/diet/records/rec_d868c702c6034eef` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_d868c702c6034eef",
    "mealType": "DINNER",
    "eatenAt": "2026-12-09T17:02:29Z",
    "foodName": "달걀",
    "totalWeightGram": 200.0,
    "totalCalorie": 286,
    "carb": 0.7,
    "protein": 12.6,
    "fat": 9.5,
    "items": [
      {
        "itemId": "itm_9ba385918d3248c6",
        "name": "달걀",
        "weightGram": 200.0,
        "calorie": 286,
        "carb": 0.7,
        "protein": 12.6,
        "fat": 9.5
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:29.533520471Z"
}
```

## 28. `DELETE /v1/diet/records/rec_d868c702c6034eef` → 200 (6ms)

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
  "timestamp": "2026-12-09T17:02:29.539932012Z"
}
```

## 29. `GET /v1/diet/records?date=2026-12-10` → 200 (3ms)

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
    "totalCalorie": 0,
    "records": []
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:29.544031096Z"
}
```

## 30. `GET /v1/home/dashboard` → 200 (3ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이35d1c9",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 2000,
    "calorieConsumed": 0,
    "calorieRemaining": 2000,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 250,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "protein": {
      "goalGram": 125,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "fat": {
      "goalGram": 56,
      "consumedGram": 0.0,
      "percentage": 0
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:29.547454804Z"
}
```

## 31. `DELETE /v1/users/account` → 200 (460ms)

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
  "timestamp": "2026-12-09T17:02:30.007766763Z"
}
```

## 32. `POST /v1/auth/register` → 201 (464ms)

Request
```json
{
  "username": "qas4f54428df",
  "email": "qas4f54428df@example.com",
  "nickname": "큐에이f54428",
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
    "userId": "u_1001",
    "nickname": "큐에이f54428",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:30.472536305Z"
}
```

## 33. `POST /v1/auth/login` → 200 (461ms)

Request
```json
{
  "username": "qas4f54428df",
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
    "userId": "u_1001",
    "nickname": "큐에이f54428"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:30.934254680Z"
}
```

## 34. `POST /v1/users/profile/initial` → 200 (8ms)

Request
```json
{
  "gender": "F",
  "age": 24,
  "height": 163.0,
  "weight": 56.0,
  "activityLevel": "MODERATE",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 56,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:30.944225346Z"
}
```

## 35. `POST /v1/diet/records/manual` → 201 (13ms)

Request
```json
{
  "mealType": "BREAKFAST",
  "eatenAt": "2026-12-09T17:02:30Z",
  "items": [
    {
      "name": "BREAKFAST 식사",
      "weightGram": 300,
      "calorie": 350,
      "carb": 50,
      "protein": 15,
      "fat": 10
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_9ce99a65074348ad"
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:30.957117263Z"
}
```

## 36. `POST /v1/diet/records/manual` → 201 (12ms)

Request
```json
{
  "mealType": "LUNCH",
  "eatenAt": "2026-12-09T17:02:30Z",
  "items": [
    {
      "name": "LUNCH 식사",
      "weightGram": 300,
      "calorie": 650,
      "carb": 80,
      "protein": 35,
      "fat": 20
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_4087e5750a3e4aaa"
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:30.970720721Z"
}
```

## 37. `POST /v1/diet/records/manual` → 201 (9ms)

Request
```json
{
  "mealType": "DINNER",
  "eatenAt": "2026-12-09T17:02:30Z",
  "items": [
    {
      "name": "DINNER 식사",
      "weightGram": 300,
      "calorie": 550,
      "carb": 60,
      "protein": 30,
      "fat": 18
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_e15b04307b4b4872"
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:30.980640721Z"
}
```

## 38. `GET /v1/statistics/daily?date=2026-12-10` → 200 (8ms)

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
    "calorieGoal": 2000,
    "calorieConsumed": 1550,
    "caloriePercentage": 78,
    "carb": {
      "goalGram": 250,
      "consumedGram": 190.0,
      "percentage": 76
    },
    "protein": {
      "goalGram": 125,
      "consumedGram": 80.0,
      "percentage": 64
    },
    "fat": {
      "goalGram": 56,
      "consumedGram": 48.0,
      "percentage": 86
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:30.989756763Z"
}
```

## 39. `GET /v1/statistics/weekly?startDate=2026-12-07` → 200 (10ms)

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
        "calorieGoal": 2000,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-08",
        "calorieConsumed": 0,
        "calorieGoal": 2000,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-09",
        "calorieConsumed": 0,
        "calorieGoal": 2000,
        "carbPercentage": 0,
        "proteinPercentage": 0,
        "fatPercentage": 0
      },
      {
        "date": "2026-12-10",
        "calorieConsumed": 1550,
        "calorieGoal": 2000,
        "c
... (생략)
```

## 40. `GET /v1/statistics/monthly?year=2026&month=12` → 200 (6ms)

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
        "calorieGoal": 2000
      },
      {
        "date": "2026-12-02",
        "calorieConsumed": 0,
        "calorieGoal": 2000
      },
      {
        "date": "2026-12-03",
        "calorieConsumed": 0,
        "calorieGoal": 2000
      },
      {
        "date": "2026-12-04",
        "calorieConsumed": 0,
        "calorieGoal": 2000
      },
      {
        "date": "2026-12-05",
        "calorieConsumed": 0,
        "calorieGoal": 2000
      },
      {
        "date": "2026-12-06",
        "calorieConsumed": 0,
        "calorieGoal": 2000
      },
      {
        "date": "2026-12-07",
        "calorieConsumed": 0,
        "calorieGoa
... (생략)
```

## 41. `GET /v1/ai/feedback/daily?date=2026-12-10` → 200 (5ms)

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
      "consumed": 1550,
      "goal": 2000,
      "comment": "오늘 목표 칼로리보다 450kcal 부족하게 섭취했습니다."
    },
    "nutritionBalance": {
      "carbPercentage": 76,
      "proteinPercentage": 64,
      "fatPercentage": 86,
      "comment": "탄수화물·단백질 섭취가 부족합니다."
    },
    "suggestions": [
      "닭가슴살, 두부, 달걀, 그릭 요거트 등 단백질 식품을 매끼 포함해보세요.",
      "현미밥, 고구마, 통곡물처럼 천천히 소화되는 탄수화물을 식사에 더해보세요."
    ],
    "overallFeedback": "단백질 섭취가 가장 부족합니다. 다음 식사에서 해당 영양소를 먼저 보충해보세요."
  },
  "message": "AI 피드백 생성 완료",
  "timestamp": "2026-12-09T17:02:31.012827221Z"
}
```

## 42. `GET /v1/ai/feedback/weekly?startDate=2026-12-07` → 200 (6ms)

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
      "avgConsumed": 1550,
      "goal": 2000,
      "comment": "이번 주 평균 목표 칼로리보다 450kcal 부족하게 섭취했습니다."
    },
    "nutritionBalance": {
      "avgCarbPercentage": 76,
      "avgProteinPercentage": 64,
      "avgFatPercentage": 86,
      "comment": "탄수화물·단백질 섭취가 부족합니다."
    },
    "suggestions": [
      "닭가슴살, 두부, 달걀, 그릭 요거트 등 단백질 식품을 매끼 포함해보세요.",
      "현미밥, 고구마, 통곡물처럼 천천히 소화되는 탄수화물을 식사에 더해보세요."
    ],
    "overallFeedback": "단백질 섭취가 가장 부족합니다. 다음 식사에서 해당 영양소를 먼저 보충해보세요."
  },
  "message": "AI 피드백 생성 완료",
  "timestamp": "2026-12-09T17:02:31.018875638Z"
}
```

## 43. `GET /v1/ai/feedback/monthly?year=2026&month=12` → 200 (4ms)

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
      "avgConsumed": 1550,
      "goal": 2000,
      "comment": "이번 달 평균 목표 칼로리보다 450kcal 부족하게 섭취했습니다."
    },
    "nutritionBalance": {
      "avgCarbPercentage": 76,
      "avgProteinPercentage": 64,
      "avgFatPercentage": 86,
      "comment": "탄수화물·단백질 섭취가 부족합니다."
    },
    "suggestions": [
      "닭가슴살, 두부, 달걀, 그릭 요거트 등 단백질 식품을 매끼 포함해보세요.",
      "현미밥, 고구마, 통곡물처럼 천천히 소화되는 탄수화물을 식사에 더해보세요."
    ],
    "overallFeedback": "단백질 섭취가 가장 부족합니다. 다음 식사에서 해당 영양소를 먼저 보충해보세요."
  },
  "message": "AI 피드백 생성 완료",
  "timestamp": "2026-12-09T17:02:31.024072888Z"
}
```

## 44. `DELETE /v1/users/account` → 200 (461ms)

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
  "timestamp": "2026-12-09T17:02:31.484235222Z"
}
```

## 45. `POST /v1/auth/register` → 201 (461ms)

Request
```json
{
  "username": "qas5ad62719b",
  "email": "qas5ad62719b@example.com",
  "nickname": "큐에이ad6271",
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
    "userId": "u_1002",
    "nickname": "큐에이ad6271",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:31.946334639Z"
}
```

## 46. `POST /v1/auth/login` → 200 (462ms)

Request
```json
{
  "username": "qas5ad62719b",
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
    "userId": "u_1002",
    "nickname": "큐에이ad6271"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:32.409276597Z"
}
```

## 47. `POST /v1/users/profile/initial` → 200 (7ms)

Request
```json
{
  "gender": "F",
  "age": 24,
  "height": 163.0,
  "weight": 56.0,
  "activityLevel": "MODERATE",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 56,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:32.417780305Z"
}
```

## 48. `POST /v1/diet/records/manual` → 201 (8ms)

Request
```json
{
  "mealType": "LUNCH",
  "eatenAt": "2026-12-09T17:02:32Z",
  "items": [
    {
      "name": "김치찌개",
      "weightGram": 400,
      "calorie": 500,
      "carb": 40,
      "protein": 25,
      "fat": 25
    }
  ]
}
```
Response
```json
{
  "success": true,
  "data": {
    "recordId": "rec_23568d55719a4441"
  },
  "message": "식단이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:32.426472597Z"
}
```

## 49. `PUT /v1/users/settings/budget` → 200 (7ms)

Request
```json
{
  "diningOut": 11000,
  "homeCooking": 7000
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "예산 기본값이 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:32.433405347Z"
}
```

## 50. `GET /v1/menu/recommend/summary` → 200 (7ms)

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
    "calorieRemaining": 1500,
    "calorieGoal": 2000,
    "calorieConsumed": 500,
    "carb": {
      "percentage": 16
    },
    "protein": {
      "percentage": 20
    },
    "fat": {
      "percentage": 45
    },
    "defaultBudget": {
      "diningOut": 11000,
      "homeCooking": 7000
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:32.440541889Z"
}
```

## 51. `GET /v1/menu/recommend/dining-out` → 200 (12ms)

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
        "men
... (생략)
```

## 52. `GET /v1/menu/categories/cat_001/items?budget=11000` → 200 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "categoryName": "포케",
    "items": [
      {
        "itemId": "menu_033",
        "name": "두부 포케",
        "calorie": 460.0,
        "carb": 62.0,
        "protein": 22.0,
        "fat": 14.0,
        "avgPrice": 9500,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_105",
        "name": "불고기 포케",
        "calorie": 486.0,
        "carb": 62.0,
        "protein": 28.0,
        "fat": 14.0,
        "avgPrice": 10500,
        "isWithinBudget": true
      },
      {
        "itemId": "menu_001",
        "name": "닭가슴살 현미 포케",
        "imageUrl": "https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=900&q=80",
        "calorie": 520.0,
        "carb": 64.0,
        "protein": 38.0,
        "fat": 13.0,
   
... (생략)
```

## 53. `GET /v1/menu/items/menu_033` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "itemId": "menu_033",
    "name": "두부 포케",
    "calorie": 460.0,
    "carb": 62.0,
    "protein": 22.0,
    "fat": 14.0,
    "ingredients": [
      {
        "name": "주재료",
        "weightGram": 200.0
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:32.464671833Z"
}
```

## 54. `GET /v1/menu/nearby-stores?lat=37.4985&lng=127.028&categoryId=cat_001&radius=1000` → 403 (3ms)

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
  "timestamp": "2026-12-09T17:02:32.468812041Z"
}
```

## 55. `POST /v1/users/location-consent` → 200 (5ms)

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
  "timestamp": "2026-12-09T17:02:32.474248500Z"
}
```

## 56. `GET /v1/menu/nearby-stores?lat=37.4985&lng=127.028&categoryId=cat_001&radius=1000` → 200 (4ms)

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
   
... (생략)
```

## 57. `DELETE /v1/users/account` → 200 (459ms)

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
  "timestamp": "2026-12-09T17:02:32.938182208Z"
}
```

## 58. `POST /v1/auth/register` → 201 (456ms)

Request
```json
{
  "username": "qas65b3a06a5",
  "email": "qas65b3a06a5@example.com",
  "nickname": "큐에이5b3a06",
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
    "userId": "u_1003",
    "nickname": "큐에이5b3a06",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:33.395090792Z"
}
```

## 59. `POST /v1/auth/login` → 200 (456ms)

Request
```json
{
  "username": "qas65b3a06a5",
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
    "userId": "u_1003",
    "nickname": "큐에이5b3a06"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:33.852132250Z"
}
```

## 60. `POST /v1/users/profile/initial` → 200 (6ms)

Request
```json
{
  "gender": "F",
  "age": 24,
  "height": 163.0,
  "weight": 56.0,
  "activityLevel": "MODERATE",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 56,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:33.859745125Z"
}
```

## 61. `POST /v1/fridge/ingredients` → 201 (9ms)

Request
```json
{
  "ingredients": [
    {
      "name": "닭가슴살",
      "quantity": 1,
      "unit": "팩",
      "expiryDate": "2026-12-10"
    },
    {
      "name": "계란",
      "quantity": 6,
      "unit": "개"
    },
    {
      "name": "밥",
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
  "timestamp": "2026-12-09T17:02:33.868712959Z"
}
```

## 62. `GET /v1/fridge/ingredients` → 200 (4ms)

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
        "ingredientId": "ing_be3c38998d4846e0",
        "name": "닭가슴살",
        "quantity": 1.0,
        "unit": "팩",
        "expiryDate": "2026-12-10",
        "isExpiringSoon": true
      },
      {
        "ingredientId": "ing_1f7e99efce674028",
        "name": "밥",
        "quantity": 1.0,
        "unit": "공기",
        "isExpiringSoon": false
      },
      {
        "ingredientId": "ing_bc484b9aa178463b",
        "name": "계란",
        "quantity": 6.0,
        "unit": "개",
        "isExpiringSoon": false
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:33.873606Z"
}
```

## 63. `POST /v1/menu/recommend/leftover` → 200 (36ms)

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
        "recipeId": "recipe_013",
        "name": "닭가슴살 덮밥",
        "calorie": 530.0,
        "carb": 68.0,
        "protein": 38.0,
        "fat": 10.0,
        "cookingTimeMinutes": 20,
        "difficulty": "EASY",
        "estimatedCost": 5500,
        "isWithinBudget": true
      },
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
      },
      {
        "recipeId": "recipe_007",
        "name": "달걀 볶음밥",
        "calorie": 480.0,
        "carb": 62.0,
       
... (생략)
```

## 64. `GET /v1/menu/recommend/home-cooking?budget=8000` → 200 (10ms)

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
        "reason": "냉장고에 있는 재료를 활용할 수 있습니다.",
        "estimatedCost": 1900,
        "isWithinBudget": true
      },
      {
        "categoryId": "hcat_095",
        "categoryName": "두부 부침과 양념장",
        "reason": "오늘의 영양 균형을 채우기 좋은 메뉴입니다.",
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
        "estimatedCost": 230
... (생략)
```

## 65. `GET /v1/menu/recipes?categoryId=hcat_086` → 200 (4ms)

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
  "timestamp": "2026-12-09T17:02:33.925397042Z"
}
```

## 66. `GET /v1/menu/recipes/recipe_089` → 200 (4ms)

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
   
... (생략)
```

## 67. `GET /v1/menu/recipes/recipe_089/shopping-list` → 200 (5ms)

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
    "estimatedTotalCost": 1267,
    "shoppingItems": [
      {
        "name": "달걀",
        "requiredAmount": "3개",
        "inFridge": false,
        "products": [
          {
            "mallName": "네이버쇼핑",
            "productName": "달걀 상품 보기",
            "price": 634,
            "productUrl": "https://search.shopping.naver.com/search/all?query=%EB%8B%AC%EA%B1%80"
          },
          {
            "mallName": "쿠팡",
            "productName": "달걀 상품 보기",
            "price": 634,
            "productUrl": "https://www.coupang.com/np/search?q=%EB%8B%AC%EA%B1%80"
          }
        ]
      },
      {
        "name": "밥",
        "requiredAmount": "150g",
        "inFridge": true,
        "pro
... (생략)
```

## 68. `PUT /v1/fridge/ingredients/ing_bc484b9aa178463b` → 200 (5ms)

Request
```json
{
  "quantity": 2,
  "unit": "개"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "재료가 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:33.941238250Z"
}
```

## 69. `DELETE /v1/fridge/ingredients/ing_be3c38998d4846e0` → 200 (5ms)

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
  "timestamp": "2026-12-09T17:02:33.946331584Z"
}
```

## 70. `GET /v1/fridge/ingredients` → 200 (3ms)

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
        "ingredientId": "ing_1f7e99efce674028",
        "name": "밥",
        "quantity": 1.0,
        "unit": "공기",
        "isExpiringSoon": false
      },
      {
        "ingredientId": "ing_bc484b9aa178463b",
        "name": "계란",
        "quantity": 2.0,
        "unit": "개",
        "isExpiringSoon": false
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:33.950021334Z"
}
```

## 71. `DELETE /v1/users/account` → 200 (458ms)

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
  "timestamp": "2026-12-09T17:02:34.407827584Z"
}
```

## 72. `POST /v1/auth/register` → 201 (459ms)

Request
```json
{
  "username": "qas7abb70af2c",
  "email": "qas7abb70af2c@example.com",
  "nickname": "큐에이bb70af",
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
    "userId": "u_1004",
    "nickname": "큐에이bb70af",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:34.867181209Z"
}
```

## 73. `POST /v1/auth/login` → 200 (458ms)

Request
```json
{
  "username": "qas7abb70af2c",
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
    "userId": "u_1004",
    "nickname": "큐에이bb70af"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:35.325904251Z"
}
```

## 74. `POST /v1/auth/register` → 201 (455ms)

Request
```json
{
  "username": "qas7b0112f8e9",
  "email": "qas7b0112f8e9@example.com",
  "nickname": "큐에이0112f8",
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
    "userId": "u_1005",
    "nickname": "큐에이0112f8",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:35.781776834Z"
}
```

## 75. `POST /v1/auth/login` → 200 (455ms)

Request
```json
{
  "username": "qas7b0112f8e9",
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
    "userId": "u_1005",
    "nickname": "큐에이0112f8"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:36.237151043Z"
}
```

## 76. `POST /v1/community/analyze-image` → 200 (4083ms)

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
    "foodName": "소고기 쌀국수",
    "calorie": 450,
    "carb": 65.0,
    "protein": 25.0,
    "fat": 10.0
  },
  "message": "AI 분석이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:40.320585378Z"
}
```

## 77. `POST /v1/community/posts` → 201 (27ms)

Request
```json
{
  "form": {
    "content": "오늘 점심 샐러드!",
    "calorie": 450,
    "carb": 65.0,
    "protein": 25.0,
    "fat": 10.0
  },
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
    "postId": "post_856abd4a17b74346"
  },
  "message": "게시글이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:40.348498878Z"
}
```

## 78. `GET /v1/community/posts` → 200 (10ms)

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
        "postId": "post_856abd4a17b74346",
        "title": "오늘 점심 샐러드!",
        "authorNickname": "큐에이bb70af",
        "createdAt": "2026-12-09T17:02:40.338146Z",
        "thumbnailUrl": "/v1/uploads/community/b63dad3144f04eb6ad175f3293202fd8.png",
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
        "create
... (생략)
```

## 79. `GET /v1/community/posts/post_856abd4a17b74346` → 200 (9ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "postId": "post_856abd4a17b74346",
    "content": "오늘 점심 샐러드!",
    "imageUrl": "/v1/uploads/community/b63dad3144f04eb6ad175f3293202fd8.png",
    "authorNickname": "큐에이bb70af",
    "createdAt": "2026-12-09T17:02:40.338146Z",
    "likeCount": 0,
    "isLiked": false,
    "commentCount": 0,
    "nutritionInfo": {
      "foodName": "식사",
      "calorie": 450,
      "carb": 65.0,
      "protein": 25.0,
      "fat": 10.0
    },
    "comments": []
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:40.369730753Z"
}
```

## 80. `GET /v1/uploads/community/b63dad3144f04eb6ad175f3293202fd8.png` → 200 (3ms)

Request
```json
(없음)
```
Response
```json
<89306 bytes>
```

## 81. `POST /v1/community/posts/post_856abd4a17b74346/comments` → 201 (7ms)

Request
```json
{
  "content": "레시피 공유해주세요!"
}
```
Response
```json
{
  "success": true,
  "data": {
    "commentId": "cmt_e82a074d3ac648fa"
  },
  "message": "댓글이 등록되었습니다.",
  "timestamp": "2026-12-09T17:02:40.381459253Z"
}
```

## 82. `POST /v1/community/posts/post_856abd4a17b74346/likes` → 200 (7ms)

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
  "timestamp": "2026-12-09T17:02:40.389797212Z"
}
```

## 83. `GET /v1/community/posts/post_856abd4a17b74346` → 200 (12ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "postId": "post_856abd4a17b74346",
    "content": "오늘 점심 샐러드!",
    "imageUrl": "/v1/uploads/community/b63dad3144f04eb6ad175f3293202fd8.png",
    "authorNickname": "큐에이bb70af",
    "createdAt": "2026-12-09T17:02:40.338146Z",
    "likeCount": 1,
    "isLiked": false,
    "commentCount": 1,
    "nutritionInfo": {
      "foodName": "식사",
      "calorie": 450,
      "carb": 65.0,
      "protein": 25.0,
      "fat": 10.0
    },
    "comments": [
      {
        "commentId": "cmt_e82a074d3ac648fa",
        "authorNickname": "큐에이0112f8",
        "content": "레시피 공유해주세요!",
        "createdAt": "2026-12-09T17:02:40.378907Z"
      }
    ]
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:40.402562462Z"
}
```

## 84. `PUT /v1/community/posts/post_856abd4a17b74346` → 403 (4ms)

Request
```json
{
  "content": "B가 수정"
}
```
Response
```json
{
  "success": false,
  "data": null,
  "message": "본인의 게시글만 수정할 수 있습니다.",
  "errorCode": "AUTH_020",
  "timestamp": "2026-12-09T17:02:40.407617628Z"
}
```

## 85. `PUT /v1/community/posts/post_856abd4a17b74346` → 200 (6ms)

Request
```json
{
  "content": "오늘 점심 샐러드! (드레싱 추가)"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "게시글이 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:40.413760878Z"
}
```

## 86. `DELETE /v1/community/posts/post_856abd4a17b74346/comments/cmt_e82a074d3ac648fa` → 200 (8ms)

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
  "timestamp": "2026-12-09T17:02:40.422814503Z"
}
```

## 87. `DELETE /v1/community/posts/post_856abd4a17b74346` → 200 (8ms)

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
  "timestamp": "2026-12-09T17:02:40.431136795Z"
}
```

## 88. `GET /v1/community/posts/post_856abd4a17b74346` → 404 (4ms)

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
  "timestamp": "2026-12-09T17:02:40.435992212Z"
}
```

## 89. `DELETE /v1/users/account` → 200 (461ms)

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
  "timestamp": "2026-12-09T17:02:40.896610004Z"
}
```

## 90. `DELETE /v1/users/account` → 200 (461ms)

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
  "timestamp": "2026-12-09T17:02:41.358404629Z"
}
```

## 91. `POST /v1/auth/register` → 201 (467ms)

Request
```json
{
  "username": "qas82b0b04f4",
  "email": "qas82b0b04f4@example.com",
  "nickname": "큐에이2b0b04",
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
    "userId": "u_1006",
    "nickname": "큐에이2b0b04",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:41.826271921Z"
}
```

## 92. `POST /v1/auth/login` → 200 (459ms)

Request
```json
{
  "username": "qas82b0b04f4",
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
    "userId": "u_1006",
    "nickname": "큐에이2b0b04"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:42.286036004Z"
}
```

## 93. `POST /v1/users/profile/initial` → 200 (7ms)

Request
```json
{
  "gender": "F",
  "age": 24,
  "height": 163.0,
  "weight": 56.0,
  "activityLevel": "MODERATE",
  "goal": "MAINTAIN"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 56,
    "isPreciseMode": false
  },
  "message": "신체정보가 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:42.294501379Z"
}
```

## 94. `GET /v1/home/dashboard` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이2b0b04",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 2000,
    "calorieConsumed": 0,
    "calorieRemaining": 2000,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 250,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "protein": {
      "goalGram": 125,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "fat": {
      "goalGram": 56,
      "consumedGram": 0.0,
      "percentage": 0
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:42.300789504Z"
}
```

## 95. `PUT /v1/users/profile` → 200 (9ms)

Request
```json
{
  "nickname": "바뀐닉04f4",
  "goal": "LOSE"
}
```
Response
```json
{
  "success": true,
  "data": {
    "dailyCalorieGoal": 1600,
    "carbGoalGram": 200,
    "proteinGoalGram": 100,
    "fatGoalGram": 44,
    "isPreciseMode": false
  },
  "message": "프로필이 수정되었습니다.",
  "timestamp": "2026-12-09T17:02:42.310118046Z"
}
```

## 96. `GET /v1/home/dashboard` → 200 (5ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "바뀐닉04f4",
    "date": "2026-12-10",
    "tomatoStatus": "HUNGRY",
    "calorieGoal": 1600,
    "calorieConsumed": 0,
    "calorieRemaining": 1600,
    "calorieExceeded": 0,
    "carb": {
      "goalGram": 200,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "protein": {
      "goalGram": 100,
      "consumedGram": 0.0,
      "percentage": 0
    },
    "fat": {
      "goalGram": 44,
      "consumedGram": 0.0,
      "percentage": 0
    }
  },
  "message": "조회 성공",
  "timestamp": "2026-12-09T17:02:42.316477254Z"
}
```

## 97. `PUT /v1/users/settings/notification` → 200 (8ms)

Request
```json
{
  "pushEnabled": false,
  "dinnerTime": "18:30"
}
```
Response
```json
{
  "success": true,
  "data": null,
  "message": "알림 설정이 저장되었습니다.",
  "timestamp": "2026-12-09T17:02:42.324820588Z"
}
```

## 98. `GET /v1/users/profile` → 200 (6ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "바뀐닉04f4",
    "name": "테스트",
    "email": "qas82b0b04f4@example.com",
    "gender": "F",
    "age": 24,
    "height": 163.0,
    "weight": 56.0,
    "activityLevel": "MODERATE",
    "goal": "LOSE",
    "dailyCalorieGoal": 1600,
    "carbGoalGram": 200,
    "proteinGoalGram": 100,
    "fatGoalGram": 44,
    "isPreciseMode": false,
    "notification": {
      "pushEnabled": false,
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
  "timestamp": "2026-12-09T17:02:42.331189921Z"
}
```

## 99. `PUT /v1/users/password` → 200 (907ms)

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
  "timestamp": "2026-12-09T17:02:43.238326421Z"
}
```

## 100. `POST /v1/auth/login` → 401 (452ms)

Request
```json
{
  "username": "qas82b0b04f4",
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
  "timestamp": "2026-12-09T17:02:43.691395338Z"
}
```

## 101. `POST /v1/auth/login` → 200 (461ms)

Request
```json
{
  "username": "qas82b0b04f4",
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
    "userId": "u_1006",
    "nickname": "바뀐닉04f4"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:44.153313172Z"
}
```

## 102. `DELETE /v1/users/account` → 200 (460ms)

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
  "timestamp": "2026-12-09T17:02:44.613276839Z"
}
```

## 103. `POST /v1/auth/login` → 401 (10ms)

Request
```json
{
  "username": "qas82b0b04f4",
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
  "timestamp": "2026-12-09T17:02:44.624136172Z"
}
```

## 104. `POST /v1/auth/register` → 201 (461ms)

Request
```json
{
  "username": "qas96d1bff41",
  "email": "qas96d1bff41@example.com",
  "nickname": "큐에이6d1bff",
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
    "userId": "u_1007",
    "nickname": "큐에이6d1bff",
    "isNewUser": true
  },
  "message": "회원가입이 완료되었습니다.",
  "timestamp": "2026-12-09T17:02:45.085763422Z"
}
```

## 105. `POST /v1/auth/login` → 200 (458ms)

Request
```json
{
  "username": "qas96d1bff41",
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
    "userId": "u_1007",
    "nickname": "큐에이6d1bff"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:45.544171256Z"
}
```

## 106. `GET /v1/users/profile` → 401 (3ms)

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
  "timestamp": "2026-12-09T17:02:45.547991964Z"
}
```

## 107. `POST /v1/auth/token/refresh` → 200 (7ms)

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
  "timestamp": "2026-12-09T17:02:45.555983714Z"
}
```

## 108. `GET /v1/users/profile` → 200 (4ms)

Request
```json
(없음)
```
Response
```json
{
  "success": true,
  "data": {
    "nickname": "큐에이6d1bff",
    "name": "테스트",
    "email": "qas96d1bff41@example.com",
    "dailyCalorieGoal": 2000,
    "carbGoalGram": 250,
    "proteinGoalGram": 125,
    "fatGoalGram": 55,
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
  "timestamp": "2026-12-09T17:02:45.561029506Z"
}
```

## 109. `POST /v1/auth/token/refresh` → 401 (4ms)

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
  "timestamp": "2026-12-09T17:02:45.565023172Z"
}
```

## 110. `POST /v1/auth/logout` → 200 (4ms)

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
  "timestamp": "2026-12-09T17:02:45.570758131Z"
}
```

## 111. `POST /v1/auth/token/refresh` → 401 (3ms)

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
  "timestamp": "2026-12-09T17:02:45.574401672Z"
}
```

## 112. `POST /v1/auth/login` → 200 (488ms)

Request
```json
{
  "username": "qas96d1bff41",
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
    "userId": "u_1007",
    "nickname": "큐에이6d1bff"
  },
  "message": "로그인 성공",
  "timestamp": "2026-12-09T17:02:46.062090881Z"
}
```

## 113. `DELETE /v1/users/account` → 200 (502ms)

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
  "timestamp": "2026-12-09T17:02:46.564382423Z"
}
```
