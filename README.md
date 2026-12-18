# Service Rate Calculator

Remote Support / Onboard Support 서비스 견적을 계산하는 웹 페이지입니다.

- 화면은 GitHub Pages에서 열립니다. 직원들은 주소만 열면 되고, 로그인할 필요가 없습니다.
- 요율은 Firebase에 저장해서 모두가 같은 값을 봅니다.
- Rates 탭은 평소에 읽기 전용입니다. **Edit rates**를 누르고 비밀번호를 넣어야 고칠 수 있고,
  **Save for everyone**을 누르면 모든 사람에게 바로 반영됩니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 계산기 화면 전체 |
| `rates.json` | 처음 요율값. Firebase에 아직 저장된 요율이 없거나 연결이 안 될 때 이 값을 씁니다 |
| `firestore.rules` | Firebase 보안 규칙 (누구나 읽기, 편집용 계정만 저장) |
| `README.md` | 이 안내 문서 |

요율을 고르는 순서는 **Firebase에 저장된 요율 → `rates.json` → `index.html` 안의 기본값**입니다.

---

## 1단계. Firebase 설정 (처음 한 번, 15분 정도)

1. https://console.firebase.google.com 에 Google 계정으로 들어가서 **프로젝트 추가**를 누릅니다.
   이름은 `service-rate-calculator`처럼 정하고, Google Analytics는 꺼도 됩니다.

2. **데이터베이스 만들기**
   - 왼쪽 메뉴 **빌드 → Firestore Database → 데이터베이스 만들기**
   - 위치는 **asia-northeast3 (서울)**, 모드는 **프로덕션 모드**로 만듭니다.
   - 위쪽 **규칙** 탭에서 내용을 모두 지우고 `firestore.rules` 파일 내용을 붙여넣은 뒤 **게시**를 누릅니다.

3. **편집용 계정 만들기**
   - 왼쪽 메뉴 **빌드 → Authentication → 시작하기**
   - **로그인 방법** 탭에서 **이메일/비밀번호**를 켜고 저장합니다.
   - **사용자** 탭에서 **사용자 추가**를 누르고 아래처럼 입력합니다.
     - 이메일: `rates-editor@example.com`
     - 비밀번호: `<직원용 비밀번호>-srcalc` (예: 직원용 비밀번호가 `0000`이면 `0000-srcalc`)
   - Firebase는 비밀번호가 6자 이상이어야 해서, 화면에서 직원용 비밀번호를 입력하면 앱이 뒤에 `-srcalc`를 붙여서 보냅니다.
     직원들에게는 짧은 직원용 비밀번호만 알려주면 됩니다. 이 저장소는 공개되므로 비밀번호를 여기에 적지 마세요.

4. **웹 앱 등록하고 설정값 복사**
   - 왼쪽 위 톱니바퀴 **프로젝트 설정 → 일반** 아래쪽 **내 앱**에서 웹 아이콘(`</>`)을 누릅니다.
   - 앱 이름을 넣고 등록하면 `firebaseConfig = { apiKey: ..., ... }` 값이 나옵니다.
   - `index.html`을 메모장 등으로 열고 `const FIREBASE_CONFIG = {` 부분의 빈 따옴표 6개를 그 값으로 채웁니다.

     ```js
     const FIREBASE_CONFIG = {
       apiKey: 'AIza...',
       authDomain: 'service-rate-calculator.firebaseapp.com',
       projectId: 'service-rate-calculator',
       storageBucket: 'service-rate-calculator.appspot.com',
       messagingSenderId: '1234567890',
       appId: '1:1234567890:web:abcdef'
     };
     ```

   - 이 값은 페이지에 공개돼도 괜찮은 값입니다. 저장 권한은 위에서 넣은 보안 규칙과 편집용 계정 비밀번호가 막습니다.

## 2단계. GitHub Pages에 올리기

1. github.com에서 **+ → New repository**로 저장소를 만듭니다. 이름 예: `service-rate-calculator`.
   무료 계정은 **Public**이어야 GitHub Pages를 쓸 수 있습니다.
2. **Add file → Upload files**로 `index.html`(Firebase 값을 채운 것), `rates.json`, `firestore.rules`, `README.md`를 올리고
   **Commit changes**를 누릅니다.
3. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 하고 **Save**를 누릅니다.
4. 1~2분 뒤 나오는 주소(`https://<GitHub 아이디>.github.io/service-rate-calculator/`)를 엽니다.

## 3단계. 로그인 허용 주소 추가

Firebase 콘솔 **Authentication → 설정 → 승인된 도메인**에서 **도메인 추가**를 누르고
`<GitHub 아이디>.github.io`를 넣습니다. 이걸 안 하면 비밀번호를 맞게 넣어도 잠금이 풀리지 않습니다.

## 참고: 처음에는 rates.json 값이 쓰입니다

Firebase에 요율을 한 번도 저장하지 않은 동안에는 `rates.json` 값이 쓰이고, Rates 탭에
"Loaded from rates.json (no shared rates saved yet)"라고 표시됩니다.
처음으로 **Save for everyone**을 누른 순간부터는 Firebase에 저장된 요율이 쓰이고 "Shared rates · last saved …"로 바뀝니다.

---

## 평소 사용

- **직원**: 주소를 열고 Calculator 탭에서 계산합니다. Rates 탭에서는 현재 요율을 볼 수만 있습니다.
- **요율 바꾸기**: Rates 탭 → **Edit rates** → 직원용 비밀번호 → **Unlock** → 숫자 수정 → **Save for everyone**.
  다른 사람 화면에도 바로 반영됩니다. 다 고친 뒤에는 **Lock**을 누르세요. 탭을 닫아도 잠깁니다.
- 저장하지 않고 **Lock**을 누르면 고친 내용은 버려집니다.

## 비밀번호 바꾸기

Firebase 콘솔 **Authentication → 사용자**에서 `rates-editor@example.com` 줄 오른쪽 메뉴로 비밀번호를 바꿉니다.
새 비밀번호 뒤에 `-srcalc`를 붙여서 저장하세요. 예: 화면에서 `7788`을 쓰려면 Firebase에는 `7788-srcalc`.
`index.html`은 고칠 필요가 없습니다.

## 주의

- 네 자리 숫자 비밀번호는 추측하기 쉽습니다. Firebase가 여러 번 틀리면 잠시 막아주긴 하지만,
  더 안전하게 하려면 비밀번호를 길게 바꾸세요.
- GitHub Pages 주소는 아는 사람이면 누구나 열 수 있습니다(검색엔진에는 안 잡히게 해 두었습니다).
  회사 요율과 내부 계산 방식이 들어 있으니 공개해도 되는지 확인한 뒤 올리세요.
- Firebase 무료 요금제(Spark)로 충분합니다. 결제 정보를 등록하지 않아도 됩니다.
