---
description: Repair or create slashing protection files so validators can't sign before a given slot.
sidebar_position: 2
---

# Repair slashing protection files

Use [`teku slashing-protection repair`][repair-cli] to fix damaged [slashing protection] files.
A file is damaged if it's empty, can't be read, or is missing a value, and valid otherwise.
`repair` writes a minimum slot, called the repair slot, into each file it updates.
The validator then can't sign a block or attestation from before that slot.
That protects the validator when Teku has no reliable record of what the validator has already
signed.
By default, the repair slot is the current slot plus one epoch, so your validators miss at most one
epoch of duties.
With [`--update-all-enabled`](#update-all-files-and-create-missing-ones), `repair` also creates
files that are missing.

`repair` reads the `<validator-pubkey>.yml` files in the `slashprotection` directory under the
validator client data directory.
It ignores files whose name isn't a validator public key.

Use `repair` to:

- Fix a slashing protection file that's empty or can't be read, which makes Teku refuse to sign for
  that validator.
- Protect validator keys you moved to Teku without their slashing protection data, if you can't
  [import a slashing protection file].
- Stop your validators from signing anything before a given slot, for example after you restore a
  backup.

:::warning

Teku treats a validator key with no slashing protection file as never having signed anything.
Teku then signs any block or attestation for that key.
If you moved keys without their slashing protection data, add them to the Teku configuration.
Run `repair` with [`--update-all-enabled`](#update-all-files-and-create-missing-ones) before you
start the validator client.

:::

## Prerequisites

- Stop Teku, or the validator client if you run it separately.
  A running validator client caches its slashing protection records and overwrites the repaired
  files.
- Make sure your validators aren't running anywhere else.
  `repair` only updates the slashing protection files on this machine, so it can't stop another
  machine from signing with the same keys.
- Use the same configuration as the node you're repairing.
  Pass it with [`--config-file`][config-file] so `repair` uses that network, data path, and
  validator keys.

:::caution

If you don't specify `--network`, the default is `mainnet`.
Teku stops the repair if a file has a [`genesisValidatorsRoot`][file-format] from another network.
Teku doesn't check damaged files, or files without a `genesisValidatorsRoot`.
For those files, a testnet validator repaired without its network gets mainnet's current slot.
That slot can be years ahead of the testnet, so your validator can't sign until the testnet
reaches it.

:::

## Check files without updating them

Use [`--check-only-enabled`][check-only] to see what `repair` would change without changing
anything:

```bash
teku slashing-protection repair --config-file=/home/me/me_node/config.yaml --check-only-enabled
```

Teku lists the files it can't read, and the validator keys that have no slashing protection file:

```text
Found 2 validator keys from keystores given by --validator-keys
a3a32b0f...7e4a9b: no slashing protection record
1 validator key has no slashing protection record, so the validator client will treat it as never having signed. --update-all-enabled would create the missing record.
Updates have been skipped as --check-only-enabled was set.
```

See [Where `repair` finds validator keys](#where-repair-finds-validator-keys).

## Repair damaged files

1. Run `repair` with the configuration file of your node:

   ```bash
   teku slashing-protection repair --config-file=/home/me/me_node/config.yaml
   ```

   Teku rewrites files that are empty, can't be read, or are missing a value.
   Rewritten files don't keep their `genesisValidatorsRoot`.
   Teku adds it again the next time the validator signs.
   `repair` doesn't change valid files.

   Teku displays the repair slot and its epoch, and asks you to confirm:

   ```text
   Computed hoodi slot 4337768, which will set attestation source/target to epoch 135555
   b89bebc6...874a0b: Incomplete or invalid slashing protection data

   REMINDER! If the validator is running, you should not be updating slashing protection records.
   block slot -> 4337768
   attestation source/target -> 135555
   Are you sure you wish to continue (yes/no)?
   ```

   The output names the two values Teku writes to each rewritten file:

   - `block slot` is the repair slot.
     Teku writes it to `lastSignedBlockSlot`.
   - `attestation source/target` is the epoch of the repair slot.
     Teku writes it to `lastSignedAttestationSourceEpoch` and `lastSignedAttestationTargetEpoch`.

1. Type `yes` to update the files.
   Any other answer cancels the repair without changing anything.

Teku also lists validator keys that have no slashing protection file.
It doesn't create files for them unless you set `--update-all-enabled`.
If the only issue is a validator key with no file, `repair` changes nothing and doesn't ask for
confirmation.
Use `--update-all-enabled` to create the missing file.

## Update all files and create missing ones

Without `--update-all-enabled`, `repair` doesn't create missing files.
Teku creates a validator's file the first time that validator signs.

Use [`--update-all-enabled`][update-all] to protect every validator up to the repair slot:

```bash
teku slashing-protection repair --config-file=/home/me/me_node/config.yaml --update-all-enabled
```

In addition to rewriting damaged files, Teku:

- Raises each value in a valid file that's lower than the repair slot or its epoch.
  Files keep their `genesisValidatorsRoot`.
- Creates a file for each [validator key it finds](#where-repair-finds-validator-keys) that has
  none.
  Created files have the same values as rewritten files, and no `genesisValidatorsRoot` until the
  validator next signs.
  If the `slashprotection` directory doesn't exist, Teku creates it, as long as it found at least
  one validator key.

The confirmation shows how many files Teku will create:

```text
All valid slashing protection files will also be updated.
2 new slashing protection records will be created for validator keys that don't have one.
block slot -> 4337768
attestation source/target -> 135555
Are you sure you wish to continue (yes/no)?
```

### Where `repair` finds validator keys

Teku finds validator keys in:

- Keystores imported with the [key manager API], in the `key-manager/local` directory under the
  validator client data directory.
- External signer keys imported with the key manager API, in the `key-manager/remote` directory
  under the validator client data directory.
- Keystores listed by [`--validator-keys`][validator-keys].
  Teku reads each keystore's public key without decrypting it.
  The password files must still exist, but Teku doesn't read them.
- Public keys listed by [`--validators-external-signer-public-keys`][external-signer-keys].

Teku displays how many keys it found in each place.

Teku doesn't check some keys, and lists them as not checked:

- External signer keys given as a URL, or with the `external-signer` keyword, because Teku doesn't
  fetch them.
- Keys in keystores or key manager files that Teku can't read, and invalid public keys.

Make sure those keys have slashing protection files, or [import a slashing protection file] for
them.

If Teku finds no validator keys, it doesn't check for missing files, and displays a message saying
so.

## Set the repair slot

Teku determines the current slot from the network's initial state, or from its genesis state if the
network has no initial state.
Use [`--slot`][slot] to set the repair slot yourself, for example on a network without an initial
or genesis state such as `minimal`:

```bash
teku slashing-protection repair --config-file=/home/me/me_node/config.yaml --slot=1234 --update-all-enabled
```

Choose a slot after your validators last signed anything, on any machine.
When you specify a slot, Teku doesn't check that existing files belong to the network, so check
the network yourself.

## Lower the repair slot values

`repair` can't lower values.
If the repair slot was too high, your validators can't sign until the network reaches that slot.

1. Stop Teku, or the validator client if you run it separately.
1. Edit the affected files by hand.
   Set the values to the last block and attestation each validator signed.
   See [Validator slashing protection file][file-format] for the file format.

<!-- links -->

[slashing protection]: ../../concepts/slashing-protection.md
[file-format]: ../../concepts/slashing-protection.md#validator-slashing-protection-file
[import a slashing protection file]: use-a-slashing-protection-file.md#import-a-slashing-protection-file
[key manager API]: https://ethereum.github.io/keymanager-APIs/
[repair-cli]: ../../reference/cli/subcommands/slashing-protection.md#repair
[check-only]: ../../reference/cli/subcommands/slashing-protection.md#check-only-enabled
[config-file]: ../../reference/cli/subcommands/slashing-protection.md#config-file-2
[update-all]: ../../reference/cli/subcommands/slashing-protection.md#update-all-enabled
[validator-keys]: ../../reference/cli/subcommands/slashing-protection.md#validator-keys
[external-signer-keys]: ../../reference/cli/subcommands/slashing-protection.md#validators-external-signer-public-keys
[slot]: ../../reference/cli/subcommands/slashing-protection.md#slot
