| Project | Max `-s` value for `127.0.0.1` | Max `-s` value for `::1` |
| ------- | ----------: | ----: 
| [Busybox](https://git.busybox.net/busybox/tree/networking/ping.c#n955) | 65535 | 65535 |
| [iputils s20190709](https://github.com/iputils/iputils/blob/s20190709/ping.c#L407) | 127992 | 127992 |
| iputils >= s20200821 since [a647e2c ("ping: allow any package size to be defined by user")](https://github.com/iputils/iputils/blob/a647e2c/ping.c#L449) | `INT_MAX` (2147483647) | `INT_MAX` (2147483647) |
| [inetutils](https://git.savannah.gnu.org/cgit/inetutils.git/tree/ping) | 65399 | 65527 |
| Real max. working value | 65507 | 65527 |