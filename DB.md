# MariaDB 

## Patch Note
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