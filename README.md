# ServerMoat agent releases

Signed releases of the [ServerMoat](https://servermoat.com) agent. Each release has the same files that
https://servermoat.com/download serves:

- `servermoat-linux-amd64`, `servermoat-linux-arm64`: the agent
- `servermoat.service`: its systemd unit
- `SHA256SUMS`: checksums of the three files above
- `SHA256SUMS.minisig`: the minisign signature of `SHA256SUMS`, made with the ServerMoat release key

Check a release yourself:

```sh
minisign -Vm SHA256SUMS -P RWQLC0Ke7pB5moppvf3bjk4Zm7KxNBZmwfE0HvZraDhdR50eVjfSuYpo
sha256sum --check --ignore-missing SHA256SUMS
```

The trusted comment names the version (`servermoat 0.1.5`). The release key is kept offline and never touches
ServerMoat's servers.

Why this copy exists: the agent installs a release only when the same signed `SHA256SUMS` is published both on
servermoat.com and here. Someone who takes over one of the two can't push an update alone, and every release
shows up here in public before any server installs it.
