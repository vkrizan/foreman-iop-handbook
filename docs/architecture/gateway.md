

# Gateway

The API gateway for the Insights services is provided by the [IoP Gateway](https://github.com/RedHatInsights/iop-gateway/), built with [nginx](https://nginx.org/). It acts as the entry point to the services that run in their own network. The gateway replaces the cloud-native gateway traditionally used in Kubernetes environments (such as OpenShift).

## IoP Gateway

IoP Gateway is an nginx-based service with custom routing to Insights services and identity handling. Within the Foreman installation, it listens locally on port `24443`. Its secondary purpose is to be registered as a Foreman Smart Proxy to facilitate Insights-to-Foreman communication. See also [Smart Proxy](#smart-proxy).

HTTPS and authentication are handled through mTLS provided by Foreman (during installation). The certificates are supplied via secrets. The certificate secrets follow this naming convention:

* `iop-core-gateway-server-cert`
* `iop-core-gateway-server-key`
* `iop-core-gateway-server-ca-cert`

Routing to the services is done through a combination of a resolver, nginx variables, and known container hostnames. It uses Podman's resolver, which is available at the first address on Podman's network (default `10.130.0.1`) and is set via the [`resolver`](https://nginx.org/en/docs/http/ngx_http_core_module.html#resolver) directive. Container hostnames are set via nginx variables and then used in [`proxy_pass`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass) directives on defined locations to leverage name resolution.

The gateway establishes path-based proxying to the Insights services following the pattern:

```
/api/<app_name>/
```

For example:

```
/api/ingress/* -> http://iop-core-ingress:8080
/api/insights/* -> http://iop-service-advisor-backend-api:8000
/api/vulnerability/* -> http://iop-service-vuln-manager:8000
/api/inventory/* -> http://iop-core-host-inventory-api:8081
/api/compliance/* -> http://iop-service-compliance-backend:8000
```

Compliance routing is available in foremanctl 5.1+.

:::warning
The HTTP ports vary between the Insights services.
:::

Because of legacy behavior of the Insights client, the following paths must be handled correctly:
* `/r/insights/platform/<app_name>/*`
* `/r/insights/*`
* `/r/api/<app_name>/*`

## Integration with Foreman

The IoP Gateway is registered with Foreman as a Smart Proxy with the capability `iop`. The Smart Proxy entry is set up during installation, and Foreman's plugins use its URL to reach Insights on Premises. In foremanctl deployments, the Foreman container connects to `https://iop-core-gateway:8443` within the shared container network. Host-side tools can reach the gateway at `https://localhost:24443`.

Requests to Insights APIs are handled by the Foreman [RH Cloud plugin](https://github.com/theforeman/foreman_rh_cloud/), which proxies requests to Insights via the IoP Gateway. The main proxy logic is implemented in the [ForemanRhCloud::InsightsApiForwarder](https://github.com/theforeman/foreman_rh_cloud/blob/develop/app/services/foreman_rh_cloud/insights_api_forwarder.rb) class.

```
Apache httpd -> Foreman with rh_cloud plugin -> IoP Gateway -> Insights service
```

The prefix for Insights APIs on a Foreman instance is `/insights_cloud`

```
https://foreman.example.com/insights_cloud/<path>
```

### Request Forwarding

For user requests to `/insights_cloud/api/...`, Foreman and the RH Cloud plugin prepare the request before it reaches an Insights service:

1. Foreman authenticates the user through a browser session, HTTP Basic authentication, or a personal access token. It selects the organization from the session or the `organization_id` query parameter.
2. The RH Cloud plugin checks the API path and HTTP method against its route table and verifies the required Foreman permission. For `GET` routes configured for host scoping, it also prepares tags that restrict results to the hosts visible to the user. See [Permissions & RBAC](./permissions_rbac.md).
3. The plugin removes the `/insights_cloud` prefix and the `organization_id` query parameter, then forwards the request to the registered gateway over mTLS. It sets `X-Org-Id` to the selected organization's label.
4. The gateway generates `X-RH-Identity` using that organization label and reverse proxies the request to the service selected by the API path. The response returns through the gateway and Foreman to the caller.

### Selecting an Organization

Foreman resolves a request's organization from the `organization_id` query parameter or from an existing session, provided the request includes that session's cookies and the session has an organization selected. For API requests, the query parameter takes precedence and can identify an accessible organization by its numeric ID or title. Without that session context, `organization_id` is required. Clients authenticating with a personal access token (PAT) typically send no session cookies and therefore provide the parameter explicitly.

Query-based organization selection applies when Foreman handles the request as an API request. The `Accept: application/json` header in the example below requests JSON, causing Foreman to use its API request handling.

For example, an authenticated user can request Advisor statistics for organization `42`, whose title is `Engineering Team` and label is `engineering`:

```http
GET /insights_cloud/api/insights/v1/stats/systems?organization_id=42
Host: foreman.example.com
Accept: application/json
```

Foreman also resolves the same organization through `organization_id=Engineering%20Team`. The text lookup uses the organization's title field.

For either selector, the RH Cloud plugin sends `X-Org-Id: engineering` to the gateway. The gateway sets `org_id` to `engineering` in the `X-RH-Identity` header forwarded to the Insights service.

Foreman resolves organization and location context from the session or the `organization_id` and `location_id` query parameters. The RH Cloud plugin removes both parameters before forwarding the request and retains the service's other query parameters. On configured `GET` endpoints, it adds host-scoping tags based on the user's host permissions, selected organization, and optional location. These selectors do not grant additional permissions, and location-based filtering through tags does not apply to modifying requests or endpoints without tag scoping. See [GET Request Scoping](./permissions_rbac.md#get-request-scoping).

## Identity Handling

Insights services use a custom identity header `X-RH-Identity`, which is base64-encoded JSON describing the authenticated user or host. The main information in the header is the organization ID (`org_id`) and the canonical name of the host (`cn`, for authenticated hosts). The header schema can be found at [identity-schemas](https://github.com/RedHatInsights/identity-schemas) on GitHub.

IoP Gateway replicates the hosted behavior (of a 3scale API gateway) and generates the identity header value with a custom Perl script. The [identity.pl](https://github.com/RedHatInsights/iop-gateway/blob/master/identity.pl) script is then used to populate the `$identity` variable, which individual [`location`](https://nginx.org/en/docs/http/ngx_http_core_module.html#location) directives use in [`proxy_set_header`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header) settings.

:::info
The Perl support for nginx is provided by the `nginx-mod-http-perl` module.
:::

The `org_id` in the identity header is set from the trusted `X-Org-Id` header, provided by Foreman via the [RH Cloud plugin](https://github.com/theforeman/foreman_rh_cloud/). Its value is the selected Foreman organization's label. See [Selecting an Organization](#selecting-an-organization) for how the `organization_id` query parameter is translated into this identity. If the header is not provided, the `org_id` is set to the value of the mTLS certificate organization (`O`).

The identity generation has three possible variants:

* a general user (User type) – a logged-in user,
* a host (System type),
* an internal service user (Associate type) – for service administration.

A host identity is used when the `Forwarded` header is supplied. It expects the host's (subscription) UUID as an obfuscated value in the `for=` key (see [RFC 7239](https://datatracker.ietf.org/doc/html/rfc7239#section-6.3)). For example:

```
Forwarded: for="_00000000-0000-0000-0000-000000000000"
Forwarded: for="_<UUID>"
```

The identity for an internal service user (Associate type) is used only on selected locations and is controlled by the `$identity_type` variable. This applies only to requests without a `Forwarded` header.

```
set $identity_type "associate";
```

Please consult the actual implementation within the [iop-gateway source code](https://github.com/RedHatInsights/iop-gateway/).

## Smart Proxy

Because the IoP Gateway is registered as a Foreman Smart Proxy, it enables Insights services to communicate back to Foreman. Insights services can utilize Foreman’s APIs through IoP Gateway (aka. Smart Proxy Relay) within their isolated network through port `9090`. All requests to Foreman are identified and authorized as a “smart-proxy”

IoP Gateway also maps the smart-proxy certificates via Podman secrets:

* `iop-core-gateway-client-cert`
* `iop-core-gateway-client-key`
* `iop-core-gateway-client-ca-cert`

The Foreman hostname is set in the nginx relay.conf file, which is supplied by the Podman secret `iop-core-gateway-relay-conf`.

In foremanctl deployments, the relay connects to Apache on the host through `host.containers.internal`. Apache forwards Foreman API requests to the Foreman container. For example, `relay.conf` contains:

```nginx
# (REQUIRED) CName of the Foreman instance (must match Foreman's TLS certificate)
proxy_ssl_name "foreman.example.com";
proxy_set_header Host "foreman.example.com";

proxy_pass "https://host.containers.internal";

# Allow connections only from the container network excluding the network's gateway
deny 10.130.0.1;
allow 10.130.0.0/24;
deny all;
```

## Insights Client Assets

IoP Gateway serves assets for Insights clients on the `/static/release/` path. This includes Python eggs that contain updates to the Insights client collectors.

:::warning
The client assets are currently only provided by Red Hat Lightspeed.
:::
