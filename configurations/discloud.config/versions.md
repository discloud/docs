---
description: >-
  Altere a versão da linguagem da sua aplicação sempre que necessário, das
  versões mais antigas às mais recentes.
icon: code-fork
---

# Versões

## ⚙️ Configurando a versão

Defina a versão do runtime no [`discloud.config`](./) com `VERSION=`:

```properties
# ...
VERSION=latest
# ...
```

Use um valor da lista abaixo (conforme a linguagem do projeto).

{% hint style="info" %}
Se não tiver certeza, use `latest` (estável recomendada) ou a **versão padrão** indicada em cada runtime. `legacy` aponta para uma versão LTS/estável mais antiga. Em Node.js, `lts` e `current` também são aliases válidos.
{% endhint %}

{% hint style="success" %}
Pacotes de sistema (APT) não precisam mais da versão `suja`: use a opção [`APT=`](apt.md) no `discloud.config`.
{% endhint %}

***

## 📑 Versões disponíveis

### 🟨 JavaScript / TypeScript (Node.js)

Padrão: **`22`**. Alias `legacy` → `20`.

| Versão           | Informação                        |
| ---------------- | --------------------------------- |
| `latest` / `lts` | Node.js LTS estável (recomendada) |
| `current`        | Canal _current_ do Node.js        |
| `24`             | Node.js 24.x                      |
| `23`             | Node.js 23.x                      |
| `22`             | Node.js 22.x (padrão)             |
| `21`             | Node.js 21.x                      |
| `20`             | Node.js 20.x                      |
| `19`             | Node.js 19.x                      |
| `18`             | Node.js 18.x                      |
| `16`             | Node.js 16.x                      |
| `14`             | Node.js 14.x                      |
| `legacy`         | Alias para a LTS antiga (`20`)    |

TypeScript usa o mesmo runtime Node.js.

### 🟠 Bun

Padrão: **`1.2`**. Alias `legacy` → `1.0`.

| Versão   | Informação       |
| -------- | ---------------- |
| `latest` | Última estável   |
| `1.2`    | Bun 1.2 (padrão) |
| `1.1`    | Bun 1.1          |
| `1.0`    | Bun 1.0          |
| `legacy` | Alias para `1.0` |

### 🦕 Deno

Padrão: **`2.2`**. Alias `legacy` → `1.46`.

| Versão   | Informação        |
| -------- | ----------------- |
| `latest` | Última estável    |
| `2.2`    | Deno 2.2 (padrão) |
| `2.1`    | Deno 2.1          |
| `2.0`    | Deno 2.0          |
| `1.46`   | Deno 1.46         |
| `1.45`   | Deno 1.45         |
| `1.44`   | Deno 1.44         |
| `1.40`   | Deno 1.40         |
| `legacy` | Alias para `1.46` |

### 🐍 Python

Padrão: **`3.13`**. Alias `legacy` → `3.11`.

| Versão   | Informação           |
| -------- | -------------------- |
| `latest` | Última estável       |
| `3.14`   | Python 3.14          |
| `3.13`   | Python 3.13 (padrão) |
| `3.12`   | Python 3.12          |
| `3.11`   | Python 3.11          |
| `3.10`   | Python 3.10          |
| `3.9`    | Python 3.9           |
| `3.8`    | Python 3.8           |
| `3.7`    | Python 3.7           |
| `legacy` | Alias para `3.11`    |

### ☕ Java

Padrão: **`21`**. Alias `legacy` → `17`.

| Versão   | Informação           |
| -------- | -------------------- |
| `latest` | Última estável (25)  |
| `25`     | Java 25              |
| `21`     | Java 21 LTS (padrão) |
| `17`     | Java 17 LTS          |
| `11`     | Java 11 LTS          |
| `8`      | Java 8               |
| `legacy` | Alias para `17`      |

### 💎 Ruby

Padrão: **`3.4`**. Alias `legacy` → `3.2`.

