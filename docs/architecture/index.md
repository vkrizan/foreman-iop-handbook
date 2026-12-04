# Architecture

Insights services are built and packaged as container images. The containers are defined as [container systemd units](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) and are run by systemd using podman. Additional systemd units, such as timers, network, and (optional) volumes, are created to support the runtime.

The upstream Insights container images are built by GitHub Actions in their respective repositories ([example](https://github.com/RedHatInsights/iop-gateway/blob/master/.github/workflows/container-publish.yaml) of container image build and publish action). Each service defines its [Containerfile](https://github.com/containers/common/blob/main/docs/Containerfile.5.md)/[Dockerfile](https://docs.docker.com/reference/dockerfile) in its repository. Red Hat Universal Base Images ([UBI](https://catalog.redhat.com/en/software/base-images)) are used as base images.

## Overview

```mermaid
graph TB
    subgraph Host["Host System"]
        Apache["Apache httpd"]
        subgraph Frontends["Frontend Assets (/var/www/iop)"]
            InventoryFE[Inventory Frontend]
            AdvisorFE[Advisor Frontend]
            VulnFE[Vulnerability Frontend]
            ComplianceFE["Compliance Frontend<br/>(foremanctl 5.1+)"]
        end

        subgraph Network["foreman-core-network (10.130.0.0/24, optional IPv6 bridge)"]
            Foreman["Foreman container<br/>(foreman_rh_cloud)"]
            PG[(PostgreSQL)]
            Kafka[Kafka]

            subgraph Core["Core Services"]
                Ingress[Ingress]
                Puptoo[Puptoo]
                Yuptoo[Yuptoo]
                Engine[Engine]
            end

            subgraph Gateway["Gateway (nginx)"]
                GatewayAPI["API gateway<br/>:8443"]
                GatewayRelay["Smart Proxy relay<br/>:9090"]
            end

            subgraph Services["Application Services"]
                Inventory["Inventory API<br/>:8081"]
                Advisor["Advisor API<br/>:8000"]
                Remediation["Remediation API<br/>:3000"]
                VMAAS["VMAAS<br/>(reposcan + webapp)"]
                Vuln["Vulnerability<br/>(8 containers)"]
                Compliance["Compliance backend<br/>:8000<br/>(foremanctl 5.1+)"]
            end
        end
    end

    Foreman -- "mTLS" --> GatewayAPI
    GatewayAPI --> Ingress & Inventory & Advisor & Remediation & Vuln & VMAAS & Compliance
    VMAAS -- "Reposcan" --> GatewayRelay
    GatewayRelay -- "mTLS" --> Apache
    Apache --> Foreman
    Apache -- "Alias" --> Frontends

    Ingress --> Kafka
    Puptoo --> Kafka
    Yuptoo --> Kafka
    Engine --> Kafka

    Inventory --> Kafka
    Inventory --> PG
    Advisor --> Kafka
    Advisor --> Inventory
    Advisor -. "FDW" .-> PG
    Remediation --> Advisor
    Remediation --> Inventory
    VMAAS --> PG
    Vuln --> Kafka
    Vuln --> Inventory
    Vuln --> VMAAS
    Vuln -. "FDW" .-> PG
    Compliance --> Kafka
    Compliance --> Inventory
    Compliance --> PG
```

Insights on Premises services are deployed as containers on the same machine as Foreman.
Each service (a Deployment on in the Kubernetes environment) is currently limited to one container.
The services run in their own network defined by a [network unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.network.html) (see also [podman network](https://docs.podman.io/en/latest/markdown/podman-network.1.html)).
The routing to the services is facilitated by a custom IoP Gateway, which acts as an API gateway and proxy to Foreman’s APIs.
Requests to Insights services are proxied with Foreman's [RH Cloud plugin](https://github.com/theforeman/foreman_rh_cloud/).
See [Gateway](./gateway.md) for more details. For the vulnerability metadata sync pipeline, see [VMaaS](../service_specifics/vmaas.md).

:::note
The limitation to one container per service could be improved in the future for better scalability and performance.
:::

## Quadlets and Configuration

Quadlets are [systemd container units](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) that run containers with podman. Systemd transforms the container unit files into `podman run` commands and runs them as systemd services.

The default system location of the container unit files is:

```
/etc/containers/systemd/
```

Insights services are primarily configured through environment variables. Secret tokens, such as passwords, are created with `podman secret` and are attached to their respective environment variables.

The services use a naming convention that separates core services (prefixed `iop-core-`) from general services (prefixed `iop-service-`). The core services are those that support Insights, such as the IoP gateway, Kafka, and similar components. The convention is used in systemd service names, container names, and hostnames.

### foremanctl Configuration

[foremanctl](https://github.com/theforeman/foremanctl) is the deployment tool for Foreman and IoP, using Podman quadlets and Ansible. IoP is enabled by adding `iop` to `enabled_features` in the flavor configuration. It requires internal database mode (`database_mode: internal`) and depends on the `rh-cloud` feature (which installs the `foreman_rh_cloud` plugin).

#### Foreman Connection

| Variable | Default | Description |
|----------|---------|-------------|
| `iop_core_foreman_url` | `https://{{ ansible_facts['fqdn'] }}` | Foreman server URL |
| `iop_core_foreman_admin_username` | `admin` | Foreman admin username |
| `iop_core_foreman_admin_password` | `changeme` | Foreman admin password |

#### Certificates

Gateway certificates are configured per certificate source:

**Default certificates** (`certificate_source: default`):
- Server: `/var/lib/foremanctl/certs/certs/localhost.crt`
- Client: `/var/lib/foremanctl/certs/certs/localhost-client.crt`
- CA: `/var/lib/foremanctl/certs/certs/ca.crt`

**Installer certificates** (`certificate_source: installer`):
- Server: `/root/ssl-build/localhost/localhost-iop-core-gateway-server.crt`
- Client: `/root/ssl-build/localhost/localhost-iop-core-gateway-client.crt`
- CA: `/root/ssl-build/katello-default-ca.crt`

#### Container Images

All IoP images default to `quay.io/iop/<service>:foreman-3.18`. Each role exposes `iop_<role>_container_image` and `iop_<role>_container_tag` variables to override the image.

#### Container Network

In foremanctl deployments, IoP containers share Foreman's `foreman-core-network` bridge with Foreman and PostgreSQL. The default IPv4 subnet is `10.130.0.0/24`. Containers communicate using their container DNS names, including `postgresql` for the database server.

:::note
Foreman 3.18 and earlier (Puppet-based deployments) used a separate `iop-core-network` bridge for IoP containers.
:::

#### Engine Rule Packages

The Insights engine loads Python rule packages listed in `iop_engine_packages`. A separate `iop_engine_extra_packages` list (default: `[]`) is available for downstream deployments to add packages that are not present in the community images:

```yaml
iop_engine_extra_packages:
  - "prodsec.rules"
  - "telemetry.rules.plugins"
```

### Legacy: puppet-iop Configuration

:::note
[puppet-iop](https://github.com/theforeman/puppet-iop/) is the legacy deployment method using Foreman Installer and Puppet. It is being replaced by [foremanctl](https://github.com/theforeman/foremanctl).
:::

The unit files, including timers and network, can be generated by Foreman Installer via [puppet-iop](https://github.com/theforeman/puppet-iop/). Each service has a Puppet module defined in [manifests](https://github.com/theforeman/puppet-iop/tree/master/manifests). The Puppet modules define image names through parameters that can be overridden with Hiera (a Puppet variable configuration method).

Here is an example of Hiera configuration that could be used to override image names when using the installer.

```
iop::core_kafka::image: 'quay.io/strimzi/kafka:latest-kafka-3.7.1'
iop::core_engine::image: 'quay.io/iop/insights-engine:latest'
iop::core_gateway::image: 'quay.io/iop/gateway:latest'
iop::core_host_inventory::image: 'quay.io/iop/host-inventory:latest'
iop::core_host_inventory_frontend::image: 'quay.io/iop/host-inventory-frontend:latest'
iop::core_ingress::image: 'quay.io/iop/ingress:latest'
iop::core_puptoo::image: 'quay.io/iop/puptoo:latest'
iop::core_yuptoo::image: 'quay.io/iop/yuptoo:latest'
iop::service_advisor::image: 'quay.io/iop/advisor-backend:latest'
iop::service_advisor_frontend::image: 'quay.io/iop/advisor-frontend:latest'
iop::service_remediations::image: 'quay.io/iop/remediations:latest'
iop::service_vmaas::image: 'quay.io/iop/vmaas:latest'
iop::service_vulnerability::image: 'quay.io/iop/vulnerability-engine:latest'
iop::service_vulnerability_frontend::image: 'quay.io/iop/vulnerability-frontend:latest'
```

## Kafka

[Apache Kafka](https://kafka.apache.org/) is used as an event-streaming platform and as the main inter-service communication and queuing method. Insights services that process systems’ data use Kafka topics to evaluate the data and provide results.

Upstream Insights on Premises uses a [Strimzi](https://strimzi.io/) container image of Apache Kafka. Kafka runs in a single container and uses [KRaft mode](https://developer.confluent.io/learn/kraft/) (instead of an additional coordinator such as ZooKeeper).

```
quay.io/strimzi/kafka:latest-kafka-3.7.1
```

:::note
Satellite uses [Red Hat Streams for Apache Kafka](https://access.redhat.com/products/streams-apache-kafka) instead of Strimzi, with the image `registry.redhat.io/amq-streams/kafka-38-rhel9` (see the [Red Hat catalog](https://catalog.redhat.com/en/software/containers/amq-streams/kafka-38-rhel9/67039fc45e3bf84c5008903a) entry).
:::

The Kafka instance runs on the default port `9092` on host `iop-core-kafka`. The instance uses a named volume `iop-core-kafka-data` mounted at `/var/lib/kafka/data` to store data for persistence. This volume can be backed up.

Kafka topics are checked for existence and set up once by an initialization script, as defined in the puppet-iop [kafka init script](https://github.com/theforeman/puppet-iop/blob/master/files/kafka/init).

## PostgreSQL Database

Insights services use PostgreSQL databases for storing permanent data. On premises, the services use the same PostgreSQL instance as Foreman. Isolation is achieved by using separate databases for each Insights service.

Services connect over TCP to the PostgreSQL container at `postgresql:5432` on the shared `foreman-core-network`. Foremanctl provisions each service's database and user, and supplies credentials and connection information through environment variables and Podman secrets. Each database user owns its database and does not have the `SUPERUSER` role.

:::note
In Foreman 3.18 and earlier (Puppet-based deployments), PostgreSQL ran on the host, and services connected through Unix sockets mounted into their containers. Database provisioning was handled by [puppet-iop](https://github.com/theforeman/puppet-iop/tree/master/manifests).
:::

Syndication of host data from Host Inventory is provided through PostgreSQL’s [Foreign Data Wrapper](https://www.postgresql.org/docs/current/postgres-fdw.html) (FDW; previously dblink). Services that require host data have an inventory.hosts table linked to the corresponding table or view in Host Inventory. The FDW link is provisioned by [puppet-iop](https://github.com/theforeman/puppet-iop/blob/master/manifests/postgresql_fdw.pp) or [foremanctl](https://github.com/theforeman/foremanctl).

:::note
The FDW setup might be replaced by an event-based system that uses Kafka messages to store service-specific host data.
:::

### Database Topology

IoP creates six PostgreSQL databases. Service containers connect over TCP to `postgresql:5432`.

| Database | User | Used By |
|----------|------|---------|
| `inventory_db` | `inventory_admin` | host-inventory |
| `advisor_db` | `advisor_user` | advisor-backend |
| `compliance_db` | `compliance_admin` | compliance-backend |
| `remediations_db` | `remediations_user` | remediations |
| `vmaas_db` | `vmaas_admin` | vmaas |
| `vulnerability_db` | `vulnerability_admin` | vulnerability-engine |

Advisor and Vulnerability services additionally query the `inventory_db` through FDW to access host data directly.

## Host Inventory

[Host Inventory](https://github.com/RedHatInsights/insights-host-inventory) is an Insights service dedicated to capturing all host-related data. Most Insights services depend on Host Inventory and react (evaluate hosts) to Kafka events produced by Inventory on the `platform.inventory.events` topic. The Insights client depends on the Inventory service for host registration and status.

Unlike the hosted variant, host IDs are aligned with their subscription IDs (from the subscription manager).

## Insights Client

The Insights client is a Python-based command-line tool installed on managed hosts that provides essential data from hosts to the Insights ecosystem. The client handles host registration, data collection using predefined collectors, archiving the results, and sending them to Insights via Ingress for processing. The client is composed of two components: [insights-client](https://github.com/RedHatInsights/insights-client)—a thin wrapper—and [insights-core](https://github.com/RedHatInsights/insights-core), which contains the collectors and business logic. Collector updates are delivered via Python eggs that are signed and verified with GPG.

:::note
The insights-client is being deprecated and replaced by [`rhc`](https://github.com/RedHatInsights/rhc).
:::

The client uses the existing subscription (RHSM) state to [automatically configure](https://github.com/RedHatInsights/insights-core/blob/master/insights/client/auto_config.py) the base URL to Insights via Foreman (proxy) and the certificate used for authentication. The default location of the RHSM certificate is `/etc/pki/consumer/`, where `key.pem` and `cert.pem` can be found.

An example base URL:

```
https://foreman.example.com/redhat_access/r/insights/
```
