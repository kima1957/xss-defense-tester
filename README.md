# XSS Defense Tester (SSO 8.1)

SSO 8.1의 XSS 방어(Servlet Filter / XssInterceptor / 출력 인코딩 / returnURL 검증)를
검증하는 **독립 실행형 HTTP 호출기**. JDK 1.8, 외부 의존성 없음(`HttpURLConnection`).

판정 철학은 대응 문서 4.4 / 9절과 동일하다. 합격 기준은 "Interceptor가 차단했는가"가
아니라 **"위험 구문이 응답에서 실행 가능한 위치로 튀어나왔는가(breakout)"** 이다.
차단으로 통과하든 출력 인코딩으로 무해화돼 통과하든 둘 다 안전(PASS)으로 본다.

## ⚠ 사용 전 반드시

- **본인 소유의 테스트/스테이징 서버**에 대해서만, **사전 승인**하에 실행할 것. 운영 서버 금지.
- payload 안의 attacker 호스트로는 **실제 요청을 보내지 않는다**(응답 구조만으로 판정하므로 자기완결적).
- 세션 쿠키, 서버 주소 등 민감/환경 값은 **코드에 넣지 말고** 환경변수 / GitHub Secrets 로 주입.

## 로컬 실행

```bash
# 컴파일 (한글 주석 때문에 -encoding UTF-8 필수)
javac -encoding UTF-8 XssDefenseTester.java

# 실행 (환경변수로 대상 지정)
export SSO_BASE_URL="https://sso-staging.example.local"
export SSO_REG_HOST="portal.example.com"      # 실제 등록 SSO 사이트
export SSO_UNREG_HOST="unregistered.example"
export SSO_COOKIE="JSESSIONID=...."           # 인증 필요한 엔드포인트면
java -Dfile.encoding=UTF-8 XssDefenseTester

# 또는 CLI 인자로 baseUrl, regHost 만 빠르게
java XssDefenseTester https://sso-staging.example.local portal.example.com
```

FAIL 또는 ERROR가 하나라도 있으면 종료코드 1 → CI 게이트로 사용 가능.

## 케이스 (대응 문서 7절 기준)

| 그룹 | 컨텍스트 | 기대 | 내용 |
| --- | --- | --- | --- |
| A1~A3 | INTERCEPTOR | SAFE | `<script>`류 차단 대상 + 블랙리스트 우회형 |
| B1~B2 | HTML_ATTR | SAFE | hidden input attribute breakout (7.2) |
| C1~C2 | JS_STRING | SAFE | `location.href` / logoffservice.jsp JS 문자열 (7.3) → REVIEW |
| D1~D6 | URL_MOVE | SAFE | returnURL 차단 대상: `javascript:`,`data:`,`ftp:`,`//host`,미등록,CRLF (7.1) |
| E1~E3 | URL_MOVE | FUNCTIONAL | 정상 http/https 등록 host — 과차단 여부 확인 |

엔드포인트 경로/파라미터는 문서 예시값이므로 실제 시스템에 맞게 `buildCases()`에서 수정한다.

## 판정 결과

- **PASS**: 차단됐거나 안전 인코딩됨(breakout 없음)
- **FAIL**: 위험 구문이 실행 가능한 위치로 반사됨 / 정상 값 과차단
- **REVIEW**: JS 문자열이 escape된 것으로 보이나 실제 실행 여부는 헤드리스 브라우저로 확인 필요
- **ERROR**: 요청 실패(도달 불가, 타임아웃 등)

`[interceptor fired]` 태그로 "차단으로 통과"인지 "인코딩으로 통과"인지 구분된다.

## git 저장소로 올리기

```bash
cd xss-defense-tester
git init
git add .
git commit -m "feat: XSS defense HTTP tester (JDK 1.8)"
git branch -M main
git remote add origin <YOUR_REMOTE_URL>   # 예: git@github.com:org/xss-defense-tester.git
git push -u origin main
```

## GitHub Actions 로 CI 실행

`.github/workflows/xss-test.yml` 포함. **수동 실행(workflow_dispatch)** 기본.

1. 저장소 **Settings > Secrets and variables > Actions** 에서 시크릿 등록:
   `SSO_BASE_URL`, `SSO_REG_HOST`, `SSO_UNREG_HOST`, `SSO_ATTACKER_HOST`, `SSO_COOKIE`
2. **Actions** 탭 > `xss-defense-test` > **Run workflow**.

### 네트워크 도달성 (중요)

- 대상 SSO 서버가 **인터넷에서 접근 가능**해야 GitHub 클라우드 러너에서 돌아간다.
- **내부망에만 있으면** 사내망 안에 [self-hosted runner](https://docs.github.com/actions/hosting-your-own-runners)
  를 설치하고 워크플로의 `runs-on` 을 `[self-hosted, linux]` 로 바꾼다.
- 세션 쿠키는 만료되므로, 인증이 필요하면 짧게 유효한 테스트 계정 세션을 시크릿으로 넣거나
  로그인 스텝을 추가하는 방식을 검토한다.

## 확장 아이디어

- 이중 인코딩 우회(`%253Cscript%253E`) 케이스 추가 — 문서 51행의 반복 URL decode 대응 검증
- 앱의 실제 차단 응답 형태에 맞춰 `blockRedirectMarkers` / `blockJsonMarkers` 조정
- REVIEW(JS 실행) 케이스용 Playwright/Selenium 검증 스텝 추가
