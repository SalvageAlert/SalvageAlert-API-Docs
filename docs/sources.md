# Sources

| ID | Marketplace | Currency | Notes |
|---|---|:-:|---|
| `copart_us` | Copart USA | USD | Full VINs. Make and year are applied at the source. Served from the Copart Sales Data feed (three imports a day) |
| `copart_ca` | Copart Canada | CAD | Full VINs. Same feed as `copart_us` |
| `copart_uk` | Copart UK | GBP | Masked VINs. `ukCategory` (A/B/S/N), regions from `/yards` (`UK-ENG`…) |
| `copart_de` | Copart Germany | EUR | VINs mostly masked. Regions from `/yards` (`DE-BY`…). No photos endpoint |
| `iaai_us` | IAA USA | USD | Masked VINs as IAA publishes them. Single-make filter applied at the source |
| `iaai_ca` | IAA Canada | CAD | Year, damage, title and price applied at the source. Regions `QC`, `ON`, `AB`, `BC`, `ATL`, `PRAIRIES` and branch ids |
| `iaai_uk` | IAA UK (SYNETIQ) | GBP | Masked VINs. One national catalogue (`UK-ALL`). Single-lot reads through `/inventory/{source}/{lot_key}` |
| `japan` | Japanese auctions | JPY | From our catalogue, no live call. `Lot.asia` carries the auction house, grades, steering and the auction sheet read in English |
| `korea` | Korea (Encar dealers and auctions) | KRW | From our catalogue, no live call. `Lot.asia` carries the inspection report |

`govdeals_us` was removed in v1.8.0 and is refused with 400 `invalid_source`.

## What every source supports

| | Copart US/CA/UK | Copart DE | IAA US/CA | IAA UK | Japan / Korea |
|---|:-:|:-:|:-:|:-:|:-:|
| `/lots/search` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `/lots/{source}/{lot_key}` | ✅ | ✅ | ✅ | — | ✅ |
| `/lots/…/images(.zip)` | ✅ | — | ✅ | — | — |
| `/inventory` and `/inventory/{source}/{lot_key}` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `/fees/estimate` | ✅ | ✅ | ✅ | ✅ | — |
| `/boats` | US/CA | — | ✅ | — | — |

Live counts and freshness: `GET /inventory/sources`.

SalvageAlert is independent and isn't affiliated with IAA, Copart, Encar or any Japanese auction house.
