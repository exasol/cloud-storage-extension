# Cloud Storage Extension 2.9.9, released 2026-??-??

Code name: Fixed vulnerabilities CVE-2026-132043, CVE-2026-95533

## Summary

This release fixes the following 2 vulnerabilities:

### CVE-2026-132043 (CWE-362) in dependency `org.eclipse:yasson:jar:3.0.4:test`
In Eclipse Yasson versions 3.0 to 3.0.5, a race condition (CWE-362) exists in the handling of @JsonbNumberFormat. Yasson creates one java.text.NumberFormat instance per annotated property and shares it across all threads that use the same Jsonb instance. NumberFormat is not thread-safe, and the deserializer called parse() on it without synchronization. When multiple threads deserialize concurrently, a thread can receive a numeric value that belongs to another thread's input, receive an incorrect value, or fail with an exception. A remote attacker who can send concurrent requests to an application that deserializes untrusted JSON this way may cause incorrect data to be processed or cause another user's value to be returned. Exploitation requires that the application use @JsonbNumberFormat with a shared Jsonb instance and that the attacker win a timing race. This issue is fixed in version 3.0.6 by synchronizing access to the shared NumberFormat instances.
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-132043?component-type=maven&component-name=org.eclipse%2Fyasson&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-132043
* https://gitlab.eclipse.org/security/vulnerability-reports/-/work_items/1356

### CVE-2026-95533 (CWE-674) in dependency `org.eclipse.jetty:jetty-util-ajax:jar:9.4.57.v20241219:compile`
In Eclipse Jetty, the JSON parsing utilities provided by artifact `jetty-util-ajax` are vulnerable to `StackOverflowError` for inputs that have a large recursive structure.
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-95533?component-type=maven&component-name=org.eclipse.jetty%2Fjetty-util-ajax&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-95533
* https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/95xxx/CVE-2026-95533.json
* https://osv-vulnerabilities.storage.googleapis.com/GIT/CVE-2026-95533.json

## Security

* #555: Fixed vulnerability CVE-2026-132043 in dependency `org.eclipse:yasson:jar:3.0.4:test`
* #556: Fixed vulnerability CVE-2026-95533 in dependency `org.eclipse.jetty:jetty-util-ajax:jar:9.4.57.v20241219:compile`

## Dependency Updates

### Compile Dependency Updates

* Updated `at.yawk.lz4:lz4-java:1.12.1` to `1.15.0`
* Updated `com.exasol:parquet-io-java:2.0.16` to `2.1.2`
* Updated `com.google.cloud.bigdataoss:gcs-connector:1.9.4-hadoop3` to `4.0.11`
* Updated `com.google.code.gson:gson:2.14.0` to `2.15.0`
* Updated `com.google.guava:guava:33.7.2-jre` to `33.8.0-jre`
* Updated `com.nimbusds:nimbus-jose-jwt:10.10` to `10.11`
* Updated `dnsjava:dnsjava:3.6.5` to `3.7.1`
* Updated `io.delta:delta-spark_2.13:3.3.2` to `4.4.1`
* Updated `io.grpc:grpc-netty:1.76.3` to `1.86.0`
* Updated `org.alluxio:alluxio-core-client-hdfs:300` to `313`
* Updated `org.apache.commons:commons-lang3:3.21.0` to `3.22.0`
* Updated `org.apache.hadoop:hadoop-aws:3.4.3` to `3.5.0`
* Updated `org.apache.hadoop:hadoop-azure-datalake:3.4.3` to `3.5.0`
* Updated `org.apache.hadoop:hadoop-azure:3.4.3` to `3.5.0`
* Updated `org.apache.hadoop:hadoop-common:3.4.3` to `3.5.0`
* Updated `org.apache.hadoop:hadoop-hdfs-client:3.4.3` to `3.5.0`
* Updated `org.apache.hadoop:hadoop-hdfs:3.4.3` to `3.5.0`
* Updated `org.apache.orc:orc-core:1.9.9` to `2.3.1`
* Updated `org.apache.parquet:parquet-column:1.18.1` to `1.18.2`
* Updated `org.apache.parquet:parquet-common:1.18.1` to `1.18.2`
* Updated `org.apache.spark:spark-sql_2.13:3.5.9` to `4.3.0`
* Updated `org.apache.zookeeper:zookeeper:3.9.6` to `3.10.0`
* Updated `org.scala-lang:scala-library:2.13.18` to `3.10.1`
* Updated `software.amazon.awssdk:s3-transfer-manager:2.57.2` to `2.59.11`
* Updated `software.amazon.awssdk:s3:2.57.2` to `2.59.11`

### Runtime Dependency Updates

* Updated `ch.qos.logback:logback-classic:1.6.5` to `1.6.8`
* Updated `ch.qos.logback:logback-core:1.6.5` to `1.6.8`
* Updated `software.amazon.awssdk:apache-client:2.57.2` to `2.59.11`

### Test Dependency Updates

* Updated `com.exasol:test-db-builder-java:4.0.3` to `5.0.0`
* Updated `nl.jqno.equalsverifier:equalsverifier:3.19.4` to `4.5.2`
* Updated `org.junit.jupiter:junit-jupiter:5.14.4` to `6.1.3`
* Updated `org.mockito:mockito-core:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Updated `com.exasol:project-keeper-maven-plugin:5.8.1` to `5.8.2`
