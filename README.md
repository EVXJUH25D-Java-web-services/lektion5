---
author: Lektion 5 - Mer om webbsäkerhet & handledning
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 5

God dag!

## Agenda

1. Frågor och repetition
2. Repetition webbsäkerhet
3. Kahoot quiz
4. Introduktion till testning
5. Eget arbete med handledning

---

# Repetition: Webbsäkerhet

Sammanfattning av förra lektionens koncept

---

## Attackytan — en snabb påminnelse

```
┌──────────┐     HTTP     ┌──────────┐       ┌──────┐
│  Klient  │ ◄──────────► │  Server  │ ◄───► │  DB  │
│ (Browser)│              │ (Spring) │       │      │
└──────────┘              └──────────┘       └──────┘
     ▲                         ▲                 ▲
   XSS, CSRF            Broken Access      SQL Injection
```

Varje lager har sina egna risker — och vi behöver skydd i **alla** lager.

---

## Injection-attacker: grundprincipen

Alla injection-attacker bygger på samma problem:

> **Data och kod blandas i samma kanal.**

- **SQL Injection** — angriparen ändrar SQL-frågans betydelse
- **XSS** — angriparen injicerar JavaScript som körs i andra användares webbläsare

---

## SQL Injection — sammanfattning

**Problemet:** Strängkonkatenering i SQL-frågor

```java
// FARLIGT
"SELECT * FROM users WHERE name = '" + name + "'"
```

**Lösningen:** Prepared statements (separera kod från data)

```java
// SÄKERT — JPA och parameteriserade queries
Optional<User> findByUsername(String username);

@Query("SELECT u FROM User u WHERE u.email = :email")
Optional<User> findByEmail(@Param("email") String email);
```

**Tumregel:** Bygg aldrig SQL med `+`

---

## XSS — sammanfattning

| Typ | Kort beskrivning |
|-----|------------------|
| Reflected | Skadlig kod i URL → reflekteras i svaret |
| Stored | Skadlig kod sparas i DB → drabbar alla besökare |
| DOM-based | JavaScript manipulerar DOM direkt |

**Skydd i flera lager:**

- Frontend: React escapar automatiskt (`{userInput}` är säkert, `innerHTML` är farligt)
- Server: Content Security Policy (`script-src 'self'`)
- Cookies: `HttpOnly` + `Secure`

---

## CSRF — sammanfattning

**Problemet:** Webbläsaren bifogar cookies automatiskt — evil.com kan utnyttja detta.

**Lösningen:** CSRF-token som bara vår sida känner till.

| Situation | CSRF-skydd? |
|-----------|-------------|
| Session-cookies för auth | **PÅ** (Spring Security default) |
| Bearer token (Authorization header) | Kan stängas av |

---

## CORS — sammanfattning

**Same-Origin Policy:** Webbläsaren blockerar requests mellan olika origins.

**Origin = protokoll + domän + port**

`localhost:3000` → `localhost:8080` = **olika origins** → blockeras

**CORS** låter servern godkänna specifika origins:

```java
registry.addMapping("/api/**")
    .allowedOrigins("https://app.se:3000")  // Specifik!
    .allowedMethods("GET", "POST", "PUT", "DELETE");
```

**Vanligt misstag:** `.allowedOrigins("*")` — öppnar för alla.

---

## Vanliga misstag i Spring Boot

| Misstag | Konsekvens | Lösning |
|---------|-----------|---------|
| IDOR — ingen ägarkontroll | Användare A ser B:s data | Verifiera ägarskap med `@AuthenticationPrincipal` |
| Mass Assignment | Angripare sätter `role: ADMIN` | Använd DTO:er för input |
| Exponera entities | Lösenordshash läcker | Använd DTO:er för output |
| Stack traces till klient | Avslöjar internals | Logga internt, generiskt svar ut |

**Gemensam lösning:** DTO:er in, DTO:er ut. Exponera aldrig entities direkt.

---

## Praktiskt skydd — verktygslådan

**Input-validering:**
```java
@NotBlank @Size(min = 3, max = 50) String username;
@NotBlank @Email String email;
```
Använd `@Valid` i controllern → automatisk 400 vid fel.

**Säkra headers** (Spring Security sätter automatiskt):
`X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security`, `Cache-Control`

