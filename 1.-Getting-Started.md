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

### Building

#### Prerequisites

Considering that compiled std takes unreasonable space and most likely you are going to use a small subset of it, enable link time optimization and set optimization level to a maximum in your `Cargo.toml`:

```toml
[profile.release]
panic = 'abort'
lto = true
opt-level = 3
```

Some `libc` calls used in Rust std are not actually provided in Vita SDK newlib. We provide shims for these functions which panic when called. You may or may not want to use them. If you have lto enabled, these calls will be optimized out. If they are not optimized out, it means that your code actually calls them implicitly, which will lead to a crash. If you are not using lto, or want to have them regardless, add a dependency to this crate:

```sh
cargo addvita-newlib-shims
```

#### Linking

To compile your application it must be statically linked to all of its dependent libraries. At the very least you will need to link against `pthread`, probably you will want to link to other libraries like `m` or `mathneon`. Rust compiler does not know which libraries provide which symbols, so you must explicitly define libraries for the linker. There are multiple ways to do this, one of the ways is defining them in your code like that:

```rust
#[link(name = "pthread", kind = "static")]
#[link(name = "mathneon", kind = "static")]
#[link(name = "m", kind = "static")]
extern "C" {}
```

Or you can define them in `build.rs`:

```rust

fn main() {
    println!("cargo:rustc-link-lib=pthread");
    println!("cargo:rustc-link-lib=mathneon");
    println!("cargo:rustc-link-lib=m");
}
```

If you are planning to use Vita API's e.g. for graphics, audio and control, or libraries like SDL, you will probably need to link to other libraries. Here is an example of libraries one might use for a project with SDL and vitaGl:

```
pthread
SDL2
vitaGL
vitashark
SceShaccCg_stub
SceAppMgr_stub
SceShaccCgExt
taihen_stub
m
SceIme_stub
SceKernelDmacMgr_stub
SceGxm_stub
SceCtrl_stub
SceTouch_stub
SceHid_stub
SceMotion_stub
SceDisplay_stub
SceCommonDialog_stub
SceAudioIn_stub
SceAudio_stub
SceFios2_stub
mathneon
```

#### Compiling

You can compile your application for PlayStation Vita with the following command:

```sh
cargo build -Z build-std=std,panic_abort --target=armv7-sony-vita-newlibeabihf --release
```

### Quirks, limitations and issues

First of all, if you are making anything more complicated than a `hello world` application, your application is probably going to allocate memory and have big stacks of function calls. The heap that will be used by Rust code is non-resizeable and defined at compile-time. You can change it by exporting a constant for newlib, for example, this is how you would set your heap limit to 128 Mb:

```rust
#[used]
#[export_name = "_newlib_heap_size_user"]
pub static _NEWLIB_HEAP_SIZE_USER: u32 = 128 * 1024 * 1024;
```

Now, newlib is not the only heap that will be available in your application. Vita also has a proprietary libc implementation - sceLibc. Rust code would not use this heap, but the libraries you are going to link to might, so depending on them you might want to tweak sceLibc heap size:

```rust
#[used]
#[export_name = "sceLibcHeapSize"]
pub static SCE_LIBC_HEAP_SIZE: u32 = 10 * 1024 * 1024;
```

You also may want to increase the stack size of your main thread:

```rust
#[used]
#[export_name = "sceUserMainThreadStackSize"]
pub static SCE_USER_MAIN_THREAD_STACK_SIZE: u32 = 1 * 1024 * 1024;
```

Or just spawn a new thread:

```rust
pub fn main() {
    std::thread::Builder::new()
        .stack_size(32 * 1024 * 1024)
        .spawn(move || todo!("your application logic"))
        .expect("Unable to spawn thread")
        .join()
        .expect("Unable to join thread");
}

```

### Tools
