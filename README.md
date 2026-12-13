# Max Fitness Stats

Max Fitness Stats: Muscle and Weight body sliders, 1-click max all fitness stats, per-stat sliders (Strength, Cardio, Health, Focus, Lung Capacity, Shooting, Stealth, Flying, Driving), a Lock that keeps your values, and Infinite Focus / Stamina.

A [VIper](https://github.com/viper-community/viper) mod for GTA VI. Install it from the mod store
in the VIper launcher.

## Building

```sh
rustup target add x86_64-pc-windows-msvc
cargo build --release --locked
```

The DLL is `target/x86_64-pc-windows-msvc/release/viper_max_fitness_stats.dll`.

## Releasing

Bump `version` in `Cargo.toml`, add a `## v<version>` section to `CHANGELOG.md`, and merge the
change into `main` through a pull request. GitHub Actions builds and attests the DLL, and the
VIper marketplace publishes it after its checks. See
[docs/mod-repos.md](https://github.com/viper-community/viper/blob/main/docs/mod-repos.md).

Don't edit `.github/` or `CODEOWNERS`: they come from the VIper template.

## License

GPL-3.0-or-later. See `LICENSE`.

## Credits

- **□ΞnCrypTΞD□** (`@.encryptedstudios`, [Discord](https://discord.com/users/455448854045786113)) — claimed & built gym/fitness stats
- **NymphOoManiac | Matthias** (`@nymphoomaniac`, [Discord](https://discord.com/users/389491576524767233)) — original Training Max Stats request & testing
- **88** (`@im_u88`, [Discord](https://discord.com/users/1001452709846732820)) — All Stats Max request
- **Prince Sora** (`@princesora`, [Discord](https://discord.com/users/160186639761539072)) — muscle & weight sliders request
- **RodWarrior** (`@rodwarrior`, [Discord](https://discord.com/users/211567546820722691)) — save-load persistence testing & bug reports
- **maa** (`@mandreev`, [Discord](https://discord.com/users/397352169264644096)) — Unlimited Focus request
