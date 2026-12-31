# Light Wallet for Scoop

[Light Wallet](https://lightwallet.dev) for Windows, through [Scoop](https://scoop.sh).

```powershell
scoop bucket add lightwallet https://github.com/rotkohl69/scoop-lightwallet
scoop install lightwallet
```

| Package | What it is |
| --- | --- |
| `lightwallet` | Light Wallet, the finished releases |
| `lightwallet-dev` | Light Wallet Dev, every development build. It can be unfinished. It runs beside Light Wallet and has its own wallets. |

`scoop update` followed by `scoop update lightwallet` (or `lightwallet-dev`) gets the newest version. Your wallets are
kept outside Scoop's folder, so updating or uninstalling doesn't touch them.
