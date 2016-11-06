# Java 8 features

## Date/Time API

~~~java
LocalDateTime now = LocalDateTime.now();
String specialDay = now.withDayOfMonth(15).atZone(ZoneId.of("Asia/Tehran")).plus(Duration.ofDays(5)).format(DateTimeFormatter.ISO_ZONED_DATE_TIME);
System.out.println(specialDay);

LocalDateTime aday =LocalDateTime.of(1978,05,05,0,0,0);
System.out.println(aday);
~~~



