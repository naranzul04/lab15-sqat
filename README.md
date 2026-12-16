# Лаб 15 — Git workflow, PR review, CI

**Овог нэр:** А. Наранзул  
**Оюутны код:** B222270823  
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)  
**GitHub:** https://github.com/naranzul04/lab15-sqat  
**Хувилбар:** ганцаараа (хамтрагчгүй, required approvals = 0)

## Орчин

Локал `mvn verify`-г `L:` дискнээс ажиллуулсан. Төслийн зам кирилл үсэгтэй тул JaCoCo агент `jacoco.exec` нээж чаддаггүй. `subst L:` нь ASCII зам өгнө. GitHub Actions Ubuntu дээр шууд ногоон.

```text
openjdk version "17.0.16" 2025-07-15
OpenJDK Runtime Environment Temurin-17.0.16+8 (build 17.0.16+8)
OpenJDK 64-Bit Server VM Temurin-17.0.16+8 (build 17.0.16+8, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\ProgramData\chocolatey\lib\maven\apache-maven-3.9.16
Java version: 17.0.16, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.16.8-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

CI-ийн гурван хаалга (`mvn -B verify`): Checkstyle `validate` үед, Surefire `test` үед, JaCoCo шугамын хамралт `verify` үед, доод хязгаар 0.80.

## Хэсэг 1 — хамгаалагдсан main

Ruleset `protect-main`, target `refs/heads/main`, enforcement Active, bypass хоосон.

- Pull request-ээр л merge хийнэ. Required approvals = 0 (ганцаараа; GitHub автор өөрийн PR-ыг approve хийдэггүй).
- Status check `build` заавал амжилттай.
- Branch шинэ байх ёстой (`strict_required_status_checks_policy`).
- Force push хаалттай (`non_fast_forward`).
- Branch устгахыг хориглоно (`deletion`).

`main` руу шууд push татгалзсан. `results/direct-push-rejected.txt`:

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/naranzul04/lab15-sqat.git'
```

## Хэсэг 2–3 — PR #1

https://github.com/naranzul04/lab15-sqat/pull/1

`multiply`, `divide` (0-д хуваахад `IllegalArgumentException`), тестүүд. CI ногоон. Squash merge.

Ганцаарчилсан review: checklist-ийн 6 чиглэл, 2 inline олдвор, хоёуланд нь хариулсан. Approve хийгээгүй.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
| --- | --- | --- |
| `divide(Integer.MIN_VALUE, -1)` exception шидэхгүй, `Integer.MIN_VALUE` буцаана. Тест байгаагүй | Зөв байдал, тест | Зассан. Тест `divideMinValueByNegativeOneOverflows` болон javadoc-ийн нэг өгүүлбэр нэмсэн |
| `multiply`-ийн `a`, `b` нэр утгаа хэлэхгүй. `add`/`subtract` ч ийм | Уншигдах байдал | Няцаасан. Нэг класс дотор хоёр нэршлийн хэв гаргахгүй. `add`/`subtract`-тай ижил `a`, `b` үлдсэн |

## Хэсэг 4 — PR #2

https://github.com/naranzul04/lab15-sqat/pull/2

Гурван commit. Checks дээр commit бүрээр үлдсэн. Squash merge.

1. `52412ea` feat: percent (deliberately bad) — улаан. [Job](https://github.com/naranzul04/lab15-sqat/actions/runs/49786308604/job/153382171090). `results/pr2-1-checkstyle.txt`:

```text
You have 6 Checkstyle violations.
Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
'if' construct must use '{}'s. [NeedBraces]
'*' is not followed by whitespace. [WhitespaceAround]
'*' is not preceded with whitespace. [WhitespaceAround]
'/' is not followed by whitespace. [WhitespaceAround]
'/' is not preceded with whitespace. [WhitespaceAround]
```

Энэ логт JaCoCo-ийн мөр байхгүй. Checkstyle `validate` үед унана. Maven lifecycle дээр `validate` нь `compile`, `test`, `verify`-ээс өмнө. `validate` амжилтгүй болвол build зогсоно. JaCoCo-ийн `check` нь `verify` дээр холбогдсон тул энэ удаад ажиллаагүй.

2. `34b1528` style: fix percentOf checkstyle, leave it untested — улаан. [Job](https://github.com/naranzul04/lab15-sqat/actions/runs/49787671807/job/153386844747). Checkstyle 0, тест 14 ногоон. `results/pr2-2-coverage.txt`:

```text
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
```

3. `ed8f08b` test: cover percentOf including zero denominator — ногоон. [Job](https://github.com/naranzul04/lab15-sqat/actions/runs/49788194736/job/153388656818). `percentOf` дээр 3 тест, `b == 0` салаа орсон. `results/pr2-3-green.txt`: Checkstyle 0, Tests run: 17, `All coverage checks have been met`, `BUILD SUCCESS`.

## Дүгнэлт

Review `Integer.MIN_VALUE / -1` overflow-ыг тестлээгүй байсныг олсон бөгөөд CI үүнийг алгассан, учир нь хэв маяг цэвэр, тест ногоон, хамралт 80%-аас дээш байсан. Review `a`, `b` нэршлийг асуусан тул `add`/`subtract`-тай нэг хэвээр нь үлдээсэн. CI хүний нүд тоолдоггүй зүйлийг барьсан: `Percent_Of`, хаалтгүй `if`, операторын зай, дараа нь хамралт 0.70. Эхний улаан логт JaCoCo гараагүй нь Checkstyle `validate` дээр унаж Maven `verify` хүртэл яваагүйгээс. Жижиг PR, түргэн эргэлт батлагдсан: PR #1 нэг функц ба нэг засварын commit, PR #2-ын commit бүр нэг хаалгыг харуулсан. Улаанаас ногоон хүртэлх түүх PR-ын Checks дээр commit бүрээр үлдсэн тул аль хаалга унасныг дараагийн push дээр шууд харсан. Курсын төслүүдэд `main`-ыг PR болон `build` check-ээр хамгаалж, тайлбарт юу, яагаад, хэрхэн тестэлснээ бичиж, ногоон CI-ийн дараа л merge хийнэ.

## Нэмэлт — AI review

PR #1-ийн diff-ийг checklist-ийн 6 чиглэлээр AI-аар уншуулахад 4 олдвор гарсан. Хүн болон AI хоёул `Integer.MIN_VALUE / -1` хилийг олсон тул тест нэмсэн, харин `a`, `b` нэршлийг зөвхөн хүн асуусан. AI-ийн 2 олдвор худал дохио байсан: `divide`-ыг `double` болгох, тестийн нэрийг snake_case болгох, хоёулаа даалгавартай зөрчилдөнө. 2/4 = 50% нь лекцын ~25%-иас өндөр. AI эхний шүүлтүүр болж нэг тестийг нэмүүлсэн бөгөөд эцсийн шийдвэрийг хүн гаргасан: overflow-ыг `BigInteger` болгоогүй, snake_case-ийг Checkstyle-аас болж авч үзээгүй. Дэлгэрэнгүй `review-ai.md`.
