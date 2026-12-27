# What remains

- **A list of all names**, for a menu. The folder holds more than zones (`posix/`, `right/`, lists such as `zone.tab`), and the two
  systems do not hold the same ones. A good list comes from `tzdata.zi` or `zone1970.tab`, with the country of each zone.
- **The name of the computer's own zone.** `Here` reads `/etc/localtime`, which is a link to the file of the zone. The name is in the
  link, and the standard library cannot read where a link points. Wish for the standard library: `IO.Directories.ReadLink(path, target, why)`.
- **Windows** has time zones of its own, with other names. There, deliver a folder with your program and use `OpenIn`.
