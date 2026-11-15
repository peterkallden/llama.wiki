# OpenAPI providers

An OpenAPI provider makes approved operations from an HTTP API available as
ordinary `llama-agent` tools. It is a host-owned integration beside native
tools and MCP providers — not another planner, model runtime, or MCP server
hidden inside the host.

```mermaid
flowchart LR
    C["Host configuration\nand provider policy"] --> O["OpenAPI catalog\nfiltered operations"]
    N["Native tools"] --> V["Resolved tool view"]
    M["MCP provider tools"] --> V
    O --> V
    V --> F["Family menu and compact\nmodel contracts"]
    F --> R["Shared agent runtime"]
    R --> E["Fixed HTTP operation\nthrough host executor"]
    E --> X["Bounded API response"]
    X --> P["Optional resource or\ndataset materialization"]
```

The model can choose from already exposed operations and provide their bounded
arguments. It cannot choose an OpenAPI document, base URL, method, arbitrary
headers, credential, network target, response size, or storage scope.

## Session-scoped onboarding

The analysis/research profiles can expose `openapi.connect`. The model provides
only a fetched `spec_resource` handle. The host parses that resource with the
normal catalog builder, requires an explicit HTTPS server and admits anonymous
read-only operations with private-network access disabled. Admission makes no
API request and grants no credentials.

The session owns the in-memory dynamic provider registry. Newly admitted tools
appear through normal route compilation on the next turn, and disappear on
reset/close or process restart. The OpenAPI-onboarding workflow can then
resolve its optional `openapi.read` capability. Configured static providers,
including OpenAlex, are exposed at startup through their separate host config.

HTTP diagnostics now retain retryability, status-specific failure classes and
host-parsed rate-limit/retry headers. These observations guide recovery; they
do not automatically replay HTTP operations.

Source: [Dynamic admission and provider design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-openapi-tool-provider.md).

## Static provider configuration

OpenAPI entries live in `tools.providers`, alongside MCP entries. The host owns
the local specification and the base URL; secrets are environment references,
never values in configuration or in a model-facing contract.

```json
{
  "type": "openapi",
  "id": "sales-api",
  "enabled": true,
  "required": false,
  "spec_path": "configs/sales.openapi.json",
  "base_url": "https://api.example.test",
  "prefix": "sales",
  "allow_private_network": false,
  "policy": {"access": "read_only", "exposure": "auto"},
  "auth": {"type": "bearer", "scheme": "bearerAuth", "token_env": "SALES_API_TOKEN"},
  "limits": {"connect_timeout_ms": 5000, "request_timeout_ms": 30000, "max_result_bytes": 1048576}
}
```

`required: true` makes an invalid or unavailable provider a readiness/startup
failure. An optional provider is omitted with a host diagnostic while the
remaining host remains usable. Provider definitions may be placed one per file
in `tools.include_dir`; the main configuration and all fragments are validated
as one candidate before a reload can apply them. See [Configuration and
Capabilities](Configuration-and-Capabilities) and [Configuration Lifecycle and
Reload](Configuration-Lifecycle-and-Reload).

The provider bootstrap helper can create a provider fragment and preserve
credentials as environment references. It may discover a specification only
from the fixed candidate paths `/openapi.json`, `/swagger.json` and
`/api-docs`; discovery never follows redirects. See the source
[configuration-fragment guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-config-fragments.md).

## Reference providers and opt-in verification

The repository includes small public-provider contracts for Eurostat and
OpenAlex. They demonstrate reviewable operations rather than granting broad
web access. Eurostat uses a deliberately small local OpenAPI adapter because
the upstream Statistics API documents WADL; OpenAlex keeps its public API base
URL separate from the upstream OpenAPI document URL.

Their live smoke tests are opt-in: they use a real network request and are not
default CTest targets. The OpenAlex model-backed smoke additionally requires a
local model and verifies an actual recorded `openalex.listWorks` execution,
not merely a plan mention or textual answer. Public OpenAlex operations in the
checked-in minimal contract explicitly have no authentication; deployments
using an API key should instead configure the downloaded upstream specification
and host-owned credential reference.

## Exposure, names and family routing

The provider classifies methods conservatively: `GET`/`HEAD` are reads,
`PUT`/`PATCH` writes, `DELETE` destructive, and `POST` writes unless the host
explicitly classifies that operation as read. The global access policy is an
upper bound; an operation override can narrow or safely classify an operation,
but cannot escalate a read-only provider. `auto`, `include` and `exclude`
control which eligible operations enter the catalog.

An exposed name is normally `<prefix>.<operationId>`: `sales.listSales` or
`sales.getSale`. The dot intentionally makes the prefix the first-level tool
family. Namespaced MCP tools also retain their dotted names. The model supplies a
flat object containing the declared path/query fields and, where relevant,
`body`. A parameter can participate in existing autowiring only when the API
contract explicitly marks it `x-agent-inferable: true`.

The configured prefix therefore describes both collision avoidance and the
family shown during preflight. Give it a useful family description in
`tools.families` in the main configuration; it changes navigation text only,
not authority or the operation contract. See [Tool Catalog and
Navigation](Tool-Catalog-and-Navigation).

Providers can declare `additional_families`, such as `["research"]`, to offer already
authorized operations in an additional routing family. This is navigation metadata;
it neither enables excluded operations nor grants network access.

## Ordered API dataflow

The catalog can recognize one deliberately narrow collection/item relation:

```text
GET /sales        -> sales.listSales
GET /sales/{id}   -> sales.getSale
```

