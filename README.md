# FieldProof

A field-observation registry on Gno.land, built for the Gnome Tavern Hackathon.

**Showcase page:** https://2002111hhj.github.io/fieldproof/ — the live board in a readable page (stats, leaderboard, latest observations, pulled from the chain).

## Why this exists

Field data in biological nitrogen fixation research — root nodule counts, soil nitrogen, pH, moisture, biomass — is usually scattered across notebooks, spreadsheets and lab chat groups. Once a number leaves the field, nobody can tell who measured it, where, or whether anyone ever checked it.

FieldProof puts that record on-chain. A registered observer records an observation together with a hash of the underlying data (a photo, a lab sheet, a CSV). Other registered observers can attest to observations they have verified. Over time the registry builds a public, tamper-evident picture of who is producing field data that other people are willing to stand behind.

## What it does

- **RegisterObserver** — one profile per address: name, affiliation.
- **RecordObservation** — log a measurement in one of six categories (`nodule_count`, `soil_nitrogen`, `soil_ph`, `soil_moisture`, `biomass`, `other`), with region, value, unit, and a data hash pointing at the evidence behind the number.
- **AttestObservation** — vouch for someone else's observation. You cannot attest your own, and you cannot attest twice; both rules are enforced by the realm.
- **Public board** — the realm's `Render` page on gnoweb shows live stats, a leaderboard of observers ranked by attestations received, and the most recent observations.

No tokens, no custody, no fees. It is a registry, not a market.

## Layout

- `realm/fieldproof.gno` — the realm (all state and rules)
- `realm/fieldproof_test.gno` — unit tests covering registration, recording, attestation rules and the board views

## Run the tests

```sh
# Gno toolchain v1.8.1, with a gno source checkout as GNOROOT
cd realm
gno test .
```

## Deployment

Deployed on the Gno.land **Onyx testnet** (`onyx-1`):

- Realm: `gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/fieldproof/v3`
- Board: https://onyx.testnets.gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/fieldproof/v3

Deploy from `realm/` with a faucet-funded key:

```sh
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-address>/fieldproof" -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <key>
```

## Example calls

```sh
# register
gnokey maketx call -pkgpath "gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/fieldproof/v3" \
  -func RegisterObserver -args "Hanjun He" -args "Southwest Minzu University" \
  -gas-fee 2000ugnot -gas-wanted 2000000 -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 <key>

# record an observation
gnokey maketx call -pkgpath "gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/fieldproof/v3" \
  -func RecordObservation -args "nodule_count" -args "Soybean plot 3, week 6" \
  -args "Chengdu" -args "47" -args "nodules per plant" -args "e3b0c44298fc1c149afbf4c8996fb924" \
  -gas-fee 2000ugnot -gas-wanted 2000000 -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 <key>
```

## Notes

Built by an environmental-science graduate student who also writes code — the categories and the attestation model come straight from how field data actually gets collected and checked in a nitrogen-fixation lab.
