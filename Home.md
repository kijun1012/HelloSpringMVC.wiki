# 웹프레임워크 종합정보시스템 만들기

## 메인 메뉴
1. 모든 과목 정보 보기
2. 학기별 이수 학점 조회
3. 이수 구분별 학점 조회
4. 수강신청하기
5. 수강신청 조회
<br>/HelloSpringMVC/src/main/webapp/WEB-INF/views/home.jsp

## 상세 정보
### 1. 모든 과목 정보 보기
DB에 저장되어 있는 모든 정보를 보여준다.
<br>/webapp/WEB-INF/views/grades.jsp
### 2. 학기별 이수 학점 조회
학기별로 이수한 학점을 보여주고 선택시 학기별로 수강한 과목 리스트를 보여준다.
<br>/webapp/WEB-INF/views/semestergrade.jsp
<br>/webapp/WEB-INF/views/semestergradedetail.jsp
### 3. 이수 구분별 학점 조회
이수 구분 별로 수강한 학점과 총 학점을 보여준다.
<br>/webapp/WEB-INF/views/divisiongrade.jsp
### 4. 수강신청하기
다음 학기에 수강할 과목의 코드, 과목이름, 이수구분, 학점을 입력하여 DB에 저장한다.
<br>/webapp/WEB-INF/views/registercourse.jsp
<br>/webapp/WEB-INF/views/registeredcourse.jsp
### 5. 수강신청 조회
수강신청한 과목들을 보여준다.
<br>/webapp/WEB-INF/views/checkregister.jsp
##/src/main/java
**Controller**
<br>/kr/ac/hansung/controller/gradesController.java
<br>/kr/ac/hansung/controller/HomeController.java
<br>**DAO**
<br>/kr/ac/hansung/dao/OfferDAO.java
<br>/kr/ac/hansung/dao/OfferMapper.java
<br>**Model**
<br>/kr/ac/hansung/model/Offer.java
<br>**Service**
<br>/kr/ac/hansung/service/GradesService.java