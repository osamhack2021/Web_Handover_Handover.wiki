# User

* [로그인](#User--로그인)
* [사용자 검색](#User--사용자-검색)
* [사용자 생성](#User--사용자-생성)
* [사용자 정보 갱신](#User--사용자-정보-갱신)
* [사용자 삭제](#User--사용자-삭제)

***

## User > 로그인
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>POST</td>
      <td>/login</td>
      <td>Handover 로그인</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>변수명</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>serviceNumber</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 군번</td>
    </tr>
    <tr>
      <td>password</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 비밀번호</td>
    </tr>
  </tbody>
</table>

### 3. 출력결과
<table>
  <thead>
    <tr>
      <th>필드</th>
      <th>타입</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>result</td>
      <td>String</td>
      <td></td>
    </tr>
    <tr>
      <td>token</td>
      <td>String</td>
      <td>JWT 토큰</td>
    </tr>
  </tbody>
</table>

### 4. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>401</td>
      <td>Authentication Failed: 인증에 실패했습니다.</td>
      <td>로그인 세션을 확인해주세요.</td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error</td>
      <td>서버 내부 오류입니다. 개발자에게 문의하세요.</td>
    </tr>
  </tbody>
</table>

***

## User > 사용자 검색
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td>/user</td>
      <td>Handover 회원 조회</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>변수명</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>serviceNumber</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 군번</td>
    </tr>
    <tr>
      <td>name</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 이름</td>
    </tr>
    <tr>
      <td>groupName</td>
      <td>String</td>
      <td>N</td>
      <td>사용자가 소속된 그룹 이름</td>
    </tr>
  </tbody>
</table>

### 3. 출력결과
<table>
  <thead>
    <tr>
      <th>필드</th>
      <th>타입</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>name</td>
      <td>String</td>
      <td>사용자 이름</td>
    </tr>
    <tr>
      <td>rank</td>
      <td>String</td>
      <td>사용자 계급</td>
    </tr>
    <tr>
      <td>title</td>
      <td>String</td>
      <td>사용자 직위</td>
    </tr>
    <tr>
      <td>group</td>
      <td>String</td>
      <td>사용자가 속한 부서</td>
    </tr>
    <tr>
      <td>email</td>
      <td>String</td>
      <td>사용자 이메일</td>
    </tr>
    <tr>
      <td>tel</td>
      <td>String</td>
      <td>사용자 전화번호</td>
    </tr>
  </tbody>
</table>

### 4. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>401</td>
      <td>Authentication Failed: 인증에 실패했습니다.</td>
      <td>로그인 세션을 확인해주세요.</td>
    </tr>
    <tr>
      <td>403</td>
      <td>Forbidden: 권한이 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>404</td>
      <td>Not Found: 검색 결과가 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error: 데이터베이스 오류입니다.</td>
      <td></td>
    </tr>
  </tbody>
</table>

***

## User > 사용자 생성
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>POST</td>
      <td>/user</td>
      <td>Handover 사용자 생성</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>변수명</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>serviceNumber</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 군번</td>
    </tr>
    <tr>
      <td>password</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 비밀번호</td>
    </tr>
    <tr>
      <td>name</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 이름</td>
    </tr>
    <tr>
      <td>rank</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 계급</td>
    </tr>
    <tr>
      <td>title</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 직위</td>
    </tr>
    <tr>
      <td>groupId</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 소속 부서</td>
    </tr>
    <tr>
      <td>email</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 이메일</td>
    </tr>
    <tr>
      <td>tel</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 전화번호</td>
    </tr>
  </tbody>
</table>

### 3. 출력결과
출력결과는 별도로 없으며, 생성이 완료된 경우 HTTP 코드가 `201`로 반환됩니다.

### 4. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>400</td>
      <td>잘못된 요청</td>
      <td>필수 요청 변수들을 모두 입력했는지 확인해주세요.</td>
    </tr>
    <tr>
      <td>400</td>
      <td>Duplicated Key Error: serviceNumber is already exists.</td>
      <td></td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error</td>
      <td>서버 내부 오류입니다. 개발자에게 문의해주세요.</td>
    </tr>
  </tbody>
</table>

***

## User > 사용자 정보 갱신
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UPDATE</td>
      <td>/user</td>
      <td>Handover 사용자 정보 갱신</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>변수명</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>serviceNumber</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 군번</td>
    </tr>
    <tr>
      <td>password</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 비밀번호</td>
    </tr>
    <tr>
      <td>name</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 이름</td>
    </tr>
    <tr>
      <td>rank</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 계급</td>
    </tr>
    <tr>
      <td>title</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 직위</td>
    </tr>
    <tr>
      <td>groupId</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 소속 부서</td>
    </tr>
    <tr>
      <td>email</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 이메일</td>
    </tr>
    <tr>
      <td>tel</td>
      <td>String</td>
      <td>N</td>
      <td>사용자 전화번호</td>
    </tr>
  </tbody>
</table>

### 3. 출력결과
출력결과는 별도로 없으며, 변경이 완료된 경우 HTTP 코드가 `204`로 반환됩니다.

### 4. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>400</td>
      <td>잘못된 요청</td>
      <td>필수 요청 변수들을 모두 입력했는지 확인해주세요.</td>
    </tr>
    <tr>
      <td>401</td>
      <td>Authentication Failed: 인증에 실패했습니다.</td>
      <td>로그인 세션을 확인해주세요.</td>
    </tr>
    <tr>
      <td>403</td>
      <td>Forbidden: 권한이 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>404</td>
      <td>Not Found: 요청한 군번을 찾을 수 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error</td>
      <td>서버 내부 오류입니다. 개발자에게 문의해주세요.</td>
    </tr>
  </tbody>
</table>

***

## User > 사용자 삭제
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DELETE</td>
      <td>/user</td>
      <td>Handover 사용자 삭제</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>변수명</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>serviceNumber</td>
      <td>String</td>
      <td>Y</td>
      <td>사용자 군번</td>
    </tr>
  </tbody>
</table>

### 3. 출력결과
출력결과는 별도로 없으며, 삭제가 완료된 경우 HTTP 코드가 `204`로 반환됩니다.

### 4. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>400</td>
      <td>잘못된 요청</td>
      <td>필수 요청 변수들을 모두 입력했는지 확인해주세요.</td>
    </tr>
    <tr>
      <td>401</td>
      <td>Authentication Failed: 인증에 실패했습니다.</td>
      <td>로그인 세션을 확인해주세요.</td>
    </tr>
    <tr>
      <td>403</td>
      <td>Forbidden: 권한이 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>404</td>
      <td>Not Found: 요청한 군번을 찾을 수 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error</td>
      <td>서버 내부 오류입니다. 개발자에게 문의해주세요.</td>
    </tr>
  </tbody>
</table>

***



# Item

* [서랍 검색](#Item--서랍-검색)
* [서랍 생성](#Item--서랍-생성)
* [문서 생성](#Item--문서-생성)

***

## Item > 서랍 검색
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td>/item</td>
      <td>Handover 서랍 조회</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>변수명</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>String</td>
      <td>N</td>
      <td>서랍 ID</td>
    </tr>
  </tbody>
</table>

### 3. 출력결과
<table>
  <thead>
    <tr>
      <th>필드</th>
      <th>타입</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>title</td>
      <td>String</td>
      <td>서랍 이름</td>
    </tr>
    <tr>
      <td>content</td>
      <td>String</td>
      <td>서랍 내용</td>
    </tr>
    <tr>
      <td>ownerServiceNumber</td>
      <td>Object</td>
      <td>소유자</td>
    </tr>
    <tr>
      <td>contributors</td>
      <td>[ Object, ]</td>
      <td>기여자들</td>
    </tr>
    <tr>
      <td>accessGroups</td>
      <td>{ read, edit }</td>
      <td>접근 권한 그룹들</td>
    </tr>
    <tr>
      <td>history</td>
      <td>[ Object, ]</td>
      <td>수정 기록</td>
    </tr>
    <tr>
      <td>lastModified</td>
      <td>String</td>
      <td>최종 수정 일시</td>
    </tr>
    <tr>
      <td>status</td>
      <td>String</td>
      <td>상태 { draft: 임시저장, archived: 보관, published: 게시 }</td>
    </tr>
    <tr>
      <td>inspection</td>
      <td>Object</td>
      <td>보안 검수 결과</td>
    </tr>
    <tr>
      <td>comments</td>
      <td>[ Object, ]</td>
      <td>댓글들</td>
    </tr>
    <tr>
      <td>tags</td>
      <td>[ String, ]</td>
      <td>태그들</td>
    </tr>
  </tbody>
</table>

### 4. 출력예시


요청변수 미 입력시
```
[
    {
        title: "서랍01",
        owner: {
            name: "조나단",
            rank: "대위",
            groupName: "해군 군수사령부"
        },
        contibutors: [
            { name: "오지환", rank: "중사", groupName: "해군 군수사령부" }
        ],
        accessGroups: {
            read: [ "해군 군수사령부", "해군 군수사령부 정보통신전대" ],
            edit: [ "해군 군수사령부" ]
        },
        lastModified: "2021-09-14 14:00:00",
        status: "published",
        inspection: {
            result: "true",
            by: { name: "박현준", "rank": "중령", groupName: "해군 군수사령부" },
            date: "2021-09-14 14:00:00"
        },
        tags: [ "인수인계" ]
    },
    {
        title: "서랍02",
        ...
    }
]
```

요청변수 입력시

```
{
    title: "서랍01",
    content: "서랍은 문서들을 담을 수 있는 공간입니다.",
    owner: {
        name: "조나단",
        rank: "대위",
        groupName: "해군 군수사령부"
    },
    contibutors: [
        { name: "오지환", rank: "중사", groupName: "해군 군수사령부" }
    ],
    accessGroups: {
        read: [ "해군 군수사령부", "해군 군수사령부 정보통신전대" ],
        edit: [ "해군 군수사령부" ]
    },
    history: {
        { date: "2021-08-31 10:00:00", user: { name: "조나단", rank: "대위", groupName: "해군 군수사령부" } }
    },
    status: "published",
    inspection: {
        result: "true",
        by: { name: "박현준", "rank": "중령", groupName: "해군 군수사령부" },
        date: "2021-09-14 14:00:00"
    },
    comments: [
        { content: "댓글입니다.", user: { name: "오지환", rank: "중사", groupName: "해군 군수사령부" } }
    ],
    tags: [ "인수인계" ]
}
```

### 5. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>401</td>
      <td>Authentication Failed: 인증에 실패했습니다.</td>
      <td>로그인 세션을 확인해주세요.</td>
    <tr>
      <td>404</td>
      <td>Not Found: 검색 결과가 없습니다.</td>
      <td></td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error: 데이터베이스 오류입니다.</td>
      <td></td>
    </tr>
  </tbody>
</table>

***

## Item > 서랍 생성
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>POST</td>
      <td>/item</td>
      <td>Handover 서랍 생성</td>
    </tr>
  </tbody>
</table>

### 2. 요청변수
<table>
  <thead>
    <tr>
      <th>필드</th>
      <th>타입</th>
      <th>필수여부</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>title</td>
      <td>String</td>
      <td>Y</td>
      <td>서랍 이름</td>
    </tr>
    <tr>
      <td>content</td>
      <td>String</td>
      <td>N</td>
      <td>서랍 내용</td>
    </tr>
    <tr>
      <td>accessGroups</td>
      <td>{ read, edit }</td>
      <td>N</td>
      <td>값 미지정시 소속부대로 설정</td>
    </tr>
    <tr>
      <td>status</td>
      <td>String</td>
      <td>Y</td>
      <td>상태 { draft: 임시저장, archived: 보관, published: 게시 }</td>
    </tr>
    <tr>
      <td>tags</td>
      <td>[ String, ]</td>
      <td>N</td>
      <td>태그들</td>
    </tr>
  </tbody>
</table>

### 3. 요청예제

```
{
    title: "우리부서 서랍",
    content: "서랍을 만들고 관리할 수 있어요.",
    accessGroups: {
        read: [ groupId ],
    },
    status: "draft",
    tags: [ "우리부대", "화이팅" ]
}
```

### 4. 출력결과
출력결과는 별도로 없으며, 생성이 완료된 경우 HTTP 코드가 `201`로 반환됩니다.

### 5. 에러코드
<table>
  <thead>
    <tr>
      <th>HTTP 코드</th>
      <th>에러 메세지</th>
      <th>조치방안</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>400</td>
      <td>잘못된 요청</td>
      <td>필수 요청 변수들을 모두 입력했는지 확인해주세요.</td>
    </tr>
    <tr>
      <td>401</td>
      <td>Authentication Failed: 인증에 실패했습니다.</td>
      <td>로그인 세션을 확인해주세요.</td>
    </tr>
    <tr>
      <td>500</td>
      <td>Interner Server Error: 데이터베이스 오류입니다.</td>
      <td></td>
    </tr>
  </tbody>
</table>

***

## Item > 서랍 정보 갱신
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UPDATE</td>
      <td>/item/:{서랍ID}</td>
      <td>Handover 서랍 정보 갱신</td>
    </tr>
  </tbody>
</table>

***

## Item > 서랍 삭제
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DELETE</td>
      <td>/item/:{서랍ID}</td>
      <td>Handover 서랍 삭제</td>
    </tr>
  </tbody>
</table>

***

## Item > 문서 생성
### 1. API 기본 정보
<table>
  <thead>
    <tr>
      <th>메서드</th>
      <th>요청 URL</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>POST</td>
      <td>/item/:{서랍ID}</td>
      <td>Handover 문서 생성</td>
    </tr>
  </tbody>
</table>
