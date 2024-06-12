# MariaDB 

## Patch Note
<details>
<summary>24.05.02</summary>

### DB 초안 완성

![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/c9a03bf6-5991-4135-ae43-ba37789136e5)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/ee6055c5-b90a-4a94-8730-8450e8efc5fa)

</details>

<details>
<summary>24.05.07</summary>

```
알림
- 카카오톡, 이메일 기능 도입으로 인한 **템플릿 테이블 추가**

일정
- 일정에 필요한 **업무 테이블 추가**
```

![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/5a03a646-81c7-4911-a960-c70cb470615a)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/273e2445-ded6-4359-825d-dd0209e0b05b)

</details>


<details>
<summary>24.05.08</summary>

```
전체
- 모든 테이블에 삭제여부(테이블명_is_deleted), 삭제일시(테이블명_deleted_date) 추가

공통코드 테이블
- 공통코드 식별자 이름 변경 '공통코드(code_code)' -> '공통코드 ID'(code_id)
- 공통코드, 공통코드그룹 삭제일시를 제외한 모든 속성에 NOTNULL 부여

회원 테이블
- 회원(employee)테이블의 이름과 비밀번호의 길이, 컬럼명이 뒤바뀐 오류 수정
```

</details>

<details>
<summary>24.05.09</summary>

```
전체
- 공통코드를 제외한 PK가 INTEGER인 모든 테이블에 AUTO_INCREMENT 적용

휴일 테이블
- 휴일 삭제 일시를 제외한 모든 속성에 NotNull 부여

그래프 테이블
- MongoDB 이전으로 인한 삭제

일정요구사항맵 테이블
- 인조키(PK) 추가

PL권한 테이블
- 인조키(PK) 추가
- PL권한 테이블의 테이블명 변경 (project_lead_permission -> pl_permission)

```

</details>


# MongoDB
### 도입 배경
데이터 가시성을 위해 대시보드에 각 프로젝트의 상태를 그래프로 시각화하기로 결정했습니다. <br>
프로젝트마다 서로 다른 4개의 그래프가 필요하며, 각 그래프의 유형이 다르기 때문에 요구되는 데이터의 형식과 양이 모두 상이했습니다.<br>

### 도입 이유
기존의 mariaDB를 사용할 수도 있었지만, MongoDB를 도입하기로 결정한 이유는 다음과 같습니다.
1. 다양한 데이터 구조의 유연한 처리<br> 관계형 데이터베이스와 달리 스키마리스 구조를 이용해 다양한 데이터 형식을 자유롭게 저장할 수 있습니다. 이를 통해 각 그래프가 필요로 하는 데이터 구조를 자유롭게 설계하고 저장할 수 있었습니다.
2. 데이터 정합성 유지 및 성능 향상<br> 다양한 데이터 소스를 통합할 때, 관계형 데이터베이스에서는 조인 연산을 통해 이를 해결할 수 있지만, 복잡성과 성능 저하의 문제가 발생할 수 있습니다. MongoDB는 중첩 문서 구조를 통해 한 문서 내에서 관련 데이터를 모두 포함할 수 있습니다. 이를 통해 데이터 정합성을 유지하면서도 복잡한 조인 없이 성능을 최적화할 수 있습니다.
3. 확장성과 유연성<br> 스키마를 자유롭게 변경할 수 있어, 프로젝트의 요구사항이 변할 때 빠르게 대응할 수 있습니다. 또한 수평 확장이 용이하여 데이터가 증가하더라도 시스템을 쉽게 확장할 수 있습니다. 