This is a planning hint, not an automatic follow-up request. A deliberate plan
may list or search, select/bind an identifier, then read the item. The host
rejects a dynamic item binding such as `$previous.id` unless the matching
collection operation precedes it; an explicit literal ID is still valid. The
relation is not used to create hidden calls in research, whose acquisition and
task dependencies have their own controller. See [Planning](Planning) and
[Research and Evidence](Research-and-Evidence).

## Results, resources and datasets

An API response first remains a bounded, ephemeral tool result. When useful,
the host may create a second representation without another model call:

| API response | Host-owned result | Why |
| --- | --- | --- |
| Bounded shallow JSON collection | Temporary dataset plus `dataset_refs` | Supports later analysis tools. |
| CSV, Excel or a file body | Resource for the existing importer/processor | Preserves the ordinary resource path. |
| JSON object, nested/heterogeneous or unsuitable collection | Bounded JSON resource or inline result | Avoids pretending it is a reliable table. |

The raw bounded response is registered as a turn-scoped resource. A dataset
derived from an eligible collection retains a `source_resource_uri` and records
provider, operation, canonical request parameters, retrieval time, content
hash and source representation. `dataset_refs` are generated by the host,
carried through observations and continuation checkpoints, and cannot be
invented by a model or accepted merely because an external MCP tool returns a
similarly shaped object. Direct calls remain single-request. A declared read-only workflow
transition can opt into bounded cursor collection with `max_pages` from 2 to 5. Only returned
cursors are followed; failures are not automatically retried. Coverage records page count,
stop reason and partial state independently from the small inline preview. Repeated/missing
cursors, page/item/byte caps and later-page failures remain partial.

The provider recognizes declared response cursor shapes, or an explicit
`x-agent-pagination` mapping with JSON-pointer item/cursor paths and a declared request
cursor parameter. Offset/page/link schemes do not acquire automatic collection support.
The full bounded collection is stored as a resource and can use the ordinary chunk reader.

## Operation result views and source lifetime

Operation policy can declare `result_view` to project/rename JSON-pointer fields and
bound an object or collection view. The full bounded source response remains the retained
resource; pagination and validated candidate IDs remain host metadata. Declared transforms
can reconstruct inverted-index text or select the first available URL; selecting a URL
does not fetch it or establish that full text was read.

`resource_scope` is `turn` by default or explicitly `session` for later turns/browser reuse.
That does not grant project access. `materialize: resource` retains raw source; optional
`dataset_if_tabular` still classifies the original rows. A flattened preview cannot make
nested source data a valid dataset. Malformed pointers/transforms/limits fail at config
load; incompatible fields and view truncation remain explicit.

Other host operation controls include `parameter_prefixes` for declared path parameters
(for example formatting a DOI as a DOI URL before encoding) and `required_any_parameters`
for at least one scoping input, alongside any all-required inputs. Original arguments
remain provenance; these rules do not choose a provider or infer user intent. The bootstrap
helper accepts `--result-views-file` and `--parameter-prefixes-file`.

`x-agent-pagination.initial_cursor` can declare a first-page marker only for opted-in bounded
collection; it never replaces an explicit cursor/page position. Bundled anonymous OpenAlex
methods now request one page. The source guide records authentication requirements beyond
the first cursor page; an authenticated host can import a bounded multi-page method.
The OpenAlex result views retain abstract/full-text-location metadata at session scope.

## Metadata before data: Eurostat example

The starter method first imports the English TOC TSV, then resolves returned dataset
candidates against SDMX dataflow/DSD, codelists and constraints, and finally requests
Statistics API observations. Declared workflow handoffs bind actual observed codes and
successful resource/dataset references; prompt text does not supply missing codes.
SDMX include/exclude constraints matter together: separate valid codelists do not prove
every combination is available.

JSON-stat 2.0 is materialized as long-form rows with dimensions, labels, values and status.
Omitted sparse cells remain null rows subject to Cartesian expansion limits. Import
preserves provider/operation/request provenance. The general resource importer also supports
bounded object arrays, recognized catalogue/SDMX XML and simple record XML; DTD/entity
declarations and network XML access are rejected. See the [current provider guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-openapi-tool-provider.md).

This gives data tools a real, scoped input while keeping raw network data,
secrets and unbounded payloads out of the model context. See [Resources and
Artifacts](Resources-and-Artifacts), [State Ownership and
Lifetimes](State-Ownership-and-Lifetimes), and [Storage Backends and
Capabilities](Storage-Backends-and-Capabilities).

## Security boundary

OpenAPI is intentionally stricter than “let the model call a URL”:

- the specification is local and the base URL is explicit host configuration;
- HTTPS is the default, with narrowly scoped localhost HTTP only for development;
- private/local targets need `allow_private_network: true`; validated DNS
  addresses are pinned for the request and redirects are not followed;
- timeouts, response bytes and accepted headers are bounded;
- bearer credentials and OAuth client-credentials tokens are host-owned,
  kept in memory, and never placed in events or model context; and
- writes/destructive methods stay hidden or confirmation-gated until policy
  explicitly permits them.

OAuth client credentials take the token endpoint from the selected OpenAPI
`securitySchemes` flow unless the host explicitly supplies `token_url`. The
token request follows the same HTTPS, private-network and no-redirect rules as
the API call. This authentication mechanism belongs to OpenAPI; it must not be
copied to an MCP provider configuration.

See [Network Security](Network-Security), [Credentials and
Secrets](Credentials-and-Secrets), and [Tool Authority](Tool-Authority).

## Source home

- [OpenAPI provider implementation](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/openapi)
- [Host provider configuration](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/host)
- [Provider/tool-view composition](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/tooling)
- [OpenAPI provider documentation and examples](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-openapi-tool-provider.md)
