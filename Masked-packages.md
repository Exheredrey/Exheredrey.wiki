![image](https://user-images.githubusercontent.com/11302521/76101988-9754af80-5fcf-11ea-8c5a-88248a0fe0e9.png)

Some packages are masked for various reasons.

You can unmask them using following syntax in `/etc/paludis/package_unmask.conf`:

```java
<category>/<package>::(repository)[(operator)(version)]
```

where `<item>` are mandatory and `(item)` are optional

### Examples
```sh
# unmask gcc 4.2 for now
sys-devel/gcc:4.2

# unmask all versions of Portage
sys-apps/portage

# Unmask all packages from 'toolchain' repository
*/*::toolchain

# (Exheres layout repositories only) unmask security masks for PHP
dev-lang/php security
```

Note that `scm` is a **version** which states latest upstream commit.

Documentation: https://paludis.exherbo.org/configuration/packagemask.html