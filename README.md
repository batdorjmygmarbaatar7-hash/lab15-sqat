# Лаб 15 — Git workflow, PR review ба CI

**Овог нэр:** М. Батдорж  
**Оюутны код:** B252270136

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.9.12[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-48-generic", arch: "amd64", family: "unix"
```

Ажлын хэлбэр: **ГАНЦААРАА** (нөөц хувилбар) — Required approvals = 0, өөрийн PR-аа 1 цаг завсарласны дараа self-review хийж, мөн AI (ChatGPT)-аар review хийлгэсэн (`review-ai.md`).

## Хэсэг 1 — Репо + хамгаалагдсан main

Ruleset `protect-main` (`results/ruleset.json`), Target: default branch (main), Enforcement: **Active**:
- Require a pull request before merging — Required approvals: **0** (ганцаараа; GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй)
- Require status checks to pass — **build** (`strict_required_status_checks_policy: true` = Require branches to be up to date)
- Block force pushes (`non_fast_forward`)
- Bypass list: **хоосон**

`results/direct-push-rejected.txt` — main руу шууд push татгалзсан:
```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```
Дараа нь `git reset --hard origin/main`-ээр локал commit-оо буцаасан.

## Хэсэг 2–3 — PR #1: multiply, divide

PR: https://github.com/batdorjmygmarbaatar7-hash/lab15-sqat/pull/1 (Squash and merge, ногоон CI)

- `multiply(a, b)`, `divide(a, b)` (b == 0 → `IllegalArgumentException("0-д хуваах боломжгүй")`); multiply-д 3 тест (эерэг, 0, сөрөг), divide-д 3 тест (энгийн, таслагдах хуваалт `divide(-7, 2) == -3`, `assertThrows` 0-д хуваах).
- Review-ийн дараа: `Math.multiplyExact` (overflow → `ArithmeticException`), `Integer.MIN_VALUE / -1` → `ArithmeticException`, 2 тест нэмсэн. Нийт 12 тест (`results/mvn-verify-pr1.txt`).

### Review-ийн олдворууд

| Олдвор | Checklist-ийн чиглэл | Хэн | Авторын хариу |
|---|---|---|---|
| `multiply`: `a * b` int overflow (`Calculator.java:23`) | 1. Зөв байдал | AI №1 | **Зассан** — `Math.multiplyExact`, тест `multiplyOverflowThrows` |
| `Integer.MIN_VALUE / -1` overflow (`Calculator.java:35`) | 1. Зөв байдал | AI №2 | **Зассан** — `ArithmeticException`, тест `divideNegativeDivisorAndOverflow` |
| divide хоёр өөр exception шиднэ (`Calculator.java:41`) | 5. Дизайн | Self-review | **Няцаасан** — 0-д хуваах = буруу оролт (IllegalArgumentException, TODO-гийн шаардлага), MIN/-1 = үр дүнгийн overflow (Math.*Exact-тэй нийцтэй); Javadoc-д @throws |
| Exception-ий мессежийг яг текстээр шалгадаг (`CalculatorTest.java:75`) | 2. Тестүүд | Self-review | **Няцаасан** — мессеж нь TODO-д заасан шаардлага, өөрчлөгдвөл тест барих нь зөв |
| PR-ын тайлбар overflow-ийн засварыг тусгаагүй | 6. Процесс | Self-review | **Зассан** — PR тайлбарт "Review-ийн дараах өөрчлөлт" нэмсэн |
| Шууд push татгалзсан, "build" check хүлээгдсэн (results/) | 6. Процесс | AI №9, №10 | **Няцаасан** — Хэсэг 1-ийн зориуд хийсэн шалгалтын нотолгоо (худал дохио) |

AI-ийн бүх 11 олдвор ба шийдвэр: [`review-ai.md`](review-ai.md).

## Хэсэг 4 — PR #2: улаан CI-ийг зориуд үзэх

PR: https://github.com/batdorjmygmarbaatar7-hash/lab15-sqat/pull/2 — 3 commit, Checks-ийн түүх: улаан → улаан → ногоон.

**Commit 1 — `feat: percent (deliberately bad)`** — Checkstyle улаан (`results/pr2-1-checkstyle.txt`, 6 зөрчил):
```
Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
```

**Commit 2 — `style: fix naming, braces, whitespace (coverage still red)`** — JaCoCo улаан (`results/pr2-2-coverage.txt`):
```
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**Commit 3 — `test: percentOf tests incl. b == 0 branch (green)`** — ногоон (`results/pr2-3-green.txt`): `Tests run: 14, Failures: 0`, `All coverage checks have been met`, `BUILD SUCCESS`.

**Яагаад эхний логт JaCoCo гараагүй вэ.** Maven-ий lifecycle үе шатууд дарааллаараа ажиллана: `validate` → `compile` → `test` → `package` → `verify`. Checkstyle нь хамгийн эхний `validate` үе шатанд холбогдсон бөгөөд `failOnViolation=true` тул зөрчил олмогц build тэр дор нь зогсдог — `test` (Surefire) ба `verify` (JaCoCo check) үе шат огт эхлээгүй. Хэв маягийг засахад л build `verify` хүртэл явж гурав дахь хаалга (хамралт ≥ 80%) ажилласан. Тестгүй 3 мөр нэмэгдсэнээр 9/12 = 0.75 болсон.

## Дүгнэлт

Review нь CI-ийн барьж чадахгүй зүйлсийг олсон: `multiply`-ийн int overflow ба `Integer.MIN_VALUE / -1` гэсэн зааг тохиолдлууд — тест бүгд ногоон, хамралт 80%-иас дээш, Checkstyle 0 байсан ч код буруу үр дүн буцаах боломжтой байсан, учир нь тест зохиогч тэр утгыг бодоогүй бол CI мэдэх аргагүй. Мөн дизайн (хоёр төрлийн exception), PR-ын тайлбар зэрэг утга учрын асуудлыг зөвхөн хүн (эсвэл AI) уншиж дүгнэнэ. Харин CI нь хүний алгасдаг механик зүйлсийг алдаагүй барьсан: `Percent_Of` нэршил, `{}`-гүй if, операторын зай, тестгүй 3 мөрийг (хамралт 0.75) — эдгээрийг review-д нүдээр олох нь уйтгартай бөгөөд амархан алгасагдана. AI review 11 олдвороос 5 нь худал дохио (~45%) байсан — бүгд кодоос биш results/ доторх лабын нотолгоо файлуудаас гарсан тул AI-ийн олдворыг хүн шүүх шаардлагатайг харуулсан. "Жижиг PR, түргэн эргэлт" зарчим батлагдсан: PR #2-ын commit бүр нэг л хаалгыг засаж байсан тул Checks-ийн улаан → улаан → ногоон түүхээс алдаа бүрийг шууд тодорхойлж чадсан. Энэ процессыг (хамгаалагдсан main, PR, CI-ийн гурван хаалга, checklist review) курсын төсөлдөө хэрэглэнэ — ялангуяа багаар ажиллахад main-ийг шууд эвдэх боломжийг хаадаг нь чухал.

## AI ашиглалт

- **ChatGPT**: PR #1-ийн diff-ийн review (`review-ai.md`), олдвор бүрийг хүлээн зөвшөөрөх/няцаах шийдвэрийг PR дээр inline сэтгэгдлээр баримтжуулсан.
- **Claude (Anthropic)**: Лаб 16-тай нэг шөнө хийсэн тул алхам алхмаар командын заавар; ruleset үүсгэх `gh api` команд; PR #1-ийн код ба тест, PR тайлбар, overflow-ийн засвар; self-review сэтгэгдэл ба хариуны ноорог; PR #2-ын алхмууд; энэ README-ийн ноорог.
- Бүх командыг өөрийн машин дээр ажиллуулж, гаралтыг `results/`-д `tee`-ээр хадгалсан; README-ийн лог мөр бүр тэдгээр файлаас.
