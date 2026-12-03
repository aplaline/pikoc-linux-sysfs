# pikoc-linux-sysfs

Reading Linux's [sysfs](https://docs.kernel.org/filesystems/sysfs.html) from [Pikoc](https://github.com/aplaline/pikoc):
attribute files, the devices of a class (`tty`, `input`, …) and the USB device one sits on. Plain Pikoc over `std/fs`
(symbolic links are resolved here, not by libc), so it works interpreted too. Nothing throws: what can't be read is
`null` (or an empty list), as on a system without sysfs or in a sandbox. Every function takes the sysfs root, so tests
can run over a made-up tree.

Used by [pikoc-serialport](https://github.com/aplaline/pikoc-serialport) (port listing) and
[pikoc-gamepad](https://github.com/aplaline/pikoc-gamepad) (input devices). Needs Pikoc 0.15.0 or later.

## Use

```ts
import { classDevices, usbDeviceOf } from "padcom/pikoc-linux-sysfs"

for (const tty of await classDevices("tty")) {
  const device = tty.device
  if (device == null) continue                     // a virtual terminal
  const usb = await usbDeviceOf(device)
  println(`/dev/${tty.name} ${usb?.vendorId ?? ""}:${usb?.productId ?? ""} ${usb?.product ?? ""}`)
}
```

Add it with `pikoc add https://github.com/aplaline/pikoc-linux-sysfs --tag v0.2.0`.

## API

- `attribute(path): Promise<string?>`: an attribute file's text, trimmed; `attributeOr(path, otherwise)`.
- `parseHex(text): int?`: `0403`, `0x1209`.
- `canonical(path): Promise<string?>`: the path with symbolic links, `.` and `..` resolved (`realpath`); `null` when
  part of it is missing.
- `classDevices(cls, sysfs = "/sys"): Promise<ClassDevice[]>`: `{ name, path, device }` for each entry of
  `/sys/class/<cls>`, in name order; `device` is the resolved `device` link (`null` for a virtual device).
- `usbDeviceOf(device, sysfs = "/sys"): Promise<UsbDevice?>`: the nearest directory at or above `device` that has an
  `idVendor`: `{ path, vendorId, productId, serialNumber?, manufacturer?, product? }`, ids as sysfs gives them.

## Tests

`pikoc test .` builds a small sysfs tree under `/tmp` (with the kernel's relative links) and reads it.

## License

MIT
