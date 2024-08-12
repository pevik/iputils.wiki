| Project | Max `-s` value for `127.0.0.1` | Max `-s` value for `::1` |
| ------- | ----------: | ----: 
| [Busybox](https://git.busybox.net/busybox/tree/networking/ping.c#n955) | 65535 | 65535 |
| iputils s20100418 [6fcbb46 ("ping6: do not allow too large packet size by -s option.")](https://github.com/iputils/iputils/blob/6fcbb46/ping.c#L490-L494) | 65528 | 127992 |
| iputils s20190709 [a647e2c ("ping: allow any package size to be defined by user")](https://github.com/iputils/iputils/blob/a647e2c/ping.c#L449) | 127992 | 127992 |
| iputils s20200821 [a647e2c ("ping: allow any package size to be defined by user")](https://github.com/iputils/iputils/blob/a647e2c/ping.c#L449) | `INT_MAX` (2147483647) | `INT_MAX` (2147483647) |
| [inetutils](https://git.savannah.gnu.org/cgit/inetutils.git/tree/ping) | 65399 | 65527 |
| Real maximum `-s` working value | 65507 | 65527 |

Drove my attention due: https://github.com/iputils/iputils/issues/542