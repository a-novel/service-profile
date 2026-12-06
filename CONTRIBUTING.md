# Contributing to service-profile

Profile owns each user's **public profile**: a username and a picture. It serves one public REST API (`cmd/rest`), which checks each caller's access token with [JSON Keys](https://github.com/a-novel/service-json-keys).

This document covers what is specific to the Profile service. The [README](./README.md) covers deploying and calling it. The [developer guide](https://a-novel-kit.github.io/stack/) sets up the platform, and [Services](https://a-novel-kit.github.io/stack/architecture/services) explains the layers every service shares.

---

## Shared practices

The service follows the practices every A-Novel service shares. Read the page for the part you change:

| You change                         | Read                                                                         |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| Go code in any layer               | [Go services](https://a-novel-kit.github.io/stack/practices/go-services)     |
| Go tests                           | [Go testing](https://a-novel-kit.github.io/stack/practices/go-testing)       |
| A DAO query                        | [SQL](https://a-novel-kit.github.io/stack/practices/sql)                     |
| A migration                        | [Migrations](https://a-novel-kit.github.io/stack/practices/migrations)       |
| `openapi.yaml`                     | [REST API](https://a-novel-kit.github.io/stack/practices/rest-api)           |
| `pkg/js`                           | [JavaScript client](https://a-novel-kit.github.io/stack/practices/js-client) |
| A Dockerfile or the database image | [Containers](https://a-novel-kit.github.io/stack/practices/containers)       |
| A compose file in `builds/`        | [Compose](https://a-novel-kit.github.io/stack/practices/compose)             |

A change reaches `master` through a [pull request](https://a-novel-kit.github.io/stack/process/pull-requests).

---

## Quick local interactions

Start the server, then load the ports the `a-novel` daemon gave it into your shell:

```bash
a-novel run start service-profile/rest
eval "$(a-novel run env service-profile)"
```

Check that it answers:

```bash
# Liveness
curl "http://localhost:${REST_PORT}/v1/ping"

# Dependency check (Postgres and JSON Keys)
curl "http://localhost:${REST_PORT}/v1/healthcheck"
```

The routes are described in [`openapi.yaml`](./openapi.yaml).

---

## Service-specific concepts

### Who reads and writes a profile

A profile is public: any caller holding an access token reads any profile by its ID, an anonymous token included. Only its owner writes it, since every write route acts on the caller's own profile. [`internal/config/permissions.config.yaml`](./internal/config/permissions.config.yaml) grants `profile:read` to `auth:anon` and `profile:write` to `auth:user`. A profile exists from its owner's first write, which creates it.

A profile never names the user who owns it. The `profiles` table keeps the owner's `user_id`, and no response carries it, so a reader cannot trace a profile back to an account.

### Pictures

A picture is a still WebP or a JPEG that decodes whole into a square, at most 512 pixels a side and 256 KiB. [`internal/core/profilePictureUpdate.go`](./internal/core/profilePictureUpdate.go) holds the rule, and the schema caps the size too.

A picture's version is when it last changed. The picture route sends it as a strong `ETag` with `Cache-Control: no-cache`, so a cache revalidates the picture on every use. The platforms cache it for good under a URL that names the version.

### Transactions

Each profile operation writes once, so none of them takes a `transaction.Transactor`. An operation that comes to write several rows runs them in one transaction, as [Go services](https://a-novel-kit.github.io/stack/practices/go-services) describes.

---

## Code license

The copyrightable source code that the Licensor owns in this repository is released under [RPL-1.5](LICENSE). [NOTICE.md](NOTICE.md) names the Licensor and holds the License Notice and the licensing history.

## Contributor agreement

Before submitting a contribution for inclusion in an official A-Novel repository, review the [Contributor License Agreement](CLA.md). The Project Owner may require a signed individual or corporate agreement before accepting the contribution. A pull request, a checkbox or a signed-off commit does not replace that signature.

If you developed the contribution for an employer or a client, or it includes third-party material, make sure you may grant the rights in the agreement, and disclose any third-party license terms.

The agreement gives the Project Owner additional rights over accepted contributions, including proprietary relicensing where lawful. It changes neither the RPL-1.5 license of public releases nor anything for the maintainers of independent forks who have not signed it.

## Submitting changes

1. Open an issue or pull request describing the proposed change.
2. Identify any incorporated third-party material and its license notices.
3. When asked, sign the agreement and identify your GitHub account, the repository and the pull request or commit it covers.
4. Keep existing copyright and license notices intact.

The Project Owner records signatures and matches them to accepted pull requests or commits. GitHub neither executes nor validates the agreement.

---

## Questions?

[Open an issue](https://github.com/a-novel/service-profile/issues) with logs and environment details.