**HTTPS** i produktion — alltid. TLS hanteras vanligtvis av reverse proxy (t.ex. Nginx).

**Dependency-scanning:** Dependabot, Snyk, OWASP Dependency-Check.

---

## Checklistan

- [ ] Spring Security aktiverat och konfigurerat
- [ ] CSRF-skydd på (om session-cookies)
- [ ] CORS med specifika origins
- [ ] Input validerad med `@Valid`
- [ ] DTO:er in och ut
- [ ] Generiska felmeddelanden till klient
- [ ] HttpOnly + Secure på cookies
- [ ] HTTPS i produktion
- [ ] Dependencies scannade

---

## Fyra principer att ta med sig

**Defense in Depth**
Förlita dig aldrig på ett enda skyddslager.

**Principle of Least Privilege**
Ge minsta möjliga behörighet.

**Never Trust User Input**
Validera och sanera allt.

**Fail Securely**
Vid fel: neka access, logga, ge ett generiskt svar.

---

# Introduktion till Testning

Varför, vad och hur — med Java och JUnit

---

## Varför testar vi?

- Vi vill veta att koden **fungerar som tänkt**
- Vi vill kunna **ändra kod** utan att vara rädda för att något går sönder
- Vi vill **hitta buggar tidigt** — innan de når produktion
- Tester fungerar som **levande dokumentation** av vad koden ska göra

---

## Vad är ett enhetstest?

Ett enhetstest (unit test) testar en **liten, isolerad del** av koden — vanligtvis en enskild metod.

Vi frågar: "Givet den här inputen, får jag rätt output?"

```
Input  →  [Metod]  →  Output
  3           ×2          6     ✓ Förväntat!
```

Inga databaser. Inga HTTP-anrop. Bara ren logik.

---

## JUnit 5 — vårt testramverk

JUnit är standardramverket för testning i Java.

Om ni använder Spring Boot ingår JUnit redan via `spring-boot-starter-test`.

Annars lägg till i `build.gradle.kts`:

```kotlin
dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.11.0")
}
```

---

## Var lägger vi testerna?

```
src/
├── main/java/se/example/
│   └── Calculator.java        ← Produktionskod
└── test/java/se/example/
    └── CalculatorTest.java    ← Testkod
```

Samma paketstruktur, men under `src/test/java`.

Testklassens namn = klassens namn + `Test`.

---

## Vårt första test

Klassen vi vill testa:

```java
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int divide(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException(
                "Kan inte dividera med noll");
        }
        return a / b;
    }
}
```

---

## Vårt första test (testklass)

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    private final Calculator calculator = new Calculator();

    @Test
    void addShouldReturnSumOfTwoNumbers() {
        int result = calculator.add(2, 3);

        assertEquals(5, result);
    }
}
```

`@Test` markerar metoden som ett test. `assertEquals` verifierar resultatet.

---

## Arrange — Act — Assert

Varje test följer samma mönster:

```java
@Test
void divideShouldReturnQuotient() {
    // Arrange — förbered
    Calculator calculator = new Calculator();

    // Act — utför
    int result = calculator.divide(10, 2);

    // Assert — verifiera
    assertEquals(5, result);
}
```

**Arrange:** Skapa objekt, sätt upp data.
**Act:** Anropa metoden vi testar.
**Assert:** Kontrollera att resultatet är korrekt.

---

## Vanliga assertions

```java
// Lika?
assertEquals(5, result);
assertEquals("hello", text);

// Sant eller falskt?
assertTrue(list.isEmpty());
assertFalse(user.isAdmin());

// Null?
assertNull(result);
assertNotNull(user);

// Kastas ett undantag?
assertThrows(IllegalArgumentException.class, () -> {
    calculator.divide(10, 0);
});
```

---

## Testa undantag

Vi vill verifiera att vår kod kastar rätt undantag:

```java
@Test
void divideShouldThrowWhenDividingByZero() {
    IllegalArgumentException exception = assertThrows(
        IllegalArgumentException.class,
        () -> calculator.divide(10, 0)
    );

    assertEquals("Kan inte dividera med noll",
        exception.getMessage());
}
```

`assertThrows` fångar undantaget och returnerar det — så vi kan inspektera meddelandet.

---

## Flera tester i samma klass

```java
class CalculatorTest {

