# Dependency vulnerabilities

In release 2.0.0-alpha there is a number of vulnerabilities from dependencies:

- CVE-2022-23221
- CVE-2021-42392
- CVE-2021-23463

Reason is H2 database dependency, version 1.4.200. The way to fix it in project was to update this version. For now, the only version of H2 database without mentioned vulnerabilities is [2.1.210](https://mvnrepository.com/artifact/com.h2database/h2/2.1.210)

We've made an attempt to upgrade H2 version, then R2DBC dependencies, but finally encountered a situation in which either Liquibase scripts did not work correctly, or an error occurred when saving data with reactive repositories, because there was no auto-increment for primary keys. As we understand, there is no good solution for such situation, as Hibernate ORM used by Liquibase, does not support H2 2.1.* yet.

Another reason not to update the dependency version is that it can be used not only in test scope, but for starting KeepUP applications in mock environments, for automatic functional testing or as proof-of-concept runtimes, with no need to deploy extra database. But this approach is absolutely not recommended for production which means there should be no dangerous code from dependency in production runtime. The only thing we can do before full support of H2 by Hibernate is released is to exclude this dependency from runtimeOnly scope to testRuntimeOnly in 2.0.0-beta-1.