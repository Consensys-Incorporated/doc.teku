---
title: Use a configuration file
description: Specify options in the Teku configuration file.
sidebar_position: 1
---

# Use the Teku configuration file

To specify command line options in a file, use a YAML configuration file.

To specify the configuration file, use the [`--config-file`](../../reference/cli/index.md#config-file) option.

To override an option specified in the configuration file, either specify the same option on the command line or as an [environment variable](../../reference/cli/index.md#specify-options).
For options specified in more than one place, the order of precedence is command line, environment variable, configuration file.

:::note

The configuration file is used for node-level settings.
It is separate from the consensus-specification network configuration that you can supply with
[`--network`](../../reference/cli/index.md#network).

:::

## YAML specification

The configuration file must be a valid YAML file composed of key/value pairs. Each key is the corresponding command line option name without the leading dashes (`--`).

Values must conform to YAML specifications for strings, numbers, arrays, and booleans. Specific differences between the command line and the YAML file format are:

- Comma-separated lists on the command line are string arrays in the YAML file.
- Enclose all string values (including but not limited to file paths, hexadecimal numbers, URLs) in quotes.

:::tip

The [command line reference](../../reference/cli/index.md) includes configuration file examples for each option.

:::

```yaml title="Sample YAML configuration file"
# network
network: "hoodi"

# p2p
p2p-enabled: true
p2p-port: 9000

# validators
validator-keys: "/Users/me/node/hoodi/validator/keys:/Users/me/node/hoodi/validator/passwords"
validators-graffiti: "Teku validator"

# execution client
ee-endpoint: "http://localhost:8551"

# metrics
metrics-enabled: true
metrics-categories: ["BEACON", "LIBP2P", "NETWORK"]

# database
data-path: "/Users/me/tekudata"
data-storage-mode: "archive"

# rest api
rest-api-port: 5051
rest-api-docs-enabled: true
rest-api-enabled: true

# logging
log-include-validator-duties-enabled: true
```

## Stable and experimental options

Teku has two kinds of options: stable and experimental.
Teku treats an option as stable or experimental whether you set it on the command line, as an
environment variable, or in the configuration file.

### Stable options

Stable options are the options listed in the [command line reference](../../reference/cli/index.md).
They don't change or get removed without a deprecation notice:

1. A release announces the upcoming change as a breaking change in the [release notes](https://github.com/Consensys-Incorporated/teku/releases).
1. The change happens no earlier than the next release.
   Sometimes Teku keeps a deprecated option for longer.

Check the release notes before you upgrade so you can update your configuration in time.

### Experimental options

Experimental options start with `--X` on the command line (for example, `--Xexample-option`), or
with `X` in the configuration file.
They enable features that are still in development or are meant for testing and debugging.

:::warning

Don't use experimental options unless you know what they do and accept the risk.

- They aren't documented in the command line reference.
- They can be renamed, change behavior, or be removed in any release, without a deprecation notice.
- They stop Teku from starting if you still set them on the command line or in the configuration
  file after a release removes them.

:::

When an experimental feature is ready, Teku promotes it to a stable option and documents it
in the command line reference.
If you use experimental options, review your configuration against the release notes on every
upgrade.
