# User

* [사용자 검색](#User--사용자-검색)
* [사용자 등록](#User--사용자-등록)
* [사용자 정보 갱신](#User--사용자-정보-갱신)
* [사용자 삭제](#User--사용자-삭제)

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
      <th>기본 값</th>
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
      <th>기본 값</th>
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
      <th>기본 값</th>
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
출력결과는 별도로 없으며, 변경이 완료된 경우 HTTP 코드가 204로 반환됩니다.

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
      <th>기본 값</th>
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
출력결과는 별도로 없으며, 변경이 완료된 경우 HTTP 코드가 204로 반환됩니다.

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