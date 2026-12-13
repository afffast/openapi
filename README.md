<p align="center">
  <a href="https://afffast.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://www.afffast.com/brand/afffast-logo-dark.svg">
      <img src="https://www.afffast.com/brand/afffast-logo.svg" alt="AffFast" width="260" height="60">
    </picture>
  </a>
</p>

<h1 align="center">AffFast OpenAPI</h1>

<p align="center">
  The OpenAPI 3.1 description of the AffFast API. Use it to generate a client, to import the API into a tool, or to give an AI agent the full contract.
</p>

<p align="center">
  <a href="https://github.com/afffast/openapi/actions/workflows/ci.yml"><img src="https://github.com/afffast/openapi/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-107a5a" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/OpenAPI-3.1-107a5a" alt="OpenAPI 3.1">
</p>

<p align="center">
  <a href="https://docs.afffast.com/reference"><b>API reference</b></a> ·
  <a href="https://docs.afffast.com/docs/quickstart">Quickstart</a> ·
  <a href="https://docs.afffast.com/docs/versioning">Versioning</a> ·
  <a href="https://afffast.com">Website</a>
</p>

---

AffFast collects the conversions, clicks, programs and payouts of all your affiliate networks in one API. This repository has the description of that API in one file:

```text
openapi/openapi.yaml
```

The file has each operation with its scopes, its parameters, its request and response bodies and its errors.

## Use it

**Raw URL** (for tools that import a URL):

```text
https://raw.githubusercontent.com/afffast/openapi/main/openapi/openapi.yaml
```

**Generate a client.** For example, with [openapi-ts](https://heyapi.dev) for TypeScript or [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) for Go:

```sh
npx @hey-api/openapi-ts -i https://raw.githubusercontent.com/afffast/openapi/main/openapi/openapi.yaml -o src/afffast
```

**Import it** into Postman, Insomnia, Bruno or a similar API tool to try the API.

**Give it to an AI agent.** For agents, the [AffFast skill](https://github.com/afffast/skills) and the [MCP server](https://docs.afffast.com/docs/mcp) are often a better fit: they give the agent the rules of the API, not only the shapes.

## The API in short

| Topic          | Rule                                                                                                |
| -------------- | --------------------------------------------------------------------------------------------------- |
| Base URL       | `https://api.afffast.com/v1`                                                                        |
| Authentication | `Authorization: Bearer sk_...` (an API key of one workspace), or OAuth 2.0 for apps                 |
| Versions       | Send the dated `Api-Version` header. The `info.version` of the file is the newest version.          |
| Lists          | A list envelope with `data` and `has_more`. Use `starting_after` and `ending_before` to read pages. |
| Errors         | An error envelope with `type`, `code`, `message`, `doc_url` and `request_id`                        |
| Writes         | Send an `Idempotency-Key` header to retry a write safely                                            |
| Rate limits    | The `ratelimit-*` headers show the limit and the time to wait                                       |

The [docs](https://docs.afffast.com) explain each topic. The [API reference](https://docs.afffast.com/reference) shows the same file as pages.

## Updates

AffFast makes this file from its API source. Each change of the public API updates this repository. A breaking change gets a new dated `Api-Version`. The [changelog](https://docs.afffast.com/docs/changelog) lists the changes.

## Contributing and security

This repository is a mirror. Do not change `openapi/openapi.yaml` in a pull request. To report a wrong or missing description, open an issue. Read [CONTRIBUTING](https://github.com/afffast/.github/blob/main/CONTRIBUTING.md) and the [security policy](https://github.com/afffast/.github/blob/main/SECURITY.md).

## License

[MIT](LICENSE) © AffFast. The license covers this description of the API. It does not give access to the AffFast service. The [terms](https://www.afffast.com/terms) apply to the use of the API.
