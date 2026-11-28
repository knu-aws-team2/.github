<div align="center">

<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/icon.png" width="96" alt="DDORI 아이콘" />

# DDORI (또리)

### 🦖 재난문자를, 아이의 말로

> **"평소엔 놀이처럼, 그날엔 침착하게."**<br/>
> 어려운 재난문자를 아이가 이해할 수 있는 쉬운 말로 바꿔 주고,<br/>
> 지금 해야 할 행동을 하나씩 알려 주고, 아이의 상태를 보호자에게 전달합니다.

[![앱 열기](https://img.shields.io/badge/앱_열기-DDORI-58B368?style=for-the-badge)](https://dadf4g1p0rou0.cloudfront.net)
[![PWA](https://img.shields.io/badge/PWA-설치_가능-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://dadf4g1p0rou0.cloudfront.net)
[![Amazon Bedrock](https://img.shields.io/badge/GenAI-Amazon_Bedrock-01A88D?style=for-the-badge&logo=amazonwebservices&logoColor=white)](#-아키텍처)

AWS Career Launchpad 경북대학교 PBL, GenAI 서비스 트랙 2팀, 2026.11

</div>

<!-- 시연 영상: GitHub 웹 편집기에서 DdoriShowcase-github.mp4를 이 자리에 끌어다 놓으면 user-attachments 주소가 생긴다. 그 주소 한 줄로 아래 <p> 블록을 바꾼다. -->
<p align="center">
  <img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/hero.jpg" width="80%" alt="DDORI 로고와 도우미 캐릭터 또또, 리리" />
</p>

---

### 💡 왜 DDORI인가?

재난문자에는 "낙하물", "대피 권고", "저지대"처럼 어른에게도 낯선 말이 많습니다.
아이가 혼자 있으면 무엇을 해야 할지 판단하기 어렵고, 보호자는 아이가 안전한지 바로 알기 어렵습니다.

> **📩 원래 재난문자**<br/>
> 오늘 10:12 대구 북구 북쪽 4km 지역 규모 3.5 지진 발생. 낙하물로부터 몸 보호에 유의 바랍니다.
>
> **🦖 또또가 바꾼 말**<br/>
> 대구 북구에 지진이 일어났어요. **떨어지는 물건으로부터 몸을 보호해요.**<br/>
> 💡 낙하물: 위에서 아래로 떨어지는 물건이에요.

---

## 🧩 주요 기능

<table>
<tr>
<td width="33%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/alert.jpg" alt="쉬운 말 재난 안내" /><br/>
<b>📩 쉬운 말 재난 안내</b><br/>
<sub>Amazon Bedrock이 쉬운 문장과 낱말 풀이로 바꾸고, Amazon Polly가 읽어 줍니다</sub>
</td>
<td width="33%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/cards.jpg" alt="따라 하기 행동 카드" /><br/>
<b>✅ 따라 하기 행동 카드</b><br/>
<sub>국민행동요령에서 가져온 행동을 하나씩 체크하며 따라 합니다</sub>
</td>
<td width="33%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/guardian.jpg" alt="보호자 실시간 연결" /><br/>
<b>📡 버튼 하나로 보호자에게</b><br/>
<sub>"괜찮아요", "도와줘요"가 보호자 화면에 실시간으로 전달됩니다</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/quiz.jpg" alt="학습과 배지" /><br/>
<b>🎓 평소엔 놀이처럼</b><br/>
<sub>재난별 레슨을 풀고 배지를 모으며 행동요령을 미리 익힙니다</sub>
</td>
<td width="33%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/ask.jpg" alt="또또에게 묻기" /><br/>
<b>💬 또또에게 묻기</b><br/>
<sub>Bedrock Knowledge Bases에서 근거를 찾아 쉬운 말로 답합니다</sub>
</td>
<td width="33%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/admin-lesson.jpg" alt="AI 문제 생성과 검수" /><br/>
<b>🧪 AI가 만들고, 사람이 확인</b><br/>
<sub>Bedrock이 만든 문제를 관리자가 근거 원문과 대조해 검수합니다</sub>
</td>
</tr>
</table>

| 지키는 원칙 | 어떻게 지키나 |
| --- | --- |
| **행동요령을 지어내지 않음** | 행동 안내는 공식 국민행동요령 문서에서만 가져오고, AI의 말은 Bedrock Guardrails가 근거에 비춰 검사합니다 |
| **재난 중에는 행동에만 집중** | 재난 알림이 오면 학습과 배지를 잠그고 안내와 응답에만 집중하게 합니다 |
| **위치는 필요할 때만** | 아이 위치는 "도와줘요"를 눌렀을 때만 보호자에게 보냅니다 |
| **공식 재난문자를 대신하지 않음** | 아이의 이해와 행동을 돕는 보조 서비스입니다 |

---

## 📦 레포지토리

<table>
<tr>
<td width="33%" valign="top">

### 📚 docs

기획, 아키텍처, 기술 결정

**[ddori-docs](https://github.com/knu-aws-team2/ddori-docs)**<br/>
서비스 목표, 기능 명세, ADR

</td>
<td width="33%" valign="top">

### 🖥️ frontend

아이, 보호자, 관리자 화면

**[ddori-frontend](https://github.com/knu-aws-team2/ddori-frontend)**<br/>
React PWA, Web Push, 지도

</td>
<td width="33%" valign="top">

### ⚙️ backend

API, AI, 알림, AWS 리소스

**[ddori-backend](https://github.com/knu-aws-team2/ddori-backend)**<br/>
Spring Boot, Lambda, CloudFormation

</td>
</tr>
</table>

---

## 🏗 아키텍처

<p align="center">
  <img src="https://raw.githubusercontent.com/knu-aws-team2/.github/main/profile/images/architecture.png" alt="DDORI 전체 아키텍처" width="100%" />
</p>

화면은 S3와 CloudFront로 배포한 PWA이고, API와 핵심 로직은 VPC 안의 EC2(Spring Boot)와 RDS(PostgreSQL)가 맡습니다.
재난문자 수집과 무응답 재알림은 EventBridge Scheduler, Lambda, SQS로 분리하고, 생성형 AI 기능은 Amazon Bedrock, Knowledge Bases, Guardrails, Polly로 구성했습니다. AWS 리소스는 모두 CloudFormation으로 만들었습니다.

| 파트 | 기술 |
| --- | --- |
| **화면** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) |
| **서버** | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python_(Lambda)-3776AB?style=flat-square&logo=python&logoColor=white) |
| **GenAI** | ![Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white) ![Knowledge Bases](https://img.shields.io/badge/Bedrock_Knowledge_Bases-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white) ![Guardrails](https://img.shields.io/badge/Bedrock_Guardrails-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white) ![Polly](https://img.shields.io/badge/Amazon_Polly-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white) |
| **인프라** | ![CloudFront](https://img.shields.io/badge/CloudFront-8C4FFF?style=flat-square&logo=amazonwebservices&logoColor=white) ![S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white) ![EC2](https://img.shields.io/badge/EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![RDS](https://img.shields.io/badge/RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white) ![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white) ![EventBridge](https://img.shields.io/badge/EventBridge_Scheduler-E7157B?style=flat-square&logo=amazonwebservices&logoColor=white) ![SQS](https://img.shields.io/badge/SQS-E7157B?style=flat-square&logo=amazonsqs&logoColor=white) ![CloudFormation](https://img.shields.io/badge/CloudFormation-E7157B?style=flat-square&logo=amazonwebservices&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

## 👥 팀원

<table align="center">
<tr>
<td align="center" width="25%">
<a href="https://github.com/junhyung-dev">
<img src="https://avatars.githubusercontent.com/junhyung-dev" width="100" alt="junhyung-dev" /><br/>
<sub><b>Junhyung Jeon</b></sub>
</a><br/>
<sub>junhyung-dev</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/wkddnjswns">
<img src="https://avatars.githubusercontent.com/wkddnjswns" width="100" alt="wkddnjswns" /><br/>
<sub><b>JANG WONJUN</b></sub>
</a><br/>
<sub>wkddnjswns</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/dogkim">
<img src="https://avatars.githubusercontent.com/dogkim" width="100" alt="dogkim" /><br/>
<sub><b>Dogyun Kim</b></sub>
</a><br/>
<sub>dogkim</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/HHHv-v">
<img src="https://avatars.githubusercontent.com/HHHv-v" width="100" alt="HHHv-v" /><br/>
<sub><b>Hanhui Hong</b></sub>
</a><br/>
<sub>HHHv-v</sub>
</td>
</tr>
</table>

<div align="center">
<sub>AWS Career Launchpad 경북대학교 컴퓨터학부 PBL, GenAI 서비스 트랙</sub>
</div>
