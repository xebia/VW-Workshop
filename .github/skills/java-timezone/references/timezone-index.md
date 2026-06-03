# Java Timezone Reference Index

## IANA Timezone IDs

Java's `java.time` package uses IANA timezone IDs natively on all platforms. No Windows ID translation is needed.

Verify availability on the current JVM:

```java
ZoneId.getAvailableZoneIds(); // set of all supported IANA IDs
ZoneId zone = ZoneId.of("Asia/Colombo");
```

---

### Asia And Pacific

| Location | IANA ID | UTC Offset | DST? |
| --- | --- | --- | --- |
| Sri Lanka | Asia/Colombo | +05:30 | No |
| India | Asia/Kolkata | +05:30 | No |
| Pakistan | Asia/Karachi | +05:00 | No |
| Bangladesh | Asia/Dhaka | +06:00 | No |
| Nepal | Asia/Kathmandu | +05:45 | No |
| Thailand / SE Asia | Asia/Bangkok | +07:00 | No |
| Singapore | Asia/Singapore | +08:00 | No |
| China | Asia/Shanghai | +08:00 | No |
| Japan | Asia/Tokyo | +09:00 | No |
| South Korea | Asia/Seoul | +09:00 | No |
| Australia (Sydney) | Australia/Sydney | +10:00/+11:00 | Yes |
| New Zealand (Auckland) | Pacific/Auckland | +12:00/+13:00 | Yes |
| UAE (Dubai) | Asia/Dubai | +04:00 | No |
| Saudi Arabia (Riyadh) | Asia/Riyadh | +03:00 | No |
| Israel (Jerusalem) | Asia/Jerusalem | +02:00/+03:00 | Yes |
| Turkey (Istanbul) | Europe/Istanbul | +03:00 | No |

### Europe

| Location | IANA ID | UTC Offset | DST? |
| --- | --- | --- | --- |
| UTC | Etc/UTC | +00:00 | No |
| United Kingdom (London) | Europe/London | +00:00/+01:00 | Yes |
| Germany (Berlin) | Europe/Berlin | +01:00/+02:00 | Yes |
| Hungary (Budapest) | Europe/Budapest | +01:00/+02:00 | Yes |
| France (Paris) | Europe/Paris | +01:00/+02:00 | Yes |
| Romania (Bucharest) | Europe/Bucharest | +02:00/+03:00 | Yes |
| Russia (Moscow) | Europe/Moscow | +03:00 | No |
| Netherlands (Amsterdam) | Europe/Amsterdam | +01:00/+02:00 | Yes |
| Poland (Warsaw) | Europe/Warsaw | +01:00/+02:00 | Yes |
| Spain (Madrid) | Europe/Madrid | +01:00/+02:00 | Yes |

### Americas

| Location | IANA ID | UTC Offset | DST? |
| --- | --- | --- | --- |
| US Eastern (New York) | America/New_York | -05:00/-04:00 | Yes |
| US Central (Chicago) | America/Chicago | -06:00/-05:00 | Yes |
| US Mountain (Denver) | America/Denver | -07:00/-06:00 | Yes |
| US Pacific (Los Angeles) | America/Los_Angeles | -08:00/-07:00 | Yes |
| US Alaska (Anchorage) | America/Anchorage | -09:00/-08:00 | Yes |
| US Hawaii (Honolulu) | Pacific/Honolulu | -10:00 | No |
| Canada (Regina, no DST) | America/Regina | -06:00 | No |
| Brazil (São Paulo) | America/Sao_Paulo | -03:00/-02:00 | Yes |

### Africa

| Location | IANA ID | UTC Offset | DST? |
| --- | --- | --- | --- |
| South Africa (Johannesburg) | Africa/Johannesburg | +02:00 | No |
| Egypt (Cairo) | Africa/Cairo | +02:00 | No |
| Kenya (Nairobi) | Africa/Nairobi | +03:00 | No |
| Nigeria (Lagos) | Africa/Lagos | +01:00 | No |
| Morocco (Casablanca) | Africa/Casablanca | +00:00/+01:00 | Yes |

---

## Programmatic Discovery

```java
// List all available IANA IDs on the current JVM
ZoneId.getAvailableZoneIds()
    .stream()
    .sorted()
    .forEach(System.out::println);

// Get the JVM default timezone (do not rely on this — always specify explicitly)
ZoneId defaultZone = ZoneId.systemDefault();

// Get current offset for a zone (accounts for DST)
ZoneId zone = ZoneId.of("America/New_York");
ZoneOffset currentOffset = zone.getRules().getOffset(Instant.now());
```

## Short Zone IDs (Avoid In Production)

Java supports a few short IDs like `"EST"`, `"CST"`, `"PST"` via `ZoneId.SHORT_IDS`, but these do **not** handle DST and are ambiguous. Always prefer full IANA IDs.

```java
// Avoid — no DST, ambiguous
ZoneId bad = ZoneId.of("EST");

// Prefer — full IANA ID with correct DST rules
ZoneId good = ZoneId.of("America/New_York");
```
