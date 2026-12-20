# AI review — PR #1 (feat: multiply and divide with tests)

- AI: ChatGPT (GPT-5, Free), шинэ чат, 2026-12-20
- Оролт: `gh pr diff 1`-ийн бүтэн diff + "review-checklist-ийн 6 чиглэлээр review хий. Олдвор бүрд: файл:мөр, чиглэл, асуудал, санал. Хүснэгтээр."

## Шийдвэр (олдвор бүрээр)

| № | AI-ийн олдвор | Шийдвэр | Үндэслэл |
|---|---|---|---|
| 1 | `multiply` int overflow (Calculator.java:22) | **Хүлээн авсан, зассан** | `Integer.MAX_VALUE * 2` чимээгүй сөрөг тоо болдог. `Math.multiplyExact` → `ArithmeticException`. Тест `multiplyOverflowThrows` |
| 2 | `Integer.MIN_VALUE / -1` overflow (:32) | **Хүлээн авсан, зассан** | Java-д MIN_VALUE буцаадаг — буруу үр дүн. `ArithmeticException` шиднэ. Тест `divideNegativeDivisorAndOverflow` |
| 3 | overflow-ийн тест алга | **Хүлээн авсан** | №1-ийн тест |
| 4 | сөрөг хуваагч, MIN/-1 тест алга | **Хүлээн авсан** | `divide(7, -2) == -3` ба MIN/-1 нэмсэн |
| 5 | multiply-ийн Javadoc товч | **Хүлээн авсан** | `@throws ArithmeticException` нэмсэн |
| 6 | results/-д локал зам `/home/batdorj/...` | **Няцаасан (худал дохио)** | Лаб нотолгоог текст логоор хадгалахыг шаарддаг; хэрэглэгчийн нэр нууц мэдээлэл биш |
| 7 | results/ruleset.json хадгалсан | **Няцаасан (худал дохио)** | Branch protection-ий нотолгоо; нийтийн тохиргоо, нууц агуулаагүй |
| 8 | Алдааны бодлого уялдаагүй | **Хэсэгчлэн** | 0-д хуваахад `IllegalArgumentException` нь starter-ийн TODO-гийн шаардлага тул хэвээр; int overflow-д `ArithmeticException` (Java-гийн `Math.*Exact`-тэй нийцтэй) |
| 9 | Шууд push татгалзсан — "засах шаардлагатай" | **Няцаасан (худал дохио)** | Энэ бол ЗОРИУД хийсэн шалгалтын нотолгоо (Хэсэг 1) |
| 10 | "build" check хүлээгдэж байсан | **Няцаасан (худал дохио)** | PR дээр `ci / build` ногоон; лог нь main руу шууд push хийх оролдлогынх |
| 11 | Хамралтын хувийг PR-д хавсаргах | **Няцаасан** | JaCoCo хаалга (≥80%) CI-д автоматаар шалгадаг, `All coverage checks have been met` логт бий |

**Дүн:** 11 олдвороос 5 хүлээн авсан, 1 хэсэгчлэн, 5 худал дохио (≈45%) — Лекц 15-ын ~25%-аас өндөр. Худал дохионууд бүгд кодоос биш, results/ доторх лаб-ын нотолгоо файлуудаас гарсан (AI контекстийг мэдээгүй).

## AI-ийн ТҮҮХИЙ гаралт


PR Review – 6 чиглэл
Ерөнхий үнэлгээ: PR-ийн үндсэн хэрэгжүүлэлт зөв харагдаж байна. multiply() болон divide() функцуудыг нэмсэн, тестүүд амжилттай ажилласан (10 tests, 0 failures). Гэхдээ CI-ийн статус шалгалт, хилийн тохиолдлууд болон repository-ийн процессын хувьд анхаарах асуудлууд байна.

