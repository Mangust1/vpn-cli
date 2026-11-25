# vpn — OpenVPN CLI for SAML / SSO profiles on macOS

> ⚠️ **100% vibe-coded — use at your own risk.** Built by AI pair-programming (Claude Code). It runs a root daemon and edits `/Library/LaunchDaemons`; read the ~200 lines before you trust them.

Connect to an **OpenVPN Access Server** that uses SAML / web login (`WEB_AUTH`) from the terminal — or from any app — without OpenVPN Connect. The community `openvpn` (Homebrew, 2.7+) does the tunnel; this script does the SSO dance and the on/off switch.

```
vpn profiles              list ~/.config/vpn/*.ovpn (★ last used, ● daemon installed)
vpn connect [profile]     connect; the SSO page pops up in your browser
vpn down                  disconnect
vpn status                one line
vpn log                   tail the openvpn log
vpn install <profile>     one-time per profile (asks for sudo once)
vpn uninstall <profile>
vpn watch [profile]         # warn when the tunnel drops on its own (not after `vpn down`)
vpn watch-install [profile] # keep the watcher running in the background (LaunchAgent, no sudo)
```

`[profile]` defaults to the last one you connected. Python 3 stdlib only.

## Install

```sh
brew install openvpn
mkdir -p ~/.config/vpn && cp ~/Downloads/profile.ovpn ~/.config/vpn/work.ovpn && chmod 600 ~/.config/vpn/work.ovpn
curl -fsSL https://raw.githubusercontent.com/Mangust1/vpn-cli/main/vpn -o ~/bin/vpn && chmod +x ~/bin/vpn
vpn install work        # sudo once → root LaunchDaemon, idles until you connect
vpn connect work        # browser opens the SAML login; returns when the tunnel is up
```

Tip: Touch ID for that one sudo — `sudo sed 's/^#auth/auth/' /etc/pam.d/sudo_local.template | sudo tee /etc/pam.d/sudo_local`.

## How it works

`vpn install` writes `/Library/LaunchDaemons/fi.mangusti.vpn.<profile>.plist` running

```
openvpn --config ~/.config/vpn/<profile>.ovpn --setenv IV_SSO webauth,openurl \
  --management /var/run/vpn-<profile>.sock unix --management-client-user <you> \
  --management-client-group staff --management-hold --verb 3
```

The daemon sits in **hold** (no tunnel) until asked. `vpn connect` opens the management socket, sends `hold off` / `hold release`, and when the server answers `AUTH_PENDING` with `>INFOMSG:WEB_AUTH::<url>` it opens that URL in your browser and keeps waiting. Nothing is fed back: the Access Server completes the auth itself once the browser login finishes, and openvpn reports `CONNECTED`. `vpn down` sends `SIGTERM`; launchd respawns the daemon back into hold. Pushed DNS is applied by openvpn 2.7's bundled `dns-updown`.

Same shape as `tailscaled` + `tailscale`: root only in the daemon, the switch is unprivileged — so a GUI (I use it from [Kajo](https://github.com/Mangust1/kajo)'s VPN tab) can flip it without sudo.

## Why not just sudo?

- `sudo` refuses to prompt without a terminal (even with Touch ID), so nothing GUI-driven can call it.
- A `NOPASSWD` sudoers rule for `openvpn --config …` is passwordless root: any `.ovpn` can carry an `up` script.

The daemon is root, but the only things you can tell it are "connect the profile it was installed with" and "stop".

## Notes

- The management socket is guarded by `--management-client-user`, i.e. peer credentials, not file mode.
- Tunnel dies about an hour after connecting? The server renews keys and wants the login again: it pushed a session token (`auth-token` in the `PUSH_REPLY` log line) but not `auth-token-user`, so openvpn 2.x never sends the token back. Add `auth-token-user eA==` (any base64 username) to the profile.
- Cert-only / autologin profiles work the same way, minus the browser step.
- Spec references: OpenVPN `management-notes.txt` (`client-pending-auth`, `INFOMSG`), [openvpn-rfc/webauth.md](https://github.com/OpenVPN/openvpn-rfc/blob/master/webauth.md).
