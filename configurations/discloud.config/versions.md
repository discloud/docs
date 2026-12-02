---
description: >-
  Change your application's language version whenever necessary, from older
  releases to the latest.
icon: code-fork
---

# Versions

## ⚙️ Setting the version

Set the runtime version in [`discloud.config`](./) with `VERSION=`:

```properties
# ...
VERSION=latest
# ...
```

Use a value from the lists below (for your project's language).

{% hint style="info" %}
If you're unsure, use `latest` (recommended stable) or the **default version** listed for each runtime. `legacy` points to an older stable/LTS release. For Node.js, `lts` and `current` are also valid aliases.
{% endhint %}

{% hint style="success" %}
You no longer need the old `suja` image for system packages: use [`APT=`](apt.md) in `discloud.config` instead.
{% endhint %}

***

## 📑 Available versions

### 🟨 JavaScript / TypeScript (Node.js)

Default: **`22`**. Alias `legacy` → `20`.

| Version          | Details                          |
| ---------------- | -------------------------------- |
| `latest` / `lts` | Stable Node.js LTS (recommended) |
| `current`        | Node.js _current_ channel        |
| `24`             | Node.js 24.x                     |
| `23`             | Node.js 23.x                     |
| `22`             | Node.js 22.x (default)           |
| `21`             | Node.js 21.x                     |
| `20`             | Node.js 20.x                     |
| `19`             | Node.js 19.x                     |
| `18`             | Node.js 18.x                     |
| `16`             | Node.js 16.x                     |
| `14`             | Node.js 14.x                     |
| `legacy`         | Alias for older LTS (`20`)       |

TypeScript uses the same Node.js runtime.

### 🟠 Bun

Default: **`1.2`**. Alias `legacy` → `1.0`.

| Version  | Details           |
| -------- | ----------------- |
| `latest` | Latest stable     |
| `1.2`    | Bun 1.2 (default) |
| `1.1`    | Bun 1.1           |
| `1.0`    | Bun 1.0           |
| `legacy` | Alias for `1.0`   |

### 🦕 Deno

Default: **`2.2`**. Alias `legacy` → `1.46`.

| Version  | Details            |
| -------- | ------------------ |
| `latest` | Latest stable      |
| `2.2`    | Deno 2.2 (default) |
| `2.1`    | Deno 2.1           |
| `2.0`    | Deno 2.0           |
| `1.46`   | Deno 1.46          |
| `1.45`   | Deno 1.45          |
| `1.44`   | Deno 1.44          |
| `1.40`   | Deno 1.40          |
| `legacy` | Alias for `1.46`   |

### 🐍 Python

Default: **`3.13`**. Alias `legacy` → `3.11`.

| Version  | Details               |
| -------- | --------------------- |
| `latest` | Latest stable         |
| `3.14`   | Python 3.14           |
| `3.13`   | Python 3.13 (default) |
| `3.12`   | Python 3.12           |
| `3.11`   | Python 3.11           |
| `3.10`   | Python 3.10           |
| `3.9`    | Python 3.9            |
| `3.8`    | Python 3.8            |
| `3.7`    | Python 3.7            |
| `legacy` | Alias for `3.11`      |

### ☕ Java

Default: **`21`**. Alias `legacy` → `17`.

| Version  | Details               |
| -------- | --------------------- |
| `latest` | Latest stable (25)    |
| `25`     | Java 25               |
| `21`     | Java 21 LTS (default) |
| `17`     | Java 17 LTS           |
| `11`     | Java 11 LTS           |
| `8`      | Java 8                |
| `legacy` | Alias for `17`        |

### 💎 Ruby

Default: **`3.4`**. Alias `legacy` → `3.2`.

| Version  | Details            |
| -------- | ------------------ |
| `latest` | Latest stable      |
| `3.5`    | Ruby 3.5           |
| `3.4`    | Ruby 3.4 (default) |
| `3.3`    | Ruby 3.3           |
| `3.2`    | Ruby 3.2           |
| `3.1`    | Ruby 3.1           |
| `3.0`    | Ruby 3.0           |
| `legacy` | Alias for `3.2`    |

### 🐹 Go

Default: **`1.24`**. Alias `legacy` → `1.22`.

| Version  | Details           |
| -------- | ----------------- |
| `latest` | Latest stable     |
| `1.26`   | Go 1.26           |
| `1.25`   | Go 1.25           |
| `1.24`   | Go 1.24 (default) |
| `1.23`   | Go 1.23           |
| `1.22`   | Go 1.22           |
| `1.21`   | Go 1.21           |
| `1.20`   | Go 1.20           |
| `legacy` | Alias for `1.22`  |

### 🐘 PHP

Default: **`8.4`**. Alias `legacy` → `8.2`.

| Version  | Details           |
| -------- | ----------------- |
| `latest` | Latest stable     |
| `8.5`    | PHP 8.5           |
| `8.4`    | PHP 8.4 (default) |
| `8.3`    | PHP 8.3           |
| `8.2`    | PHP 8.2           |
| `8.1`    | PHP 8.1           |
| `8.0`    | PHP 8.0           |
| `7.4`    | PHP 7.4           |
| `7.3`    | PHP 7.3           |
| `legacy` | Alias for `8.2`   |

### 🦀 Rust

Default: **`1.87`**. Alias `legacy` → `1.85`.

| Version  | Details             |
| -------- | ------------------- |
| `latest` | Latest stable       |
| `1.87`   | Rust 1.87 (default) |
| `1.86`   | Rust 1.86           |
| `1.85`   | Rust 1.85           |
| `1.84`   | Rust 1.84           |
| `1.83`   | Rust 1.83           |
| `1.82`   | Rust 1.82           |
| `1.81`   | Rust 1.81           |
| `1.80`   | Rust 1.80           |
| `1.75`   | Rust 1.75           |
| `1.70`   | Rust 1.70           |
| `legacy` | Alias for `1.85`    |

### 🟣 .NET

Default: **`10.0`**. Alias `legacy` → `8.0`.

| Version  | Details           |
| -------- | ----------------- |
| `latest` | Latest stable     |
| `10.0`   | .NET 10 (default) |
| `9.0`    | .NET 9            |
| `8.0`    | .NET 8            |
| `7.0`    | .NET 7            |
| `6.0`    | .NET 6            |
| `legacy` | Alias for `8.0`   |

### 💧 Elixir

Default: **`1.18`**. Alias `legacy` → `1.16`.

| Version  | Details               |
| -------- | --------------------- |
| `latest` | Latest stable         |
| `1.19`   | Elixir 1.19           |
| `1.18`   | Elixir 1.18 (default) |
| `1.17`   | Elixir 1.17           |
| `1.16`   | Elixir 1.16           |
| `1.15`   | Elixir 1.15           |
| `1.14`   | Elixir 1.14           |
| `1.13`   | Elixir 1.13           |
| `1.12`   | Elixir 1.12           |
| `legacy` | Alias for `1.16`      |

### ⚙️ C++

Default: **`17`** (language standard). Alias `legacy` → `14`.

| Version  | Details                   |
| -------- | ------------------------- |
| `latest` | Newest supported standard |
| `23`     | C++23                     |
| `20`     | C++20                     |
| `17`     | C++17 (default)           |
| `14`     | C++14                     |
| `11`     | C++11                     |
| `legacy` | Alias for `14`            |

***

## 🧭 Tips

* Prefer an **explicit** version (`22`, `3.13`, `8.4`, …) in production for reproducible builds.
* If the requested version is not an exact match, the platform may pick the closest available release in the same major.
* Sites and bots share the same runtime catalog.
* For a fully custom environment, use your own [`Dockerfile`](../dockerfile.md).
