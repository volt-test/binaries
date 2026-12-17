# VoltTest Binaries

Pre-compiled binaries of the VoltTest engine, the command-line program that runs VoltTest load tests.

Most people don't need to download anything from here: the [VoltTest PHP SDK](https://github.com/volt-test/php-sdk) downloads the version it needs the first time you run a test. See the [PHP SDK documentation](https://php.volt-test.com).

## Platforms

| Platform | File |
|---|---|
| Linux, AMD64 | `volt-test-linux-amd64` |
| Linux, ARM64 | `volt-test-linux-arm64` (from v1.0.0) |
| macOS, Apple silicon | `volt-test-darwin-arm64` |
| macOS, Intel | `volt-test-darwin-amd64` |
| Windows, AMD64 | `volt-test-windows-amd64.exe` |

## Downloading a binary yourself

Pick a version on the [releases page](https://github.com/volt-test/binaries/releases). On macOS and Linux, make the file executable after the download:

```sh
curl -fL -o volt-test https://github.com/volt-test/binaries/releases/download/v2.0.0-preview.1/volt-test-darwin-arm64
chmod +x volt-test
./volt-test --version
```

The binaries are not code-signed or notarized yet, so macOS can block a file downloaded with a browser, and Windows can show a warning. On macOS, download with `curl` as above.

To check a download, compare its SHA-256 with the digest GitHub shows next to the file on the release page, from v1.1.0 on (`shasum -a 256 volt-test` on macOS, `sha256sum volt-test` on Linux).

## Previews

Releases marked **Pre-release**, such as `v2.0.0-preview.1`, are for trying the next version. They are not for production use, and their formats can change before the final release. The PHP SDK 1.x does not download them.

[Running the engine](https://github.com/volt-test/contract/blob/main/docs/running-the-engine.md) describes how to start the 2.0 preview, what it writes and its exit codes.

## Questions or issues

Open an issue in the [PHP SDK repository](https://github.com/volt-test/php-sdk/issues) with your platform, the engine version and, if you use it, the SDK version. This repository only holds releases, so please don't open issues or pull requests here.
