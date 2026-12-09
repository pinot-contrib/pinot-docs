---
description: Start a Pinot cluster on your local machine.
---

# Local install

## Outcome

Start a multi-component Pinot cluster directly on your machine without containers.

## Prerequisites

* JDK 25 or later (required for building and running Pinot 1.6.0+ services; follow the release-specific guidance for older versions)
* Apache Maven 3.6+ (only if building from source)

{% hint style="info" %}
**Note:** The JDK requirement above is for Pinot services. For applications that use Pinot Java/JDBC clients or standalone libraries, see the [version-specific Java requirements](../pinot-versions.md#compatibility-notes).
{% endhint %}

## Steps

### 1. Download or build Apache Pinot

{% tabs %}
{% tab title="Download release" %}
```bash
export PINOT_VERSION=1.6.0

wget https://downloads.apache.org/pinot/apache-pinot-${PINOT_VERSION}/apache-pinot-${PINOT_VERSION}-bin.tar.gz
```

See the [Version reference](../pinot-versions.md) page for the current stable release.

Extract and enter the directory:

```bash
tar -zxvf apache-pinot-${PINOT_VERSION}-bin.tar.gz
cd apache-pinot-${PINOT_VERSION}-bin
```
{% endtab %}

{% tab title="Build from source" %}
{% hint style="info" %}
**Prerequisite:** Install [Apache Maven](https://maven.apache.org/install.html) 3.6 or higher.
{% endhint %}

```bash
git clone https://github.com/apache/pinot.git
cd pinot
mvn install package -DskipTests -Pbin-dist
cd build
```

To build the opt-in thin plugin distribution, run `mvn install package -DskipTests -Pbin-dist,thin-plugins` from the repository root on a source revision that includes the profile (Pinot 1.7.0 development or later). The default `bin-dist` build still uses shaded plugin jars.

The thin distribution keeps each plugin JAR and its `pinot-plugin.classpath` index under `plugins/`, with shared dependencies under `plugin-libs/`. Keep both directories when deploying the build. If you set `PLUGINS_INCLUDE`, list every plugin your deployment needs, including its input format and ingestion runner plugins.

Use the default distribution for Spark or Hadoop ingestion. The thin distribution does not include those external ingestion plugins.
{% endtab %}

{% tab title="Homebrew" %}
```bash
brew install pinot
```
{% endtab %}
{% endtabs %}

### 2. Start ZooKeeper

```bash
./bin/pinot-admin.sh StartZookeeper \
  -zkPort 2181
```

### 3. Start Pinot Controller

```bash
export JAVA_OPTS="-Xms4G -Xmx8G"
./bin/pinot-admin.sh StartController \
    -zkAddress localhost:2181 \
    -controllerPort 9000
```

### 4. Start Pinot Broker

```bash
export JAVA_OPTS="-Xms4G -Xmx4G"
./bin/pinot-admin.sh StartBroker \
    -zkAddress localhost:2181
```

### 5. Start Pinot Server

```bash
export JAVA_OPTS="-Xms4G -Xmx16G"
./bin/pinot-admin.sh StartServer \
    -zkAddress localhost:2181
```

### 6. Start Pinot Minion (optional)

```bash
export JAVA_OPTS="-Xms4G -Xmx4G"
./bin/pinot-admin.sh StartMinion \
    -zkAddress localhost:2181
```

### 7. Start Kafka (optional)

Only needed if you plan to ingest real-time streaming data.

```bash
./bin/pinot-admin.sh StartKafka \
  -zkAddress=localhost:2181/kafka \
  -port 19092
```

## Verify

Check that the Controller is healthy:

```bash
curl localhost:9000/health
```

The response should return `OK`. You can also open the Pinot Query Console at [http://localhost:9000](http://localhost:9000).

## Next step

Your cluster is running. Continue to [First table and schema](../first-table-and-schema.md) to load data.
