# Carino Hardware

A client-side hardware reference → **[hardware.carino.systems](https://hardware.carino.systems)**

![Carino Hardware](screenshot.webp)

One page for a few everyday hardware questions: *what is this MAC address?*, *whose
serial / service tag is this?*, *where do I get support/warranty for this brand?*, and
*what specs should this machine actually have?* Everything runs in the browser — nothing
is uploaded.

The page opens on the **support directory**: a hero with the brand count and the month
the links were last checked, a sticky bar of facet chips (*Kind*, *Warranty lookup*), and
one card per brand, each ending in its source line. The page scrolls normally. The four
section tabs (*Support · Decode · Builds · Glossary*) live in the **shared Carino navbar**
(`carino-navbar.js` relocates the `[data-carino-actions]` strip) and are linkable as
`#support`, `#decoder`, `#builds`, `#glossary`.

**Decode** is the tool part. Its one input auto-detects what you paste — a **MAC**, a
**serial / service tag**, or a brand or product line ("thinkpad"), which answers with
that maker's support card.

## What a MAC address tells you (and what it doesn't)

A MAC address (EUI-48) is 6 bytes. The tool decodes any format you paste
(`AA:BB:CC:DD:EE:FF`, `AA-BB-…`, Cisco `aabb.ccdd.eeff`, or bare hex) and shows:

- **Vendor / OUI** — the first 3 bytes are the *Organizationally Unique Identifier*,
  registered to a manufacturer. This identifies the maker of the **network interface**
  (which may differ from the device's brand — e.g. an Intel Wi-Fi card in another
  brand's laptop).
- **I/G bit** — unicast vs multicast; detects the **broadcast** address and IPv4/IPv6
  multicast mappings.
- **U/L bit** — globally-unique (burned-in) vs **locally administered**. A locally
  administered address is almost always a **randomized MAC** (modern phones/laptops
  rotate these per Wi-Fi network for privacy) or a software address (VM, container,
  bonded interface) — so its "vendor" is meaningless.
- **Virtual-machine ranges** — VMware, VirtualBox, Hyper-V, Xen, Parallels, QEMU/KVM
  and Docker are flagged.
- **Derived forms** — every notation plus the **EUI-64** and **IPv6 link-local**
  (`fe80::…`) address (with the U/L bit correctly flipped).

You **cannot** get the owner, serial, location, or IP from a MAC — it's a link-layer
identifier that never leaves the local segment. The page says so plainly.

When an OUI **isn't** in the built-in subset, the result is explicit that this means
"not in our ~570-prefix table", *not* "unassigned" — and offers one-click **deep links
to look that exact OUI up** in a full external registry (plus a *Copy OUI* button), so an
unknown prefix is a starting point rather than a dead end.

When the OUI resolves to a brand we list, that brand's **support card** (warranty +
drivers + support) appears right under the decode — e.g. an Apple MAC surfaces Apple's
coverage links.

## Serial / service-tag recognition

Paste a serial or service tag and the tool makes a **best-effort** identification:

- **Dell** — the only real *identification*. A 7-character Service Tag is a Base-36
  number; its decimal value is the Express Service Code. The tool converts **either
  direction**, labels the result **Identified**, and deep-links Dell's warranty page for
  that exact tag.
- **Everything else is framed as "pick your brand", not identification.** Length/shape
  patterns (10/12-char → Apple/HP, 8-char → Lenovo/ASUS) are shown only as *"length alone
  can't identify a vendor — if your device is one of these, check its lookup"*, and the
  result is tagged **Not identified**. It's a shortlist of official lookups to try, never
  a claim about which brand made the device.

The page is explicit that serial formats aren't standardised across vendors, so only the
Dell conversion is authoritative — everything else is a shortlist, not an answer.

> The OUI lookup uses a **curated built-in subset** (~570 common prefixes) so it works
> fully offline and never transmits your MAC. The full registry (~35,000 prefixes) is
> the [IEEE Registration Authority](https://standards-oui.ieee.org/) — an unknown
> prefix here doesn't mean it's unassigned.

## Manufacturer support directory

A filterable grid of major hardware brands (Apple, Dell, HP/HPE, Lenovo, ASUS, Acer,
MSI, Gigabyte, Microsoft, Framework, Samsung, LG, Razer, Sony, Intel, AMD, NVIDIA,
Toshiba/Dynabook, Huawei, Raspberry Pi, System76, Valve, Ubiquiti). Each card deep-links
to that brand's **warranty check**, **drivers/BIOS downloads**, and **support portal**.
Filter with the chips; each card's source line names the support site and the month its
links were checked.

The directory is data, one file per brand: `data/index.json` (order + global `updated`)
and `data/brands/<id>.json` (`name`, `cat`, `kinds`, `color`, `keywords`, `url`, `links`,
`updated`). Check it before committing:

```
python3 tools/validate.py      # schema and vocabulary, brands + builds.json
python3 tools/linkcheck.py     # fetch every link; BLOCKED (bot walls) is not a failure
```

## Build specs by what you do

Feature-first recommendations for seven profiles — *Budget, Business/Office, Gaming,
Content Creation, Enthusiast, Home Lab/Server, Local AI/LLM* — organised around the
**features that matter** (cores vs clock, VRAM, ECC, NVMe generation, PSU headroom)
rather than brands. Example models are optional pointers, and the **key spec** for each
use case is highlighted (e.g. VRAM for AI, ECC for servers). A glossary explains each
term and when it's worth paying for more.

The layout is **master/detail** — the tier list sits on the left and the selected build
loads on the right — so it stops wasting horizontal space. All profiles live in
[`builds.json`](builds.json); edit that file to change specs, add a tier, or attach a
`link` to a specific model (model chips with a link become clickable).

Because example parts and prices age fast, `builds.json` carries an `updated` field
(`YYYY-MM`) that the page renders as a visible **"Example parts reviewed \<date\> —
models & prices date fast"** stamp. Bump it whenever you refresh the examples; the
feature-first targets and glossary are meant to stay evergreen, the specific model chips
are not.

## Design

`index.html` holds all CSS/JS inline; build profiles are fetched from `builds.json` at
runtime (so serve it over http — `python3 -m http.server` locally, or GitHub Pages — not
`file://`). No build step, no runtime dependencies (Google Fonts are progressive
enhancement only). Shares the Carino navbar (`carino-navbar.js` + `carino-clock.js`) and
branding with the rest of carino.systems.

## Dependencies per platform

| | Use | Check the data |
|---|---|---|
| **Linux** | any current browser | Python 3, standard library only (`tools/validate.py`, `tools/linkcheck.py`, `python3 -m http.server`) |
| **macOS** | any current browser | Python 3: `brew install python` |
| **Windows** | any current browser | Python 3: `winget install --id Python.Python.3.13` (then `py` in place of `python3`) |

Fedora and Debian/Ubuntu ship Python 3 already.

## Notes

- Educational / reference tool, not a diagnostic or inventory system.
- Warranty status must be confirmed on the manufacturer's official site; deep-links may
  change over time.
- Build prices are rough new-build ballparks and move constantly.

**Related tools:** [Ping](https://ping.carino.systems/) · [Topo](https://topo.carino.systems/) · [Netplan](https://netplan.carino.systems/)

## Licensing

**Mine — GNU Affero General Public License v3.0 or later.** Everything in this
repository *except* the paths listed below. Copyright © 2026 Miguel Carino.
Full terms in [LICENSE](LICENSE).

**Not mine.** The files below are third-party works redistributed here. This
project's licence does not cover them and could not: they are not mine to
relicense. Each keeps its own terms, and each carries its own notice.

| Path | What it is | Licence | Notice |
| --- | --- | --- | --- |
| [`fonts/`](fonts/) | IBM Plex Mono, IBM Plex Sans, Red Hat Display | SIL OFL 1.1 | [`fonts/OFL.txt`](fonts/OFL.txt) |

Those files travel with any fork, mirror or repackaging of this repository, and
their notices must travel with them.
