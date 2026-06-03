# Java Timezone Code Patterns

## Pattern 1: ZoneId and ZonedDateTime

Use this for timezone-aware date/time operations. `java.time` uses IANA IDs natively on all platforms.

```java
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

ZoneId colomboZone = ZoneId.of("Asia/Colombo");
ZonedDateTime now = ZonedDateTime.now(colomboZone);

// Convert to another timezone
ZoneId tokyoZone = ZoneId.of("Asia/Tokyo");
ZonedDateTime tokyoTime = now.withZoneSameInstant(tokyoZone);

// Format
String formatted = now.format(DateTimeFormatter.ISO_OFFSET_DATE_TIME);
```

## Pattern 2: Instant and ZoneId for UTC-First Arithmetic

Recommended for server-side code that works primarily in UTC and converts only for display.

```java
import java.time.Instant;
import java.time.ZoneId;
import java.time.ZonedDateTime;

Instant utcNow = Instant.now();
ZoneId zone = ZoneId.of("Asia/Colombo");

// UTC → local
ZonedDateTime local = utcNow.atZone(zone);

// Local → UTC
Instant backToUtc = local.toInstant();

// Timezone-to-timezone
ZoneId tokyoZone = ZoneId.of("Asia/Tokyo");
ZonedDateTime tokyoTime = utcNow.atZone(tokyoZone);
```

## Pattern 3: OffsetDateTime for APIs and Data Transfer

Prefer `OffsetDateTime` for values crossing service or process boundaries — it carries the offset and is unambiguous.

```java
import java.time.OffsetDateTime;
import java.time.ZoneOffset;
import java.time.ZoneId;

OffsetDateTime utcNow = OffsetDateTime.now(ZoneOffset.UTC);

// Convert to offset-aware local time
ZoneId zone = ZoneId.of("Asia/Colombo");
OffsetDateTime colomboTime = utcNow.atZoneSameInstant(zone).toOffsetDateTime();

// Serialise to ISO-8601 (Jackson serialises this automatically)
String iso = colomboTime.toString(); // e.g. 2024-06-15T19:30:00+05:30
```

For Jackson JSON serialisation, register `JavaTimeModule` in Spring Boot:

```java
// application.properties
spring.jackson.serialization.write-dates-as-timestamps=false
```

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.fasterxml.jackson.datatype</groupId>
    <artifactId>jackson-datatype-jsr310</artifactId>
</dependency>
```

## Pattern 4: Spring / Hibernate Persistence

Store UTC, convert at the edges.

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import java.time.Instant;
import java.time.ZoneId;
import java.time.ZonedDateTime;

@Entity
public class Transaction {

    @Column(nullable = false)
    private Instant createdAtUtc = Instant.now(); // always store UTC

    // Convert to user's local time for display
    public ZonedDateTime getCreatedAt(ZoneId userZone) {
        return createdAtUtc.atZone(userZone);
    }
}
```

Configure Hibernate to interpret `Instant` columns as UTC:

```properties
# application.properties
spring.jpa.properties.hibernate.jdbc.time_zone=UTC
```

## Pattern 5: Scheduling and Recurring Jobs

Translate a user-facing local time to UTC before scheduling. Use `ZoneId` with Quartz or Spring's `@Scheduled`.

```java
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.Instant;

ZoneId zone = ZoneId.of("Asia/Colombo");
LocalDateTime scheduledLocal = LocalDateTime.of(2024, 12, 1, 9, 0, 0);
ZonedDateTime scheduledZoned = scheduledLocal.atZone(zone);
Instant scheduledUtc = scheduledZoned.toInstant();
```

With Quartz:

```java
import org.quartz.CronScheduleBuilder;
import org.quartz.TriggerBuilder;
import java.util.TimeZone;

Trigger trigger = TriggerBuilder.newTrigger()
    .withSchedule(
        CronScheduleBuilder.cronSchedule("0 0 9 * * ?")
            .inTimeZone(TimeZone.getTimeZone("Asia/Colombo"))
    )
    .build();
```

With Spring `@Scheduled` (zone attribute available in Spring 4.3+):

```java
@Scheduled(cron = "0 0 9 * * *", zone = "Asia/Colombo")
public void morningJob() {
    // runs at 09:00 Colombo time
}
```

## Pattern 6: Ambiguous and Invalid DST Times

Check for repeated or skipped local timestamps when the timezone observes DST.

```java
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.zone.ZoneRules;

ZoneId zone = ZoneId.of("America/New_York");
LocalDateTime local = LocalDateTime.of(2024, 11, 3, 1, 30, 0);
ZoneRules rules = zone.getRules();

if (rules.isValidOffset(local, rules.getOffset(local.atOffset(java.time.ZoneOffset.ofHours(-5))))) {
    // unambiguous
}

if (rules.getTransition(local) != null && rules.getTransition(local).isGap()) {
    // local time is invalid (skipped during spring-forward) — advance by 1 hour
    local = local.plusHours(1);
}

// Strict resolution — throws DateTimeException if ambiguous or invalid
try {
    ZonedDateTime strict = ZonedDateTime.of(local, zone); // resolves using pre-transition offset
} catch (java.time.DateTimeException e) {
    // handle ambiguous or invalid time
}

// Explicit resolution for overlap (fall-back): choose earlier or later offset
ZonedDateTime earlier = local.atZone(zone).withEarlierOffsetAtOverlap();
ZonedDateTime later   = local.atZone(zone).withLaterOffsetAtOverlap();
```

## Common Mistakes

| Wrong | Better |
| --- | --- |
| `LocalDateTime.now()` stored in the database | `Instant.now()` (UTC) |
| `new Date()` / `Calendar.getInstance()` | `Instant.now()` / `ZonedDateTime.now(zone)` |
| `ZoneOffset.of("+05:30")` hardcoded | `ZoneId.of("Asia/Colombo")` with DST awareness |
| Comparing `ZonedDateTime` with `.equals()` across zones | Convert both to `Instant` then compare |
| `LocalDateTime` for cross-zone work | `ZonedDateTime` or `OffsetDateTime` |
| Relying on `TimeZone.getDefault()` | Always specify zone explicitly |

## Decision Guide

- Use `ZonedDateTime` for timezone-aware local time operations and human-facing date/time values.
- Use `Instant` for timestamping events, logging, and all server-side UTC work.
- Use `OffsetDateTime` for APIs, JSON payloads, and serialised timestamps.
- Use Quartz or Spring `@Scheduled(zone=...)` for recurring jobs that must fire at a specific local time.
- Avoid `LocalDateTime` for anything that crosses timezone boundaries.