1. Review checklist-ийн олдворууд
№	Файл:мөр	Чиглэл	Асуудал	Санал
1	src/main/java/mn/edu/must/sqat/Calculator.java:22	Зөв байдал	multiply() нь int үржүүлэлт ашиглаж байгаа тул үр дүн Integer.MAX_VALUE-ээс хэтэрвэл overflow үүснэ.	Overflow-ийн зан төлөвийг тодорхойлох. Шаардлагатай бол Math.multiplyExact(a, b) ашиглаж ArithmeticException шиддэг болгох.
2	src/main/java/mn/edu/must/sqat/Calculator.java:32	Зөв байдал	Integer.MIN_VALUE / -1 үйлдэл Java-д overflow үүсгэж, Integer.MIN_VALUE буцаадаг.	Энэ хилийн тохиолдлыг шаардлагад нийцүүлэн тодорхойлж, шаардлагатай бол тусгайлан шалгах.
3	src/test/java/mn/edu/must/sqat/CalculatorTest.java:40-45	Тестүүд	multiply()-ийн эерэг, сөрөг, 0 тохиолдлыг шалгасан боловч integer overflow-ийн тест байхгүй.	Integer.MAX_VALUE болон үржвэрийн overflow нөхцөлийг шалгах тест нэмэх.
4	src/test/java/mn/edu/must/sqat/CalculatorTest.java:57-60	Тестүүд	Хуваалтын тестүүдэд сөрөг хуваагчтай болон Integer.MIN_VALUE / -1 тохиолдлууд дутуу байна.	Эдгээр хилийн тохиолдлыг тусгасан тест нэмэх.
5	src/main/java/mn/edu/must/sqat/Calculator.java:21-23	Уншигдах байдал	multiply()-ийн JavaDoc маш товч бөгөөд overflow-ийн зан төлөвийг тайлбарлаагүй.	Методын оролт, гаралт болон overflow-ийн зан төлөвийг JavaDoc-д тодорхойлох.
6	results/mvn-verify-pr1.txt:10-12	Аюулгүй байдал	Build log-д локал хэрэглэгчийн нэр болон файлын системийн бүтэн зам ил байна (/home/batdorj/...).	CI log-д локал хэрэглэгчийн нэр, хувийн зам зэрэг мэдээллийг нийтлэхээс зайлсхийх.
7	results/ruleset.json:1	Аюулгүй байдал	Repository-ийн дүрмийн тохиргоо болон GitHub API endpoint-ийн мэдээллийг үр дүнгийн файлд хадгалсан байна.	Энэ мэдээллийг repository-д хадгалах шаардлагатай эсэхийг нягталж, шаардлагагүй бол хасах.
8	src/main/java/mn/edu/must/sqat/Calculator.java:26-29	Дизайн	divide() нь 0-д хуваах үед IllegalArgumentException шидэж байгаа нь зөв боловч exception handling-ийн бодлого бусад арифметик методтой уялдаагүй.	Calculator-ийн бүх методын алдааны боловсруулалтын бодлогыг нэг мөр болгох.
9	results/direct-push-rejected.txt:1-10	Процесс	main branch руу шууд push хийхэд repository-ийн дүрэм зөрчигдөж татгалзсан байна.	Өөр branch үүсгэж, Pull Request нээн өөрчлөлтийг нэгтгэх.
10	results/direct-push-rejected.txt:4-6	Процесс	build нэртэй required status check амжилттай биелсэн байх шаардлагатай боловч шууд push хийх үед уг шалгалт хүлээгдэж байсан.	GitHub Actions workflow-д build нэртэй job тохируулж, PR дээр амжилттай ажиллаж байгааг баталгаажуулах.
11	results/mvn-verify-pr1.txt:33-45	Тестүүд	10 тест амжилттай болсон ч тестийн хамрах хүрээний бодит хувь diff-д харагдахгүй байна.	JaCoCo coverage report-ийн хувь болон method/branch coverage мэдээллийг PR-д хавсаргах.
2. Зургаан чиглэлийн ерөнхий үнэлгээ
Чиглэл	Үнэлгээ	Тайлбар
Зөв байдал	⚠️ Сайжруулах	Үндсэн функцууд зөв. Integer overflow-ийн зан төлөвийг тодорхой болгох шаардлагатай.
Тестүүд	⚠️ Сайжруулах	Үндсэн болон сөрөг тохиолдлуудыг шалгасан. Хилийн тохиолдлууд дутуу.
Уншигдах байдал	✅ Сайн	Нэршил ойлгомжтой, JavaDoc ашигласан.
Аюулгүй байдал	⚠️ Сайжруулах	Build log дахь локал зам, хэрэглэгчийн мэдээллийг анхаарах хэрэгтэй.
Дизайн	✅ Сайн	Calculator-ийн энгийн бүтэц, методын хариуцлага ойлгомжтой.
Процесс	❌ Засах шаардлагатай	Шууд push хориглогдсон. PR болон required build status check шаардлагатай.
3. PR-ийн эерэг талууд
multiply() болон divide() функцуудыг зөв бүтэцтэй нэмсэн.
0-д хуваах үед шаардлагад заасан IllegalArgumentException шиддэг.
Java integer division-ийн 0 руу таслах зан төлөвийг JavaDoc-д тайлбарласан.
JUnit 5-ийн assertThrows() ашиглан exception шалгасан.
Checkstyle шалгалтаар 0 зөрчил илэрсэн.
Maven Verify амжилттай дууссан (BUILD SUCCESS).
JaCoCo coverage check амжилттай болсон.
4. Эцсийн шийдвэр
Шалгуур	Төлөв
Үндсэн функцийн хэрэгжүүлэлт	PASS
Checkstyle	PASS
Unit tests	PASS
JaCoCo coverage check	PASS
GitHub required status check	Нэмэлт баталгаажуулалт шаардлагатай
Pull Request процесс	Шаардлагатай
Санал болгож буй шийдвэр: Request Changes

Гол шалтгаан:

Integer overflow-ийн зан төлөвийг тодорхой болгох.
Хилийн тохиолдлын тестүүдийг нэмэх.
GitHub Actions-ийн build required status check-ийг баталгаажуулах.
Өөрчлөлтийг Pull Request-ээр оруулах.
Дүгнэлт: PR-ийн үндсэн кодын чанар сайн. Гэхдээ зөвхөн BUILD SUCCESS болсон гэдгээр GitHub-ийн required status check биелсэн гэж үзэх боломжгүй. Локал Maven Verify болон GitHub Actions-ийн PR шалгалт нь тусдаа зүйл юм.