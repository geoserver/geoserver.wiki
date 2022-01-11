# GSIP 167 - Log4j Upgrade

## Overview

Update log4j 1 to log4j 2 library.

### Proposed By

Jody Garnett

### Assigned to Release

Proposed for 2.21.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

We are using log4j 1 series which has ended, Log4J 2.17.2 is the latest release compatible of jigsaw module system.

## Proposal

Updating the following:

| library        | version          | upgrade  |
|----------------|-----------------:|----------:|
| log4j          |       1.2.17 | 2.17.2 |
| org.slf4j | 1.6.4 | |
| commons-logging | 1.1.1 | |
| "java utility logging" | built-in | |

1. Upgrading to log4j 2 provides: Supported library with active (recently very active) security patches. Use of XML, JSON, YAML, or Java properties syntax (included nested properties). Compatibility with log4j "chainsaw" GUI. For more information https://logging.apache.org/log4j/2.x/manual/configuration.html

2. Update LoggingUtils with new configuration files (DEFAULT_LOGGING, GEOSERVER_DEVELOPER_LOGGING, GEOTOOLS_DEVELOPER_LOGGING, PRODUCTION_LOGGING, QUIET_LOGGING, TEST_LOGGING, VERBOSE_LOGGING) for log4j use.

   Log4j properties representation is less verbose, using naming conventions to infer the list of appenders, filters and loggers used.

4. Update the GlobalSettings to allow selection of log4j configuration file, taking care to allow XML, JSON, YAML or properties file.

5. Related: The GeoTools log4j bridge will need to be updated to log4j 2.

### Backwards Compatibility

GeoServer data directory contains named log4j configuration files, these log4j properties files are by their nature brittle and we should not 100% reuse (they contain the class names of specific appenders which may of changed for log4j 2.x).

Mitigation:

* When configured with an empty data directory there is a series of "named" log4j property file configurations that are unpacked into the data directory folder.

  * [DEFAULT_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/DEFAULT_LOGGING.properties)
  * [GEOSERVER_DEVELOPER_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/GEOSERVER_DEVELOPER_LOGGING.properties)
  * [PRODUCTION_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/GEOTOOLS_DEVELOPER_LOGGING.properties)
  * [PRODUCTION_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/PRODUCTION_LOGGING.properties)
  * [VERBOSE_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/VERBOSE_LOGGING.properties)
  
  Each time we can detect an old named "built-in" log4j properties file (same filename and content) we can replace with the log4j equivalent.
  
  This update in place can be done as needed, or as part of a data directory migration (DefaultGeoServerLoader) or logging configuration (LoggingUtils).

