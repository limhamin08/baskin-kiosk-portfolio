<div align="center">

# 🍦 베스킨라빈스 키오스크 주문 시스템

### Java · Spring Boot 기반 주문 및 결제 웹 서비스

<p>
  상품 선택부터 주문·결제까지의 과정을 구현한 팀 프로젝트입니다.
</p>

<br>

<img src="https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk&logoColor=white">
<img src="https://img.shields.io/badge/Spring%20Boot-2.9.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
<img src="https://img.shields.io/badge/Oracle-21c-F80000?style=for-the-badge&logo=oracle&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">

</div>

<br>

## 📌 프로젝트 소개

베스킨라빈스 키오스크의 상품 선택부터 장바구니, 인증, 배송지 관리, 결제까지의 전체 주문 과정을 구현했습니다.

사용자가 편리하게 주문할 수 있도록 화면 흐름을 구성하고, 서버 입력값 검증과 예외 처리를 통해 안정적인 주문 프로세스를 구현하는 것을 목표로 했습니다.

---

## 🗓️ 프로젝트 개요

| 구분 | 내용 |
|---|---|
| 프로젝트명 | 베스킨라빈스 키오스크 주문 시스템 |
| 개발 기간 | 2025.01.20 ~ 2025.04.28 |
| 프로젝트 유형 | 팀 프로젝트 |
| 개발 환경 | Java 17, Spring Boot, Tomcat 9.0 |
| 데이터베이스 | Oracle Database 21c XE |
| 협업 도구 | GitHub |
| 배포 환경 | AWS EC2 |

---

## 🛠️ 기술 스택

### Backend

- Java 17
- Spring Boot
- Spring MVC
- Tomcat

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap
- AJAX

### Database & Collaboration

- Oracle Database 21c XE
- SQL
- GitHub
- AWS EC2

---

## ✨ 주요 기능

- 🍨 상품 조회 및 선택
- 🛒 장바구니 기능
- 💳 포인트 및 쿠폰 결제
- 📱 QR 기반 본인 인증
- 👤 비회원 주문
- 📍 배송지 등록·수정·삭제
- 🧾 주문 및 결제 처리
- ✅ 서버 입력 데이터 검증
- ⚠️ 결제 오류 및 안내 알림
- 🖥️ 주문 단계별 화면 전환
- 🔧 관리자 상품 관리

---

## 👨‍💻 나의 담당 업무

### QR 인증 기반 비회원 주문

QR 인증을 통해 비회원도 주문할 수 있도록 인증 과정을 구현했습니다.

인증 성공 여부에 따라 주문 가능 상태를 분기하고, 인증 실패 시 사용자에게 안내 메시지가 표시되도록 처리했습니다.

### 주문 및 결제 프로세스

Spring Boot 기반으로 주문·결제 처리 흐름을 구현했습니다.

포인트 사용, 결제 단계별 화면 전환, 결제 오류 및 주문 완료 상황을 분기 처리했습니다.

### 배송지 관리

사용자가 배송지를 등록, 수정, 삭제할 수 있는 기능을 구현했습니다.

배송지 정보가 주문 및 결제 과정과 연동되도록 프론트엔드와 백엔드 간 데이터 전달을 처리했습니다.

### 입력값 검증 및 예외 처리

서버로 전달되는 데이터를 정제하고 필수값과 형식을 검증했습니다.

잘못된 입력, 인증 실패, 결제 오류가 발생했을 때 다음 단계로 진행되지 않도록 처리했습니다.

---

## 🎬 시연 영상

상품 선택부터 장바구니, QR 인증, 배송지 관리, 결제 및 주문 완료까지의 과정을 확인할 수 있습니다.

<div align="center">

[![키오스크 주문 시스템 시연 영상](https://img.youtube.com/vi/5hNjGRfTtsc/maxresdefault.jpg)](https://youtu.be/5hNjGRfTtsc)

**▶ [시연 영상 바로 보기](https://youtu.be/5hNjGRfTtsc)**

</div>

---

## 💡 문제 해결 경험

주문 과정에서는 인증 상태와 배송지 정보, 결제 정보에 따라 처리 결과가 달라질 수 있었습니다.

이를 해결하기 위해 각 단계에서 입력값과 인증 상태를 확인하고, 오류가 발생하면 다음 단계로 넘어가지 않도록 분기 처리했습니다.

또한 프론트엔드에서 전달된 값도 서버에서 다시 검증하여 잘못된 주문 요청을 방지했습니다.

---

## 📚 프로젝트를 통해 배운 점

- Spring Boot 웹 애플리케이션의 전체 처리 흐름
- 프론트엔드와 백엔드 간 데이터 연동
- Oracle 데이터베이스 활용
- 주문·결제 기능의 예외 처리
- 사용자 입력 데이터 검증
- GitHub 기반 팀 프로젝트 협업
- AWS EC2 배포 과정

---

## 🔗 관련 링크

- 👥 [팀 프로젝트 전체 저장소](https://github.com/SyOoOnee/javawork)
- 🎬 [프로젝트 시연 영상](https://youtu.be/5hNjGRfTtsc)

---

<div align="center">

### Thank you for visiting my project! 🍦

</div>
