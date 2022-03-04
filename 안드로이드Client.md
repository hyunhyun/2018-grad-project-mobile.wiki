### 외부 라이브러리 및 서비스
SQLite - 사용자 위도, 경도 정보 저장<br>
Okhttp : 서버 api 호출 시 사용<br>
Firebase Authentication - 로그인 및 회원가입<br>
Firebase Cloud 메시징 - 서버 알림 수신<br>
AWS S3 - 접근 방문자들 얼굴 조회, 사진 등록시 업로드<br>

<pre>로컬 내 location, 앨범 접근 permission 추가</pre>
 
### 로그인 
FirebaseAuth 사용<br>
email통한 회원가입 및 로그인, 이메일 회원 검증<br>
/EmailPasswordActivity/ <br>

### Emergency 알림
Broadcast receiver 로 일정 간격으로 위험한지 알림 띄움<br>
전송시에 okhttp로 서버 전송 json방식으로 현재까지 저장된 위치 정보<br>
전송(알람 수행하는 동안의 위도, 경도 정보)<br>
/EmergencyActivity/<br>
		* BroadCastReceiver 위치정보 받아서 알림 띄워서 emergency 호출할지 물어봄
		* emeregency 호출시 서버로 해당 위치 정보들 전체 전송
/GpsService/ - broadcast로 일정시간간격으로 위도경도 broadcast<br>

### register 얼굴 등록
사용자 핸드폰에서 이미지 조회 권한 획득하여 이미지 선택해서 S3 버킷으로 업로드<br>
/FaceRegister/

### FCM
Firebase messaging service 로  외출시 집앞에 누군가 방문하여 사진 찍힌 해당 사진 <br>알림 서버로 부터 전송받아 알림으로 보여줘 해당 알림 클릭시 사진 조회 가능<br>
/MyFirebaseMessagingService/

### Timer
내부 타이머 작동

### ViewVisitor
S3에 등록된 방문자 전체 사진 조회 가능