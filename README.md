<p align="center">
  <a href="https://servermoat.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
      <img src=".github/assets/logo-light.svg" width="72" height="72" alt="ServerMoat">
    </picture>
  </a>
</p>

<h1 align="center">ServerMoat agent releases</h1>

<p align="center">
  Signed builds of the agent that <a href="https://servermoat.com">ServerMoat</a> installs on Linux servers.<br>
  The same files that <a href="https://servermoat.com/download/">servermoat.com/download</a> serves, published a second time here, in public.
</p>

<p align="center">
  <a href="https://github.com/yobotn/servermoat-agent/releases/latest"><b>Latest release</b></a>
  &nbsp;·&nbsp;
  <a href="#check-a-release-yourself"><b>Check a release</b></a>
  &nbsp;·&nbsp;
  <a href="#how-a-server-gets-an-update"><b>How updates work</b></a>
  &nbsp;·&nbsp;
  <a href="https://servermoat.com/security"><b>Security</b></a>
</p>

<br>

## Why this repository exists

<table>
  <tr>
    <td width="44" align="center"><img src=".github/assets/icons/globe.svg" width="24" height="24" alt=""></td>
    <td><b>Two places, one release.</b> An agent installs a release only when servermoat.com and this repository publish the same signed checksums, byte for byte. Whoever takes over one of the two still can't ship an update alone.</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/eye.svg" width="24" height="24" alt=""></td>
    <td><b>Every release is public before it runs anywhere.</b> Anyone can watch this repository for new releases. Servers wait 48 hours after they first see a release, which leaves time to pull one that ServerMoat didn't make.</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/key-round.svg" width="24" height="24" alt=""></td>
    <td><b>Signed with an offline key.</b> The release key is password-protected and never touches ServerMoat's servers. A hacked website can't sign anything.</td>
  </tr>
</table>

## What's in a release

<table>
  <thead>
    <tr><th width="44"></th><th align="left">File</th><th align="left">What it is</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src=".github/assets/icons/cpu.svg" width="20" height="20" alt=""></td>
      <td><code>servermoat-linux-amd64</code><br><code>servermoat-linux-arm64</code></td>
      <td>The agent: one static binary per CPU type. From 0.2.0, reproducible: the same commit always builds the same bytes.</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/server-cog.svg" width="20" height="20" alt=""></td>
      <td><code>servermoat.service</code></td>
      <td>Its systemd unit. The daemon runs sandboxed: a read-only system, no listening port, a short list of capabilities.</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/life-buoy.svg" width="20" height="20" alt=""></td>
      <td><code>servermoat-recover.service</code></td>
      <td>From 0.2.0. Puts the previous version back when a new one fails right after an update.</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/file-check.svg" width="20" height="20" alt=""></td>
      <td><code>SHA256SUMS</code></td>
      <td>SHA-256 checksums of the files above.</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/signature.svg" width="20" height="20" alt=""></td>
      <td><code>SHA256SUMS.minisig</code></td>
      <td>The <a href="https://jedisct1.github.io/minisign/">minisign</a> signature of <code>SHA256SUMS</code>. Its trusted comment names the version: <code>servermoat 0.1.5</code>.</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/file-text.svg" width="20" height="20" alt=""></td>
      <td><code>BUILD-INFO</code></td>
      <td>From 0.2.0. The version, the commit it was built from, and the exact Go toolchain.</td>
    </tr>
  </tbody>
</table>

## The release key

<table>
  <tr>
    <td width="44" align="center"><img src=".github/assets/icons/lock-keyhole.svg" width="24" height="24" alt=""></td>
    <td><b>Public key</b></td>
    <td><code>RWQLC0Ke7pB5moppvf3bjk4Zm7KxNBZmwfE0HvZraDhdR50eVjfSuYpo</code></td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/badge-check.svg" width="24" height="24" alt=""></td>
    <td><b>Key id</b></td>
    <td><code>9A7990EE9E420B0B</code></td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/layers.svg" width="24" height="24" alt=""></td>
    <td><b>Built into</b></td>
    <td>Every agent, which checks updates against this key only, and the install commands on servermoat.com. Compare the key there with the one here: a site that shows a different key is not to be trusted.</td>
  </tr>
</table>

## Check a release yourself

