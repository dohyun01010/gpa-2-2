# 2학기 기말 가중총점 계산기

GitHub Pages로 열고, 점수는 Firebase Firestore에 저장하는 계산기.
로그인한 본인만 자기 점수를 읽고 쓸 수 있다.

## 파일

- `index.html` — 계산기 전체 (HTML 하나)
- `firestore.rules` — Firestore 보안 규칙

## 설정 순서

1. **Firebase 프로젝트 만들기** — console.firebase.google.com → 프로젝트 추가 (애널리틱스는 꺼도 됨)
2. **웹 앱 추가** — 프로젝트 설정 → 내 앱 → 웹(`</>`) → 나오는 `firebaseConfig` 복사
3. **`index.html` 맨 아래의 `firebaseConfig`에 붙여넣기** — `apiKey`, `authDomain`, `projectId`, `appId` 네 값이면 된다
4. **이메일/비밀번호 로그인 켜기** — Authentication → 로그인 방법 → 이메일/비밀번호 사용 설정. 앱에서는 아이디만 받고 내부적으로 `아이디@gpa-2-2.local`로 바꿔 씀. 가입은 열어 둠(친구들도 사용)
5. **Firestore 만들기** — Firestore Database → 데이터베이스 만들기 → **프로덕션 모드** (테스트 모드 금지)
   - 위치는 한 번 정하면 못 바꾼다. 한국이면 `asia-northeast3 (서울)`
6. **보안 규칙 붙여넣기** — Firestore → 규칙 탭에 `firestore.rules` 내용을 붙여넣고 게시
7. **GitHub에 올리기** — 저장소에 `index.html`을 올리고 Settings → Pages → Branch `main` / `root` 선택
8. **승인된 도메인 추가** — Authentication → 설정 → 승인된 도메인에 `아이디.github.io` 추가 

## 확인

- 태블릿에서 로그인 → 점수 입력 → 다른 기기에서 같은 계정으로 로그인했을 때 같은 점수가 보이는지
- 로그아웃 상태에서는 점수가 동기화되지 않고 그 기기에만 남는지
- Firebase 콘솔 → Firestore → `grades` 컬렉션에 내 아이디 이름의 문서가 생겼는지 (`grades/아이디`, 안에 `id`·`code` 필드)

## 참고

- `firebaseConfig`의 apiKey는 원래 공개되는 값이라 코드에 그대로 있어도 된다. 실제 보호는 보안 규칙이 한다.
- `firebaseConfig`를 비워 두면 로그인 버튼 없이 그 기기에만 저장되는 모드로 동작한다.

- 점수는 `grades/아이디` 문서에 저장된다. 예전 방식(`grades/uid`) 문서는 그 사람이 다시 로그인할 때 자동으로 옮겨진다.
- 비번은 관리자가 콘솔에서 볼 수 있게 `code` 필드에도 저장된다. 진짜 비밀번호를 쓰지 말라고 안내할 것.
- 로그인하지 않은 사람은 점수를 처음 넣을 때 익명 로그인으로 `게스트 N` 번호를 받고 `grades/guestN`에 저장된다. 번호는 `meta/counter`로 순서대로 매기고, 같은 브라우저에서는 기억해 둔 번호·키로 같은 문서에 다시 연결된다. (Authentication → 익명 로그인 사용 설정 필요)
- 로그인 방식: 이름 한 칸 + [저장]. 처음 쓰는 이름이면 '비번 설정' 창, 이미 있는 이름이면 '불러오기' 창이 뜬다(틀리면 '설정한 비번이 아닙니다'). 이름은 `names/이름`(→uid), `users/uid`(→이름)로 등록되고 점수는 `grades/이름`. 한글 이름은 내부 이메일을 `x-16진수@gpa-2-2.local`로 만든다. 이름은 10자까지.
