<div align="center">
    <a href="https://mariadb.org/" rel="nofollow"><img src="https://github.com/OmokNoonE/PPM-backend/assets/118791747/0347d591-5f2d-4ef4-9290-6112a87fa445" alt="Example Image"/>
</div>

> MariaDB는 MySQL 데이터베이스 관리 시스템의 오픈 소스 대안으로, MySQL의 창시자들이 만든 데이터베이스 관리 시스템(DBMS)입니다. MariaDB는 높은 성능과 안정성, 확장성을 제공하며, 다양한 운영 체제와 플랫폼에서 사용할 수 있습니다.

# 도입 이유
1. **오픈 소스 및 비용 효율성**<br>
MariaDB는 오픈 소스로 제공되어 라이선스 비용이 없으며, 이로 인해 비용을 절감할 수 있습니다.

2. **MySQL 호환성**<br>
MariaDB는 MySQL과의 호환성을 보장하기 때문에, 기존에 MySQL을 사용하던 기업들이 비교적 쉽게 마이그레이션할 수 있습니다. 기존 MySQL 애플리케이션을 MariaDB로 이전할 때 큰 수정 없이 호환성을 유지할 수 있어 편리합니다.

3. **고성능 및 확장성**<br>
MariaDB는 InnoDB와 같은 고성능 스토리지 엔진을 사용하여 뛰어난 성능을 제공합니다. 클러스터링과 분산 데이터베이스를 지원하여 대규모 트래픽 처리와 데이터베이스 확장이 필요한 경우에도 용이합니다.

4. **커뮤니티 지원과 지속적인 개발**<br>
MariaDB는 활발한 커뮤니티와 개발자들에 의해 지속적으로 개발 및 업데이트되고 있습니다. 이는 버그 수정, 보안 강화, 새로운 기능 추가 등에 있어서 안정성과 기능성을 지속적으로 향상시킬 수 있는 장점을 제공합니다.

5. **보안 강화**<br>
MariaDB는 강력한 보안 기능을 갖추고 있습니다. 데이터 암호화, SSL 연결 지원, 강화된 사용자 인증 및 권한 관리 등의 기능을 제공하여 데이터베이스의 보안을 강화할 수 있습니다.

6. **업계 인식과 신뢰도**<br>
MariaDB는 많은 기업에서 사용되고 있으며, 이미 업계에서 검증된 데이터베이스 시스템으로 인식되고 있습니다. 이는 신규 도입 시 안정성과 신뢰성을 보장받을 수 있는 요소가 됩니다.

# Trigger
**데이터 무결성과 정합성**, 그리고 **효율적인 자원 관리**를 위하여 MariaDB 내 Trigger를 통해 데이터를 논리에 맞게 관리하였습니다.

이에 따라 PPM ERP solution에는 다음과 같은 Trigger가 적용되어 있습니다.

1. 업무 현황에 따른 일정 진행률 갱신 Trigger
2. 부모 일정의 깊이에 따른 일정의 깊이 갱신 및 설정 Trigger
3. 사원 이름과 구성원 이름 갱신 Trigger


# Patch Note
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