<table>
  <tr>
    <td width="44" align="center"><img src=".github/assets/icons/download.svg" width="24" height="24" alt=""></td>
    <td><b>1. Download</b> the binary for your CPU, the unit file, <code>SHA256SUMS</code> and <code>SHA256SUMS.minisig</code> from a <a href="https://github.com/yobotn/servermoat-agent/releases">release</a>.</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/signature.svg" width="24" height="24" alt=""></td>
    <td><b>2. Check the signature</b> with the release key (<code>sudo apt-get install -y minisign</code> if it is missing). It must say <i>Signature and comment signature verified</i> and name the version you expect.</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/list-checks.svg" width="24" height="24" alt=""></td>
    <td><b>3. Check the checksums.</b> Every file you downloaded must say <i>OK</i>.</td>
  </tr>
</table>

```sh
minisign -Vm SHA256SUMS -P RWQLC0Ke7pB5moppvf3bjk4Zm7KxNBZmwfE0HvZraDhdR50eVjfSuYpo
sha256sum --check --ignore-missing SHA256SUMS
```

To compare the two places, download `SHA256SUMS` and `SHA256SUMS.minisig` from
`https://servermoat.com/download/` too: both files must be identical to the ones in the release here.

## How a server gets an update

Agents before 0.2.0 never update themselves: update them with the commands in the ServerMoat dashboard. From 0.2.0, an agent updates itself unless its owner turned that off. It installs a release only when every rule below holds.

<table>
  <thead>
    <tr><th width="44"></th><th align="left">Rule</th><th align="left">What it stops</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src=".github/assets/icons/key-round.svg" width="20" height="20" alt=""></td>
      <td>Signed with the release key built into the agent</td>
      <td>A hacked website or download server shipping its own build</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/globe.svg" width="20" height="20" alt=""></td>
      <td>Identical on servermoat.com and here</td>
      <td>One hacked place shipping an update alone</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/hourglass.svg" width="20" height="20" alt=""></td>
      <td>48 hours after this server first saw it, plus up to a day spread across servers</td>
      <td>A bad release reaching every server before anyone can pull it</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/ban.svg" width="20" height="20" alt=""></td>
      <td>Newer than any version that ever ran on this server</td>
      <td>Going back to an old release with known holes</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/circle-pause.svg" width="20" height="20" alt=""></td>
      <td>No fix waits for the owner's confirmation</td>
      <td>An update in the middle of an SSH or firewall change</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/terminal.svg" width="20" height="20" alt=""></td>
      <td>The new binary passes its own self-test first</td>
      <td>Installing a binary that can't start</td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/radio-tower.svg" width="20" height="20" alt=""></td>
      <td>The new version reports to ServerMoat within 10 minutes</td>
      <td>Keeping a version that runs but doesn't work</td>
    </tr>
  </tbody>
</table>

When the new version doesn't report in time, or stops with an error, the previous binary and unit files go back and that version is not tried again by itself. The owner sees each update, and each one that was put back, in the server's activity in the dashboard.

<table>
  <thead>
    <tr><th width="44"></th><th align="left">On the server</th><th align="left">Command</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src=".github/assets/icons/download.svg" width="20" height="20" alt=""></td>
      <td>Install the newest release now</td>
      <td><code>sudo servermoat update</code></td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/circle-pause.svg" width="20" height="20" alt=""></td>
      <td>Stop or allow updates by the agent itself</td>
      <td><code>sudo servermoat auto-update off</code> / <code>on</code></td>
    </tr>
    <tr>
      <td align="center"><img src=".github/assets/icons/server-cog.svg" width="20" height="20" alt=""></td>
      <td>Install without updates by the agent itself</td>
      <td><code>sudo servermoat enroll &lt;code&gt; --url &lt;url&gt; --no-auto-update</code></td>
    </tr>
  </tbody>
</table>

The owner can also turn these updates on or off from the dashboard. That change is signed with their passkey, like every other change to a server.

## If a release looks wrong

<table>
  <tr>
    <td width="44" align="center"><img src=".github/assets/icons/triangle-alert.svg" width="24" height="24" alt=""></td>
    <td>A release here that doesn't verify with the key above, that differs from servermoat.com, or that you didn't expect: <b>don't install it</b>, and write to <a href="mailto:security@servermoat.com">security@servermoat.com</a>.</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/assets/icons/undo-2.svg" width="24" height="24" alt=""></td>
    <td>A release deleted from this repository is withdrawn: the two places then differ, so agents still waiting to install it install nothing.</td>
  </tr>
</table>

<br>

<sub>Icons: <a href="https://lucide.dev">Lucide</a> (ISC license). The agent is made by <a href="https://servermoat.com">ServerMoat</a>.</sub>
