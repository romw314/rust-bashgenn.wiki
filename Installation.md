On Debian/Ubuntu, you can install RBGN via [RAPR](https://romw314.github.io/rapr.html):

```bash
curl -s https://packagecloud.io/install/repositories/romw314/acceptable/script.deb.sh | sudo bash # Install RAPR
apt install rbgn # Install RBGN
```

On any system supported by Rust, you can install RBGN from crates.io (you need to [install Rust](https://rustup.rs) first):

```bash
cargo install rbgn
```