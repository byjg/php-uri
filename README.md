---
sidebar_key: uri
sidebar_category: http-apis
tags: [php, http]
---

# PSR-7 URI Implementation

A PSR-7 URI that also works as a connection string: the object behind the `mysql://`, `amqp://` or `s3://` URIs of the ByJG components.

[![Sponsor](https://img.shields.io/badge/Sponsor-%23ea4aaa?logo=githubsponsors&logoColor=white&labelColor=0d1117)](https://github.com/sponsors/byjg)
[![Build Status](https://github.com/byjg/php-uri/actions/workflows/phpunit.yml/badge.svg?branch=master)](https://github.com/byjg/php-uri/actions/workflows/phpunit.yml)
[![Opensource ByJG](https://img.shields.io/badge/opensource-byjg-success.svg)](https://opensource.byjg.com)
[![Install MCP Server](https://img.shields.io/badge/Install-MCP_Server-8A2BE2?logo=modelcontextprotocol&logoColor=white)](https://opensource.byjg.com/docs/ai/mcpserver-byjg-docs/)
[![GitHub source](https://img.shields.io/badge/Github-source-informational?logo=github)](https://github.com/byjg/php-uri/)
[![GitHub license](https://img.shields.io/github/license/byjg/php-uri.svg)](https://opensource.byjg.com/license/)
[![GitHub release](https://img.shields.io/github/release/byjg/php-uri.svg)](https://github.com/byjg/php-uri/releases/)

## Why

Connection strings look like URIs, but a strict PSR-7 implementation mangles them: it cannot
represent a host and port without a scheme (`kafka:9092`), and it percent-encodes the path, which a
driver reads as a name (a file, a database). Passwords with special characters need encoding by hand.

This URI keeps what a connection string needs, and adds what PSR-7 leaves out:

```php
$uri = Uri::getInstance('mysql://user:p%40ss@db:3306/shop?charset=utf8');

$uri->getPassword();             // "p@ss", decoded
$uri->getQueryPart('charset');   // "utf8"
$uri->withQueryKeyValue('timeout', '5');
```

The same class reads the connection strings of the ByJG components (databases, NoSQL
stores, message queues, mail, HTTP), so a connection is always configured the same way.

## Features

* Implements [PSR-7 UriInterface](https://github.com/php-fig/http-message/blob/master/src/UriInterface.php), with deliberate
  differences for connection strings (see [PSR-7 differences](#psr-7-differences))
* Implements the [PSR-17](https://www.php-fig.org/psr/psr-17/) `UriFactoryInterface` (`UriFactory`)
* Includes additional utility methods via CustomUriInterface
* Supports RFC3986 URI specification
* Type-safe implementation with PHP 8 attributes and strict typing
* Immutable class design pattern

## PSR-7 differences

The URI is also used for connection strings (`mysql://host:3306/db`, `h:9092`), so some PSR-7 rules are not followed:

* **A URI without a scheme is a host, not a relative path, and is written without `//`.** `new Uri('h:9092')` is read
  as host `h` and port `9092` and written back as `h:9092`, not `//h:9092`; `foo/bar` is host `foo` and path `/bar`.
  A URI with a scheme always has `//` after it, even without a host (`sqlite:///tmp/db`).
* **`getPath()` returns the path as given, not percent-encoded**, since the drivers read it as a name
  (`sqlite:///tmp/my db.sqlite` has the path `/tmp/my db.sqlite`).
* **`withUserInfo()` takes the user and the password as they are**, not encoded, so a password with `%41` keeps it.

The standard port of `http` (80) and `https` (443) is left out, as PSR-7 requires: `https://host:443` has the port
`null` and is written `https://host`. The port of any other scheme is kept (`mysql://db:3306`).

## URI Encoding Behavior

PSR-7 asks for URIs compliant with RFC 3986. This library encodes the parts a connection string needs
encoded: the user name and the password (`rawurlencode()`, so a `:`, `@` or `&` in them is safe) and each key and
value of the query. The path and the fragment are kept as given, not percent-encoded (see "PSR-7 differences"
above). This applies to both creating a new instance and the string representation.

Examples:

```php
// Creating a URI with special characters in the password
$uri = \ByJG\Util\Uri::getInstance("https://user:pa&@host");
print((string)$uri); // Will print "https://user:pa%26@host"

// Creating a URI with already encoded characters
$uri = \ByJG\Util\Uri::getInstance("https://user:pa%26@host");
print((string)$uri); // Will print "https://user:pa%26@host"

// Using withUserInfo with unencoded password
$uri = \ByJG\Util\Uri::getInstance("https://host")
    ->withUserInfo("user", "pa&");
print((string)$uri); // Will print "https://user:pa%26@host"

// Using withUserInfo with already encoded password
$uri = \ByJG\Util\Uri::getInstance("https://host")
    ->withUserInfo("user", "pa%26");
print((string)$uri); // Will print "https://user:pa%2526@host"

// The username is decoded by getUsername() and encoded in the string form, like the password
$uri = \ByJG\Util\Uri::getInstance("https://email@host.com:pass@host");
print($uri->getUsername()); // Will print "email@host.com"
print((string)$uri); // Will print "https://email%40host.com:pass@host"
```

## Additional Methods

This implementation extends PSR-7 UriInterface with the following additional methods through `\ByJG\Util\CustomUriInterface`:

| Method                                                                         | Description                           |
|--------------------------------------------------------------------------------|---------------------------------------|
| `getUsername(): ?string`                                                       | Get the decoded username of the URI   |
| `getPassword(): ?string`                                                       | Get the decoded password of the URI   |
| `getQueryPart(string $key): ?string`                                           | Get a specific query parameter by key |
| `getQueryParts(string $key): array`                                            | Get every value of a query parameter  |
| `withQueryKeyValue(string $key, string $value, bool $isEncoded = false): self` | Add or update a query parameter       |
| `hasQueryKey(string $key): bool`                                               | Check if a query parameter exists     |

## Static Factory Methods

The class provides convenient static factory methods:

```php
// Create from string
$uri = Uri::getInstance("https://example.com/path?query=value#fragment");

// Create from another UriInterface
$uri2 = Uri::getInstance($uri);
```

Code that receives a PSR-17 `UriFactoryInterface` gets the same `Uri` from `UriFactory`:

```php
$uri = (new \ByJG\Util\UriFactory())->createUri("https://example.com/path");
```

## Documentation

- [Getting Started](docs/getting-started.md)
- [URI Encoding Behavior](docs/uri-encoding.md)
- [Additional Methods](docs/additional-methods.md)
- [PSR-7 Methods](docs/psr7-methods.md)
- [Factory Methods](docs/factory-methods.md)
- [Examples](docs/examples.md)

## Installation

```bash
composer require "byjg/uri"
```

## Running Tests

```bash
vendor/bin/phpunit
```

The PSR-7 and PSR-17 conformance suites, the ones other implementations run
([php-http/psr7-integration-tests](https://github.com/php-http/psr7-integration-tests) and
[http-interop/http-factory-tests](https://github.com/http-interop/http-factory-tests)), are part of
the run. The tests of the [PSR-7 differences](#psr-7-differences) are skipped with the reason
(`tests/Conformance/UriIntegrationTest.php`).

```bash
vendor/bin/phpunit --testsuite Conformance
```

----
[Open source ByJG](https://opensource.byjg.com)
