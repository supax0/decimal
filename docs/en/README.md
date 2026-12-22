<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# decimal

**Exact decimal numbers**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Decimal numbers of any length, stored exactly as written. Use them for money and for any quantity people write in decimal, where binary floating point would introduce rounding errors.

## Features

- Exact addition, subtraction and multiplication
- Division to a chosen number of decimal places
- Five rounding modes, including banker's rounding
- Trailing zeros are kept: 1.50 stays 1.50, and still equals 1.5

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add decimal
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `decimal` | `أعداد_عشرية` | The decimal type and its operations |

## Dependencies

Installed automatically: [bigint](https://github.com/supax0/bigint)

## License

[MIT](../../LICENSE)