| Versão   | Informação        |
| -------- | ----------------- |
| `latest` | Última estável    |
| `3.5`    | Ruby 3.5          |
| `3.4`    | Ruby 3.4 (padrão) |
| `3.3`    | Ruby 3.3          |
| `3.2`    | Ruby 3.2          |
| `3.1`    | Ruby 3.1          |
| `3.0`    | Ruby 3.0          |
| `legacy` | Alias para `3.2`  |

### 🐹 Go

Padrão: **`1.24`**. Alias `legacy` → `1.22`.

| Versão   | Informação        |
| -------- | ----------------- |
| `latest` | Última estável    |
| `1.26`   | Go 1.26           |
| `1.25`   | Go 1.25           |
| `1.24`   | Go 1.24 (padrão)  |
| `1.23`   | Go 1.23           |
| `1.22`   | Go 1.22           |
| `1.21`   | Go 1.21           |
| `1.20`   | Go 1.20           |
| `legacy` | Alias para `1.22` |

### 🐘 PHP

Padrão: **`8.4`**. Alias `legacy` → `8.2`.

| Versão   | Informação       |
| -------- | ---------------- |
| `latest` | Última estável   |
| `8.5`    | PHP 8.5          |
| `8.4`    | PHP 8.4 (padrão) |
| `8.3`    | PHP 8.3          |
| `8.2`    | PHP 8.2          |
| `8.1`    | PHP 8.1          |
| `8.0`    | PHP 8.0          |
| `7.4`    | PHP 7.4          |
| `7.3`    | PHP 7.3          |
| `legacy` | Alias para `8.2` |

### 🦀 Rust

Padrão: **`1.87`**. Alias `legacy` → `1.85`.

| Versão   | Informação         |
| -------- | ------------------ |
| `latest` | Última estável     |
| `1.87`   | Rust 1.87 (padrão) |
| `1.86`   | Rust 1.86          |
| `1.85`   | Rust 1.85          |
| `1.84`   | Rust 1.84          |
| `1.83`   | Rust 1.83          |
| `1.82`   | Rust 1.82          |
| `1.81`   | Rust 1.81          |
| `1.80`   | Rust 1.80          |
| `1.75`   | Rust 1.75          |
| `1.70`   | Rust 1.70          |
| `legacy` | Alias para `1.85`  |

### 🟣 .NET

Padrão: **`10.0`**. Alias `legacy` → `8.0`.

| Versão   | Informação       |
| -------- | ---------------- |
| `latest` | Última estável   |
| `10.0`   | .NET 10 (padrão) |
| `9.0`    | .NET 9           |
| `8.0`    | .NET 8           |
| `7.0`    | .NET 7           |
| `6.0`    | .NET 6           |
| `legacy` | Alias para `8.0` |

### 💧 Elixir

Padrão: **`1.18`**. Alias `legacy` → `1.16`.

| Versão   | Informação           |
| -------- | -------------------- |
| `latest` | Última estável       |
| `1.19`   | Elixir 1.19          |
| `1.18`   | Elixir 1.18 (padrão) |
| `1.17`   | Elixir 1.17          |
| `1.16`   | Elixir 1.16          |
| `1.15`   | Elixir 1.15          |
| `1.14`   | Elixir 1.14          |
| `1.13`   | Elixir 1.13          |
| `1.12`   | Elixir 1.12          |
| `legacy` | Alias para `1.16`    |

### ⚙️ C++

Padrão: **`17`** (padrão da linguagem). Alias `legacy` → `14`.

| Versão   | Informação              |
| -------- | ----------------------- |
| `latest` | Último padrão suportado |
| `23`     | C++23                   |
| `20`     | C++20                   |
| `17`     | C++17 (padrão)          |
| `14`     | C++14                   |
| `11`     | C++11                   |
| `legacy` | Alias para `14`         |

***

## 🧭 Dicas

* Prefira uma versão **explícita** (`22`, `3.13`, `8.4`, …) em produção para builds reproduzíveis.
* Se a versão pedida não existir exatamente, a plataforma pode escolher a mais próxima disponível no mesmo major.
* Sites e bots usam o mesmo catálogo de runtimes.
* Para ambiente sem runtime gerenciado, use um [`Dockerfile`](../dockerfile.md) próprio.
