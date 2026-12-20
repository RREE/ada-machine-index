# Ada-Machine Index

Alire index for [Ada-Machine](https://github.com/ThyMYthOS/ada-machine) crates.

## Usage

To use the Ada-Machine index in your projects, run:

```sh
alr index --add=git+https://github.com/RREE/ada-machine-index --name=ada_machine
```

## Publishing

A private index is an Alire crate index that is not the community index.
See the official Alire documentation about [private
indexes](https://github.com/alire-project/alire/blob/master/doc/private-crates.md).

To publish a release to this index, run `alr publish --for-private-index` in
the crate repository:

```sh
alr publish --for-private-index
```

The command checks the release and writes the manifest to
`alire/releases/<crate>-<version>.toml`. It does not open a pull request.
Copy the manifest to `index/<shelf>/<crate>/<crate>-<version>.toml`, where
`<shelf>` is the first two letters of the crate name. Then open a pull request
against the [RREE/ada-machine-index](https://github.com/RREE/ada-machine-index)
repository.

For example, for crate `machine` version `0.1.0-dev`, copy
`alire/releases/machine-0.1.0-dev.toml` to
`index/ma/machine/machine-0.1.0-dev.toml`. Then open a pull request against
`RREE/ada-machine-index`.
