# MariaDB 

<div align="center">
    <img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/0347d591-5f2d-4ef4-9290-6112a87fa445" alt="Example Image"/>
</div>

## Trigger
**데이터 무결성과 정합성**, 그리고 **효율적인 자원 관리**를 위하여 MariaDB 내 Trigger를 통해 데이터를 논리에 맞게 관리하였습니다.

이에 따라 PPM ERP solution에는 다음과 같은 Trigger가 적용되어 있습니다.

1. 업무 현황에 따른 일정 진행률 갱신 Trigger
2. 부모 일정의 깊이에 따른 일정의 깊이 갱신 및 설정 Trigger
3. 사원 이름과 구성원 이름 갱신 Trigger


## Patch Note
<details>
<summary>24.05.02</summary>

- DB 초안 완성

![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/c9a03bf6-5991-4135-ae43-ba37789136e5)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/ee6055c5-b90a-4a94-8730-8450e8efc5fa)

</details>

<details>
<summary>24.05.03</summary>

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
<summary>24.05.07</summary>

```
프로젝트
- 프로젝트 생성일시, 수정일시 추가

일정
- 일정 생성일시, 수정일시 추가

```

![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/03c54158-199a-4cf4-a582-49fbab09a332)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/873455c0-0111-42d8-a98d-6014cdc3f11a)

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

![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/f33f2a42-4fd1-4964-b262-f3da6b2f8381)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/c01e2bbe-5c1d-4b5c-8ee9-1e4deb48990d)


</details>

<details>
<summary>24.05.10</summary>

```
전체
- 공통코드를 제외한 PK가 INTEGER인 모든 테이블에 AUTO_INCREMENT 적용

공통코드(프로젝트 상태)
- 공통코드(프로젝트 상태)에서 '임시', '실행' 상태 삭제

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

![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/ee593249-f0e0-4fdd-8830-177f83da1a07)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/3e9eb4b1-22ad-4168-92ae-5d57cc19beea)


</details>

<details>
<summary>24.05.22</summary>

```
토큰
- 회원 관리를 위한 토큰 테이블 추가
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/da43465d-0d4c-46d2-8ce8-a0d01d92ddf1"  width="30%" height="30%"/>

```
발신
- 알림 기능 설계로 인한 속성 변경
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/c0642392-59e6-4c95-8d70-24d24940dfe2"  width="50%" height="50%"/>

```
알림
- 알림 기능 설계로 인한 속성 변경

카카오톡 템플릿, 이메일 템플릿
- 알림 기능 설계로 인한 템플릿 테이블 제거
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/8f3f1a52-3796-4109-a8bd-7dbf214e71cb"  width="50%" height="50%"/>

```
역할, PL 권한
- 역할 및 권한 처리 기능 설계로 인한 테이블 수정 및 삭제

구성원
- 역할 테이블 삭제로 인한 구성원 역할 ID 속성 삭제
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/9ee0ccbe-3558-4ae1-bb27-3cb391b2563a"  width="50%" height="50%"/>


![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/f609d2db-1502-4e94-a5e5-e59612d22cf4)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/572f1920-a100-4904-b163-2fb96e430a88)


</details>

<details>
<summary>24.05.31</summary>

```
구성원
- 구성원 참조 시, 사원 이름을 빈번히 사용하므로, 해당 테이블에 이름 속성 추가

권한
- 권한 역할명 -> 권한 구분으로 변경
- 권한 공통코드를 PM, PL, 참여자에서 PM, PL, PA로 변경
- 권한을 구성원 내부에 속성으로서 추가함에 따라, 권한 테이블 삭제
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/7c6bb2c7-4376-46cf-8401-ee63a8b081f3"  width="50%" height="50%"/>


![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/59a589b1-7879-4d2b-94fc-669545059fef)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/aa6b00a6-64f0-442e-a262-bf75095d9068)

</details>

<details>
<summary>24.06.03</summary>

```
구성원
- 구성원 권한 구분 속성명 수정 (project_member_role_name -> project_member_role_id)
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/cbd35665-b993-48e7-81b5-d76f234d7d5e"  width="80%" height="80%"/>


![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/37e2aedb-14a9-41d6-b873-56738d0ad332)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/8ccd4ccb-2bc3-4fa1-95ea-3320751d2d73)

</details>

<details>
<summary>24.06.04</summary>

```
알림
- 알림 속성명 수정 (read -> mark_as_read)
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/7e82dec9-53d3-4caf-8010-0ec7f03f1ca3"  width="80%" height="80%"/>


![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/89c800ab-d98d-42a6-b117-4773e2825b71)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/d7e942af-9496-45ce-903e-ece0ec30e5e7)


</details>


<details>
<summary>24.06.09</summary>

```
회원
- 관리자 추가로 인한 회원 역할 속성 추가
```

<img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/e8f5788b-f90f-4712-a8ab-87f0cfc6b24e"  width="15%" height="15%"/>


![주제영역1_LOG](https://github.com/OmokNoonE/PPM-backend/assets/118791747/0f6e68d7-585b-46bb-ad31-ea439b5d4952)
![주제영역1_PHY_MYSQL](https://github.com/OmokNoonE/PPM-backend/assets/118791747/7db1fe6a-7402-40fc-b653-4f491ad23dcf)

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

