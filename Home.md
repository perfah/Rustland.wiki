(*this page is currently a work in progress*)

Welcome to the Rustland wayland compositor wiki!

## Building ##

At the current moment the only way of trying Rustland is by building it yourself. The are a few things you will need for this:

>A [Rust language](https://www.rust-lang.org/en-US/) compiler - more specifically the [nightly one](https://doc.rust-lang.org/1.13.0/book/nightly-rust.html). To install this you can use:
`curl -s https://static.rust-lang.org/rustup.sh | sh -s -- --channel=nightly`
A `cargo` binary should now be present in your system.
 

>Installation of the [packages](https://github.com/Cloudef/wlc#building) that WLC, the underlying library, depend on

With these requirements fullfilled we can proceed to actually build `rustland` with: 

    git clone https://github.com/perfah/Rustland.git
    cd Rustland
    cargo build --release --bin rustland

And optionally the `rlctl` command with `cargo build --release --bin rlctl`.

You will now have your binary/binaries in your current working directory. 
