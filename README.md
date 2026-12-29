# vtoydump-blood

Clean-room rewrite of [ventoy/vtoydump](https://github.com/ventoy/vtoydump)
(the "Ventoy Compatible" helper), Linux side, in the
[Blood](https://github.com/anomalyco/blood) language (pinned to compiler
**0.0.26**, early pre-alpha). No upstream code was copied — only the public
runtime-data layout (GUID, field offsets, sector units) is reproduced so
the tool can read what Ventoy publishes to the booted OS.
Upstream reference: master @ `79d58b4` (2022-02-03), GPL-3.0-or-later.
This rewrite is also **GPL-3.0-or-later**.

> إعادة كتابة نظيفة من الصفر بلغة Blood لأداة vtoydump (جانب لينكس):
> تعرض بيانات تشغيل Ventoy وجدول مواقع صورة الإقلاع بصيغة dmsetup،
> مع إصلاحات أمان وJSON وتحليل ملفات دون اتصال. مرخّصة GPL-3.0-or-later.

## What it does

After booting an image through Ventoy, run (usually as root):

```sh
vtoydump-blood        # runtime data: disk, partition, filesystem, image
vtoydump-blood -l     # + image location table
vtoydump-blood -L     # only the dmsetup linear table
vtoydump-blood -c     # exit 0 iff Ventoy runtime data exists
vtoydump-blood -v     # verbose diagnostics on stderr
```

Runtime data is read from the ACPI `VTOY` table or the EFI variable
`VentoyOsParam`; the image location comes from the ACPI-bundled block or
`--location-file`.

## New in this rewrite

- `--json` machine-readable output (runtime data, regions, dmsetup lines,
  warnings).
- `--from-file FILE` offline analysis of a dump: ACPI VTOY table, EFI
  variable, raw 512-byte block, or a memory dump containing the block.
- `--location-file FILE`, `--disk NAME` override, `--sys-root`/`--dev-root`
  (containers and tests).
- Distinct exit codes: 0 ok, 1 runtime data not found, 2 usage,
  3 disk not found/ambiguous, 4 image location unavailable.
- `scripts/make_fixture.py` generates a synthetic Ventoy boot fixture
  (fake sysfs/dev + dumps) for testing without a Ventoy disk.

## Fixes vs upstream

- Region count is validated against the actual buffer length (upstream
  trusted it and could read out of bounds); sector sizes must be sane
  powers of two (upstream divided by `disk_sector_size` unchecked).
- A region starting before the partition is an error, not a huge
  underflowed dmsetup offset.
- Deterministic disk scan; partition naming by the digit rule
  (`nvme0n1p1`, `mmcblk0p1`, `loop0p1`, `sda1`) instead of substring tests;
  ambiguity is refused with the candidate list instead of guessed.
- The image path is sanitised against terminal-escape/bidi spoofing;
  sanity warnings (gap/overlap regions, coverage vs image size, …) are
  reported with `-v` / in JSON.

## Build & test (Blood 0.0.26)

```sh
blood check
blood test
blood build          # produces ./vtoydump_blood
python3 scripts/make_fixture.py /tmp/vtoy-fixture
./vtoydump_blood -l --from-file /tmp/vtoy-fixture/acpi.bin \
    --sys-root /tmp/vtoy-fixture/sys --dev-root /tmp/vtoy-fixture/dev
```

## Limits (honest)

- **Blood 0.0.26 stdlib has no seek/pread**, so this edition cannot do
  the legacy-BIOS `/dev/mem` scan or walk the exFAT partition like the
  Rust edition; it also matches the disk by size (refusing ambiguity)
  rather than reading the disk GUID from a real device node — use
  `--disk` to override. On UEFI/ACPI systems, the norm today, it is
  complete. The Rust sibling (<https://github.com/owlsfiles-ai/vtoydump-rust>)
  covers the legacy paths.
- Windows features of upstream (`-m` ISO mount, `-i` driver load) are not
  implemented.
- Linux x86_64 release binary (glibc, dynamically linked).
- Not yet tested on a real Ventoy-booted machine (no such hardware in the
  build environment); tested against synthetic fixtures byte-identical in
  layout to the documented structures. Reports from real Ventoy boots are
  very welcome.
- Reading the live sources normally needs root, exactly like upstream.
