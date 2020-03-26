진단
=

## 눈
### 건조

안구의 건조함을 측정한다.

```
POST /api/v1/diagnosis/:petType/eyeturbidity
```

Request

pathvariables
|field        |type  |required|default|descript|
|-------------|------|----|---------|---------|
|petType      |String|true|         |반려동물 유형 (CAT,DOG)|


parameters
|field|type|required|default|descript|
|-------------|-------------|----|------------|---------|
|petId        |String       |true|            |반려동물 ID|
|accountId    |String       |true|            |사용자 ID  |
|photos       |Array(binary)|true|            |사진      |
|device       |String       |    |empty string|핸드폰모델  |
|userAgent    |String       |    |empty string|앱버전     |
|cameraAgent  |String       |true|            |카메라 모듈 버전|


Response
```
{
   "kind":"0",
   "IsLogin":"0",
   "IsConfirm":true,
   "detail":"진단결과상세정보",
   "result":0
}
```


----------

### 탁도

안구 백내장이 의심되는 탁도를 검사한다.


```
POST /api/v1/diagnosis/:petType/:diagnosisType
```