![image](https://user-images.githubusercontent.com/11302521/76084807-11c20700-5fb1-11ea-8563-8211d552232b.png)

To resolve this you need to add following syntax in `/etc/paludis/options.conf`
```java
<category>/<package>:<slot>::<repository>[<operator><version>] <flag>
```

In this scenario that would be:

```java
x11-libs/qtbase:5::x11[=5.14.1] sql sqlite
```

Notice `=` in `[=5.14.1]` which is an operator that specifies to apply the changes only to version `5.14.1`.

Alternatively you can use:
- 5.14.1 and above ---> `[>=5.14.1]`
- For versions above 5.14.1 that does not include 5.14.1 ---> `[>5.14.1]`
- 5.14.1 and under ---> `[<=5.14.1]`
- For versions under 5.14.1 that does not include 5.14.1 ---> `[<5.14.1]`

Notice that `<flag>` which is `sql` and `sqlite` in this scenario supports `-` to exclude the flag.

If you want to express to not use `sql` flag then you would use:
```java
x11-libs/qtbase:5::x11[=5.14.1] -sql
```

---

Documentation: https://paludis.exherbo.org/configuration/use.html<br>
Real-life example: https://gitlab.exherbo.org/kreyren/marty/blob/dreamon-x86_64-exherbo-gnu/options.conf#L43