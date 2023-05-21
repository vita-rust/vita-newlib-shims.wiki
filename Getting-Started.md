## Install Requirements

To build a rust application for PlayStation Vita you need the following installed

- Rust nightly
- [Vita SDK](https://vitasdk.org/)

Vita is a tier 3 target with std available only when compiled from source by the user, and this is possible only on nightly.

Vita SDK is required for a number of reasons:
- It provides tools to link your binary and convert it to vpk
- std implementation in Rust relies on Posix libc calls, and Vita SDK has newlib implementation which provides these functions

If you want to build your `vpk` in a CI pipeline, you can use our [docker image](https://github.com/vita-rust/docker), which is basically Vita SDK + Rust nightly + [Cargo make](https://github.com/sagiegurari/cargo-make) on Alpine.

## Development

From here on you can write your code the same way you would write it for any other platform!
Check our examples to see how your application can be built.

```rust
use std::time::Duration;

pub fn main() {
    std::thread::sleep(Duration::from_secs(10))
}

```
