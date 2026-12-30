---
name: scalar-kotlin-sdk
description: "Kotlin SDK for Scalar API. Use when writing Kotlin code that calls Scalar API with the com.scalar.api package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Kotlin SDK

Generated Kotlin client for Scalar API, published as `com.scalar.api`. Use the generated client instead of hand-writing HTTP requests.

## Install

Add the dependency to your Gradle build:

```kotlin
implementation("com.scalar.api:scalar-kotlin:0.1.0") // x-release-please-version
```

Or declare it in your Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.scalar.api</groupId>
  <artifactId>scalar-kotlin</artifactId>
  <version>0.1.0</version> <!-- x-release-please-version -->
</dependency>
```

Or build the SDK from source, with JDK 21 installed:

```sh
./gradlew :scalar-kotlin:build
```

## Client setup and authentication

```kotlin
import com.scalar.api.client.ScalarClient
import com.scalar.api.client.okhttp.ScalarOkHttpClient

val client: ScalarClient =
    ScalarOkHttpClient.builder().bearerAuth(System.getenv("BEARER_AUTH")).build()
```

Pass credentials to the client builder's setters, or call `fromEnv()` to read them from JVM system properties and environment variables. `builder()` reads no credential from either.

- `bearerAuth` — Credential for the BearerAuth client option. `fromEnv()` reads the `scalar.bearerAuth` system property, else the `BEARER_AUTH` environment variable.
- `oAuth2` — Authorization code with PKCE (S256), for apps acting on behalf of a Scalar user. Each scope implies the weaker ones. `fromEnv()` reads the `scalar.oauthToken` system property, else the `SCALAR_OAUTH_TOKEN` environment variable.

## Calling operations

```kotlin
import com.scalar.api.client.ScalarClient
import com.scalar.api.client.okhttp.ScalarOkHttpClient
import com.scalar.api.models.registry.RegistryListAllApiDocumentsParams

val client: ScalarClient =
    ScalarOkHttpClient.builder().bearerAuth(System.getenv("BEARER_AUTH")).build()

val registry = client.registry().listAllApiDocuments(RegistryListAllApiDocumentsParams.none())

println(registry)
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

A non-success response throws a subclass of `ScalarServiceException`, chosen by the status:

| Status | Exception |
| --- | --- |
| 400 | `BadRequestException` |
| 401 | `UnauthorizedException` |
| 403 | `PermissionDeniedException` |
| 404 | `NotFoundException` |
| 409 | `ConflictException` |
| 422 | `UnprocessableEntityException` |
| 429 | `RateLimitException` |
| 5xx | `InternalServerException` |
| Any other | `UnexpectedStatusCodeException` |

Each one exposes `statusCode()`, `headers()`, and `body()`. The client retries a 408, 409, 429, or
5xx response, so its exception is thrown once the retries run out. Outside that hierarchy:

- `ScalarIoException` — the request could not be sent, or its response could not be read.
- `ScalarTimeoutException` — a subclass of `ScalarIoException`: a timeout the SDK set ran out, connecting, reading, writing, or for the whole request. Cancelling a call yourself never throws it.
- `ScalarInvalidDataException` — a response that does not match the expected type.
- `ScalarException` — the base class of every exception above.

```kotlin
import com.scalar.api.errors.ScalarServiceException
import com.scalar.api.models.registry.RegistryListAllApiDocumentsParams

try {
    val registry = client.registry().listAllApiDocuments(RegistryListAllApiDocumentsParams.none())
} catch (err: ScalarServiceException) {
    println("${err.statusCode()} ${err.body()}")
    throw err
}
```

## Requirements

- Java 8 or later
- Kotlin 1.8 or later, when calling the SDK from Kotlin

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, request options, retries and timeouts, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
