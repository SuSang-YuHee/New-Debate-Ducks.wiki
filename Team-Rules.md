# Common Rules

- 업무는 Issues에 공유 후 Projects에서 관리
- 즉시 해결 되어야 하는 문제는 Issues에 공유
- 추가 논의 사항은 Discussions에 공유
- 기타 공유 사항은 디스코드 혹은 채팅방에 공유
- 기본적으로 논의는 Comment 활용
- 회의가 필요한 경우 요청
- 정규 회의는 월요일

# Common Convention

### Case
| Type | Case |
| --- | --- |
| 컴포넌트 | PascalCase |
| 변수 | camelCase(명사) *배열: -(e)s, listOf- |
| 함수 | camelCase(동사) |
| 상수 | UPPER_DELIMITER_CASE |
| 패키지, 모듈 | lowercase |
| 클래스(CSS) | kebab-case, B__E(요소)—M(속성) |
| 테이블 | PascalCase |
| 컬럼(DB) | snake_case |

### Prefix
| Prefix | Description |
| --- | --- |
| is | Boolean 값 |
| prev / next | 이전 / 이후 |
| min / max | 최소 / 최대 |
| init | 초기값 할당 |
| set | 값 할당 |
| get | 값 취득 |
| create | 레코드 추가 |
| update | 컬럼 내용 수정 |
| delete | 레코드 삭제 |

### Etc.
- var 사용 금지, const 우선 사용
- 기명 함수 컴포넌트 사용

# Git Convention

### Git Flow

1. 공용 원격 저장소에서 개인 원격 저장소로 Fork
2. 개인 원격 저장소에서 개인 로컬 저장소로 Clone
3. 개인 로컬 저장소의 dev 브랜치에서 feat|hotfix 브랜치 생성
4. 개인 로컬 저장소의 feat|hotfix 브랜치에서 작업
5. 개인 원격 저장소의 feat|hotfix 브랜치에 Push
6. 공용 원격 저장소의 dev 브랜치에 Pull Request O (직접 Push X)
7. 코드 리뷰 후 병합
8. 해당 feat|hotfix 브랜치 삭제

### Git Message

- 커밋 타입을 [ ] 안에 넣고 한칸 띄워서 제목 작성
- 제목은 한글 명사로만 작성 (이름은 영어 사용 가능)
  - Ex. [Docs] Readme.md 수정
- 줄 바꿈을 통해서 제목과 본문을 구분 (본문 생략 가능)
- 본문은 한글로 작성 (이름은 영어 사용 가능, 50자 이내 작성)
- 본문이 여러 줄 일 때는 "-" 로 구분
- 본문 내용은 "어떻게" 보다는 "무엇을", "왜"를 설명
- Template
  ```bash
  [Type] Title

  Content
  # ----------
  # Type list
  # [Add] 기능 추가
  # [Update] 기능 개선
  # [Delete] 기능 삭제
  # [Change] 개선을 위한 수정
  # [Modify] 실수를 바로잡기 위한 수정
  # [Fix] 에러 해결
  # [Style] CSS 관련 작업
  # [Docs] 문서 관련 작업
  # [Test] 테스트 관련 작업
  # ----------
  # 개조식으로 작성
  # 본문 내용이 여러 줄일 때는 "-"로 구분
  # 본문 내용은 "어떻게" 보다는 "무엇을", "왜"를 설명
  # ----------
  ```

### Branch

| Type | Pattern | Description |
| --- | --- | --- | 
| main | main | 배포 된 버전 |
| development | dev | 개발 중인 버전 |
| feature | feat/branch-name | 개발 중인 기능 | 
| hotfix | hotfix/branch-name | 긴급 수정 사항 |

# PR Convention

### PR 제목
```
[Client | Server | Deploy] title
```
### PR 본문
```
#### 반영 브랜치
ex) feat/login -> dev

#### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

#### 테스트 결과
ex) 현재 브랜치에서 구글 소셜 로그인 기능이 정상적으로 동작했습니다.(결과물에 대한 스크린샷 및 GIF를 첨부)
```

### PR 작성 시
- assignees 및 label 지정
- 관련 된 이슈가 있을 경우 Linked issue 지정
- 테스트 결과는 생략 가능