* If the user has a custom configuration use the [Log4j 1.x bridge](https://logging.apache.org/log4j/2.x/manual/migration.html#Log4j1.2Bridge) should allow loading of existing configuration.

* Provide information on configuration migration as part of the upgrade instructions:

  https://logging.apache.org/log4j/2.x/manual/migration.html

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: 
* Ben Caradoc-Davies: 
* Brad Hards: 
* Christian Mueller: 
* Ian Turton: 
* Jody Garnett: +1
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini:  

## Links

* https://interviewbubble.com/log4j-1-2-is-broken-on-java-9-java-logging/
* [Log4j upgrade... like right now... yep, I mean it](http://osgeo-org.1560.x6.nabble.com/Log4j-upgrade-like-right-now-yep-I-mean-it-tp5382738.html) (geoserver-devel)
* https://logging.apache.org/log4j/2.x/manual/layouts.html#PatternLayout
* https://stackify.com/log4j2-java/
* https://howtodoinjava.com/log4j2/log4j-2-xml-configuration-example/

## Reference

### Log4j 1.2 DEFAULT_LOGGING.properties

```
## This log4j configuration file needs to stay here, and is used as the default logging setup
## during data_dir upgrades and in case the chosen logging config isn't available.

log4j.rootLogger=WARN, geoserverlogfile, stdout

log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d{dd MMM HH:mm:ss} %p [%c{2}] - %m%n


log4j.appender.geoserverlogfile=org.apache.log4j.RollingFileAppender
# Keep three backup files.
log4j.appender.geoserverlogfile.MaxBackupIndex=3
# Pattern to output: date priority [category] - message
log4j.appender.geoserverlogfile.layout=org.apache.log4j.PatternLayout
log4j.appender.geoserverlogfile.layout.ConversionPattern=%d %p [%c{2}] - %m%n

log4j.category.log4j=FATAL

log4j.category.org.geotools=WARN
log4j.category.org.geotools.factory=WARN
log4j.category.org.geoserver=INFO
log4j.category.org.vfny.geoserver=INFO

log4j.category.org.springframework=WARN

log4j.category.org.geowebcache=INFO
log4j.category.org.geowebcache.seed.TruncateTask=WARN
```

### Log4j 2.1 DEFAULT_LOGGING.xml Migration

* XML is the most common in examples so I am using it here
* This is a port of our DEFAULT_LOGGING.properties configuration and does reflect new features or naming conventions
* Style convention has loggers listed in order from most specific to the least specific root logger
* Loggers "additivity" controls if the logger passes the message up to its parent
* Each Loggers is listing multiple AppenderRef to send to stout and geoserverlogfile

```
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">

  <Appenders>
    <Console name="stout" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{dd MMM HH:mm:ss} [%t] %-5level %logger{2} - %m%n"/>
    </Console>
    <RollingFile name="geoserverlogfile" fileName="logs/geoserver.log"
      filePattern="logs/geoserver.log.%i">
        <PatternLayout>
            <Pattern>%d %p [%c{2}] - %m%n</Pattern>
        </PatternLayout>
        <Policies>
            <SizeBasedTriggeringPolicy size="10 MB" />
        </Policies>
        <DefaultRolloverStrategy max="3" />
    </RollingFile>
  </Appenders>

  <Loggers>

    <Logger name="log4j.category.org.geowebcache.seed.TruncateTask" additivity="false" level="warn">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>
    <Logger name="log4j.category.org.geowebcache" additivity="false" level="info">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>

    <Logger name="log4j.category.org.springframework" additivity="false" level="warn">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>

    <Logger name="log4j.category.org.vfny.geoserver" additivity="false" level="info">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>
    <Logger name="log4j.category.org.geoserver" additivity="false" level="info">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>
    <Logger name="log4j.category.org.geotools.factor" additivity="false" level="warn">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>
    <Logger name="log4j.category.org.geotools" additivity="false" level="warn">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>

    <Logger name="log4j.category.log4j" additivity="false" level="fatal">
      <AppenderRef ref="traceLog" />
      <AppenderRef ref="Console" />
    </Logger>

    <Root level="warn">
      <AppenderRef ref="stout"/>
      <AppenderRef ref="geoserverlog"/>
    </Root>
  </Loggers>
</Configuration>
```


XML configuration of [DEFAULT_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/DEFAULT_LOGGING.properties):

```
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="fatal" name="GeoServer" packages="">
  <Filter type="ThresholdFilter" level="trace"/>
  
  <Appenders>
    <Console name="stout" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{dd MMM HH:mm:ss} %p [%c{2}] - %m%n"/>
    </Console>
    <RollingFile name="geoserverlogfile" fileName="logs/geoserver.log" ignoreExceptions="false">
      <PatternLayout>
        <Pattern>"%d %p [%c{2}] - %m%n</Pattern>
      </PatternLayout>
      <Policies>
        <SizeBasedTriggeringPolicy size="20 MB" />
      </Policies>
      <DefaultRolloverStrategy max="3"/>
    </RollingFile>>
  </Appenders>
  <Loggers>
    <Logger name="log4j.category.org.geotools" level="WARN"/>
    <Logger name="log4j.category.org.geotools.factory" level="WARN"/>
    <Logger name="log4j.category.org.geoserver" level="INFO"/>
    <Logger name="log4j.category.org.vfny.geoserver" level="INFO"/>
    <Logger name="log4j.category.org.springframework" level="WARN"/>
    <Logger name="log4j.category.org.geowebcache" level="INFO"/>
    <Logger name="log4j.category.org.geowebcache.seed.TruncateTask" level="WARN"/>
    <Root level="warn">
      <AppenderRef ref="geoserverlogfile"/>
      <AppenderRef ref="stout"/>
    </Root>
  </Loggers>
</Configuration>
```

PropertiesFile configuration of [DEFAULT_LOGGING.properties](https://github.com/geoserver/geoserver/blob/main/src/main/src/main/java/DEFAULT_LOGGING.properties):
```
## This log4j 2 configuration file needs to stay here, and is used as the default logging setup
## during data_dir upgrades and in case the chosen logging config isn't available.
status=FATAL
name=GeoServerLog

appender.console.type = Console
appender.console.name = stout
appender.console.layout.type = PatternLayout
appender.console.layout.pattern = %d{dd MMM HH:mm:ss} %p [%c{2}] - %m%n

appender.rolling.type = RolingFile
appender.rolling.name = geoserverlogfile
appender.rolling.fileName = geoserver.log
appender.rolling.layout.type = PatternLayout
appender.rolling.layout.pattern = %d %p [%c{2}] - %m%n
appender.rolling.policies.type = Policies
appender.rolling.policies.size.type = SizeBasedTriggeringPolicy
appender.rolling.policies.size.size = 20MB
appender.rolling.strategy.type = DefaultRolloverStrategy
appender.rolling.strategy.max = 3

logger.geotools.name = org.geotools
logger.geotools.level = warn
logger.geotools-factory.name = org.geotools.factory
logger.geotools-factory.level = warn
logger.geoserver.name = org.geoserver
logger.geoserver.level = INFO
logger.vfny.name = org.vfny.geoserver
logger.vfny.level = info
logger.spring.level = org.springframework
logger.spring.name = warn
logger.gwc.name = org.geowebcache
logger.gwc.level = INFO
logger.gwc-truncate.name = org.geowebcache.seed.TruncateTask
logger.gwc-truncate.level = WARN

rootLogger.level=WARN
rootLogger.appenderRef.stout.ref = stout
rootLogger.appenderRef.geoserverlogfile.ref = geoserverlogfile
```