    private final Calculator calculator = new Calculator();

    @Test
    void addShouldReturnSum() {
        assertEquals(5, calculator.add(2, 3));
    }

    @Test
    void addShouldHandleNegativeNumbers() {
        assertEquals(-1, calculator.add(2, -3));
    }

    @Test
    void addShouldReturnZeroWhenBothAreZero() {
        assertEquals(0, calculator.add(0, 0));
    }
}
```

Testa **gränsfall** och **olika scenarion** — inte bara "happy path".

---

## Namngivning av tester

Testnamnet ska beskriva **vad som testas** och **vad vi förväntar oss**:

| Bra | Dåligt |
|-----|--------|
| `addShouldReturnSumOfTwoNumbers` | `test1` |
| `divideShouldThrowWhenDividingByZero` | `testDivide` |
| `isAdultShouldReturnFalseWhenAgeIsBelow18` | `checkAge` |

Mönster: **metodShould[Förväntat]When[Villkor]**

Någon som läser testnamnet ska förstå vad som testas utan att läsa koden.

---

## @BeforeEach — gemensam setup

Om flera tester behöver samma förberedelser:

```java
class CalculatorTest {

    private Calculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new Calculator();
    }

    @Test
    void addShouldReturnSum() {
        assertEquals(5, calculator.add(2, 3));
    }

    @Test
    void divideShouldReturnQuotient() {
        assertEquals(5, calculator.divide(10, 2));
    }
}
```

`@BeforeEach` körs **före varje** test — varje test får en fräsch instans.

---

## Ett mer realistiskt exempel

```java
public class StringUtils {

    public String reverse(String input) {
        if (input == null) {
            throw new IllegalArgumentException(
                "Input får inte vara null");
        }
        return new StringBuilder(input).reverse().toString();
    }

    public boolean isPalindrome(String input) {
        String reversed = reverse(input);
        return input.equalsIgnoreCase(reversed);
    }
}
```

---

## Tester för StringUtils

```java
class StringUtilsTest {

    private final StringUtils stringUtils = new StringUtils();

    @Test
    void reverseShouldReverseString() {
        assertEquals("dcba", stringUtils.reverse("abcd"));
    }

    @Test
    void reverseShouldThrowOnNull() {
        assertThrows(IllegalArgumentException.class,
            () -> stringUtils.reverse(null));
    }

    @Test
    void isPalindromeShouldReturnTrueForPalindrome() {
        assertTrue(stringUtils.isPalindrome("racecar"));
    }

    @Test
    void isPalindromeShouldBeCaseInsensitive() {
        assertTrue(stringUtils.isPalindrome("Racecar"));
    }
}
```

---

## Köra testerna

**I IntelliJ:** Högerklicka på testklassen → Run

**Med Gradle:**

```bash
./gradlew test
```

```
BUILD SUCCESSFUL
4 tests completed, 0 failed
```

Grönt = alla tester passerar. Rött = något gick fel.

---

## Vad gör ett bra test?

| Egenskap | Innebär |
|----------|---------|
| **Snabbt** | Inga databaser, inga nätverksanrop |
| **Isolerat** | Testar en sak, påverkas inte av andra tester |
| **Repeterbart** | Samma resultat varje gång |
| **Tydligt** | Testnamnet förklarar vad och varför |
| **Automatiskt** | Kräver ingen manuell insats |

Akronym: **FIRST** (Fast, Isolated, Repeatable, Self-validating, Timely)

---

## Vanliga nybörjarmisstag

**Testa inte bara happy path** — testa även null, tomma strängar, negativa tal, gränsfall.

**Ett test = en sak** — om ett test har tio assertions testar det förmodligen för mycket.

**Tester ska vara oberoende** — test A ska aldrig bero på att test B körts först.

**Undvik logik i tester** — inga if-satser eller loopar. Testet ska vara rakt och enkelt.

---

## Sammanfattning

- Enhetstester testar **isolerade metoder** — ingen databas, inga beroenden
- JUnit 5 ger oss `@Test`, `assertEquals`, `assertThrows` m.fl.
- Följ **Arrange → Act → Assert**
- Ge tester **beskrivande namn**
- Testa **gränsfall**, inte bara happy path
- `@BeforeEach` för gemensam setup
