# OHQS ADU, Garage Conversion, Metal Roof & Drainage Scope Studio

Offline-first, zero-cookie, zero-fetch client-side **ADU, Garage Conversion, Metal Roof, Spray Foam & French Drain Adaptive Scope Studio** powered by the **Open Home Quote Standard (`OHQS v1.16.0`)** — bundling all **91 published adaptive trade packs**, **89 live 5-module trade packs**, and **77 published flagship municipal `.gov` permit overlays across 45 U.S. states + DC (`63` cities, including Phoenix, AZ & Tampa, FL)**.

- **Live Studio (GitHub Pages):** [instabids.github.io/ohqs-adu-garage-and-exterior-envelope-scope-studio](https://instabids.github.io/ohqs-adu-garage-and-exterior-envelope-scope-studio/)
- **Canonical Spec:** [instabids/open-home-quote-standard (`v1.16.0`)](https://github.com/instabids/open-home-quote-standard)

## Highlights

- **Wave 21–22 ADU, Garage & Exterior Envelope Quick-Picks:** 1-click access to `adu.installation`, `epoxy_garage_floor.installation`, `spray_foam_insulation.installation`, `concrete_leveling.repair`, `water_softener.installation`, `metal_roofing.installation`, `gutter_guard.installation`, and `french_drain.installation` — plus all **91 OHQS v1.16.0 packs**.
- **Adaptive `v1.1` Permit Streamlining:** Automatically surfaces dated `.gov` building/zoning permit summaries on structural jobs (`adu.installation`, `metal_roofing.installation`) while hiding permit clutter on `light` / `permit_relevance: "none"` jobs with a 1-tap override toggle.
- **Pure-Math ADU, Garage, Metal Roof & Drainage Sizing Strip:** Deterministic local calculations for garage slab/epoxy coats, sloped metal roof squares, gutter peak runoff GPM & downspouts, and French drain trench gravel tons — strictly zero invented dollar prices.
- **1-Tap `Send to Any Contractor` Exports:** Print/PDF, Markdown (`.md`), CSV (`.csv`), and JSON (`.json`) packets with anonymous `Bidder A / Bidder B / Bidder C` comparison slots, zero cookies, zero browser storage, zero `innerHTML`, and `STANDARD.md §3.5` ground-level / dry-footing safe photo prompts.

## Regenerate & Validate Locally

```bash
python3 scripts/sync_adu_envelope_data.py
python3 tests/validate_adu_envelope_studio.py
```

## License

- Studio HTML/JS/CSS & scripts: **MIT License** ([LICENSE](LICENSE))
- Bundled OHQS v1.16.0 packs & municipal `.gov` overlays: **CC BY 4.0** ([DATA-LICENSE.md](DATA-LICENSE.md)) — InstaBids Labs, Inc. ([instabids.ai](https://instabids.ai)).
