| Action        | Gentoo        | Exherbo  |
| ------------- |:-------------:|:------------:|
| Install a package(s) by name | `emerge -va (=)[category/package(-version)](:slot::repository)` | `cave resolve (=)[category/package(-version)](:slot::repository)` 
| remove a package(s) by name | `emerge -c category/package` | `cave uninstall category/package` -or- `cave resolve '!category/package'` |
| Remove a package(s) by name and its dependencies that aren't required by other installed packages | `emerge --depclean` | `cave purge` |
| Search packages | `emerge -S [expression]` | for complex regex `cave search [syntax]` else `cave show [category/package]` |
| Output installed packages | `eix-installed -a` | `cave print-ids -m */*::/` |
| Upgrade the system | `emerge -avuDNj @world` | `cave resolve world -c` |
| Reinstall all packages | `emerge -NuDe @world` | `cave resolve world -e` |

Note that paludis only generates metadata by default, you need to add `-x` for it to process the request i.e `cave resolve world -cx` will process world set.