---
name: java-timezone
description: 'Java timezone handling guidance for Java applications. Use when working with ZoneId, ZonedDateTime, OffsetDateTime, Instant, UTC conversion, daylight saving time, scheduling across timezones, IANA timezone IDs, or when a Java user needs the timezone for a city, address, region, or country and copy-paste-ready Java code.'
---

# Java Timezone

Resolve timezone questions for Java code with production-safe guidance and copy-paste-ready snippets.

## Start With The Right Path

Identify the request type first:

- Address or location lookup
- Timezone ID lookup
- UTC/local conversion
- Scheduling or DST handling
- API or persistence design
- Spring / Hibernate persistence

If the scenario is a simple conversion, use `java.time.ZoneId` and `ZonedDateTime` directly — no third-party library is needed. If the scenario involves recurring schedules, complex DST arithmetic, or calendar calculations, use the `ThreeTen-Extra` library or Quartz scheduler timezone support.

## Resolve Addresses And Locations

If the user provides an address, city, region, country, or document containing place names:

1. Extract each location from the input.
2. Read `references/timezone-index.md` for common IANA timezone IDs.
3. If the exact location is not listed, infer the correct IANA zone from geography.
4. Return the IANA ID and a ready-to-use Java example.

For each resolved location, provide:

```text
Location: <resolved place>
IANA ID: <iana id>
UTC offset: <standard offset and DST offset when relevant>
DST: <yes/no>
```

Then include a ready-to-use snippet like:

```java
ZoneId zone = ZoneId.of("Asia/Colombo");
ZonedDateTime local = ZonedDateTime.now(zone);
```

If multiple locations are present, include one block per location and then a combined multi-timezone snippet.

If a location is ambiguous, list the possible timezone matches and ask the user to choose.

## Look Up Timezone IDs

Use `references/timezone-index.md` for IANA timezone IDs.

Java's `java.time` package uses IANA timezone IDs natively — no Windows ID translation layer is needed.

Always verify availability on the target JVM:

```java
ZoneId.getAvailableZoneIds(); // returns all supported IANA IDs on the current JVM
```

## Generate Code

Use `references/code-patterns.md` and pick the smallest pattern that fits:

- Pattern 1: `ZoneId` + `ZonedDateTime` for basic timezone-aware date/time
- Pattern 2: `Instant` + `ZoneId` for UTC-first arithmetic and conversions
- Pattern 3: `OffsetDateTime` for APIs and data transfer
- Pattern 4: Spring / Hibernate persistence — store UTC, convert at the edges
- Pattern 5: Scheduling and recurring jobs with `ZoneId`
- Pattern 6: Ambiguous and invalid DST timestamps

Always include package guidance when recommending third-party libraries.

## Warn About Common Pitfalls

Mention the relevant warning when applicable:

- `LocalDateTime` has no timezone information — never use it for cross-timezone work.
- Avoid `Date`, `Calendar`, and `SimpleDateFormat` — they are legacy and error-prone; use `java.time` instead.
- Avoid storing `LocalDateTime.now()` in databases; store `Instant` or `OffsetDateTime` in UTC instead.
- DST transitions can skip or repeat local times — always use `ZonedDateTime.ofStrict()` or handle `DateTimeException` when converting ambiguous local times.
- Comparing `ZonedDateTime` values from different zones using `.equals()` compares zone and offset too — use `.isEqual()` or convert both to `Instant` first.
- JVM timezone (`TimeZone.getDefault()`) can differ from the OS timezone — always specify a zone explicitly rather than relying on the default.

## Response Shape

For address and location requests:

1. Return the resolved timezone block for each location.
2. State the recommended implementation in one sentence.
3. Include a copy-paste-ready Java snippet.

For code and architecture requests:

1. State the recommended approach in one sentence.
2. Provide the IANA timezone ID if relevant.
3. Include the minimal working code snippet.
4. Mention the package or dependency requirement if needed.
5. Add one pitfall warning if it matters.

Keep responses concise and code-first.

## References

- `references/timezone-index.md`: common IANA timezone IDs grouped by region
- `references/code-patterns.md`: ready-to-use Java timezone patterns
