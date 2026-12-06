# Lean Bounty Audit — Audit Bug Bounty Hemat Token

Audit smart contract untuk bug bounty dengan token seminimal mungkin.
Prinsipnya: **mesin kerja duluan, LLM baca ringkasan saja.**
Static analyzer + grep + forge yang menyaring kode; LLM hanya membaca
hasil saringan, bukan seluruh repo.

Berlaku bersama `bug_bounty_triage` (gate program: fee/KYC/scope) dan
`on-chain-safety-rails`. Skill ini mengatur CARA auditnya; triage mengatur
APA yang boleh diaudit dan kapan submit.

## Toolchain (terinstal & terverifikasi 2026-11-18)

- **Slither 0.11.6** di venv: `/home/hatch/workspace/.local/venvs/lean-audit/bin/slither`
  (selalu pakai path absolut literal — export PATH dengan `$HOME` kadang
  gagal di shell ini). `solc-select` + shim `solc` ada di venv yang sama.
- **solc 0.8.24** terinstal via solc-select. Butuh versi lain:
  `solc-select install X.Y.Z && solc-select use X.Y.Z` (sekali, ter-cache).
- **Foundry 1.9.0**: `forge`/`cast` di `/home/hatch/.foundry/bin/`.
- **Aderyn MATI — jangan coba instal.** Terverifikasi 2026-11-18: proyek
  pensiun, binary release ditarik (404), installer resmi menolak instal.
  Slither adalah analyzer-nya.

## Alur 6 gate — jangan loncat

### Gate 0 — Program dulu, kode belakangan (0 token kode)
Ikuti `bug_bounty_triage`: cek fee/deposit, KYC, akun, scope, known issues
di halaman bounty LANGSUNG (rendered page, bukan text crawl).
Kalau berbayar dan pengguna menolak: STOP sebelum baca satu baris kode pun.

### Gate 1 — Ukur repo, pilih SATU modul
```bash
find <repo> -name '*.sol' | wc -l
wc -l <repo>/contracts/**/*.sol | tail -1        # total LoC
```
Pilih SATU modul per run (target ≤ ~800 LoC): yang paling berisiko —
pegang dana, external call, upgrade/mint, role istimewa.
Catat pilihan + alasan di folder program. Modul lain = run lain, hanya
atas perintah pengguna.

### Gate 2 — Slither dulu, baca JSON-nya saja
```bash
cd <repo-atau-modul>
slither . --exclude-dependencies --json /tmp/slither-<prog>-<modul>.json
# Repo Foundry: slither . (pakai forge build). Repo Hardhat: butuh deps
# terinstal (npm ci) atau remapping; file tunggal dengan @import tanpa
# remapping AKAN gagal compile — itu bukan bug, jangan paksa.
```
Pelajaran 2026-11-18 (1inch): repo Hardhat TIDAK butuh `npm ci` /
hardhat lokal untuk slither. Instal HANYA deps runtime (versi persis
package.json) sekali ke folder deps bersama, lalu jalankan slither
dengan `--solc-remaps` berisi SATU string berisi semua remap
dipisah SPASI dalam satu tanda kutip — flag berulang akan menimpa
(hanya yang terakhir dipakai), koma juga gagal:
```bash
slither contracts --exclude-dependencies --json out.json --solc-remaps \
  "@openzeppelin/contracts/=$D/@openzeppelin/contracts/ @1inch/token-hooks/=$D/@1inch/token-hooks/ @1inch/farming/=$D/@1inch/farming/ @1inch/solidity-utils/=$D/@1inch/solidity-utils/"
```
Slither exit non-zero (mis. 255) saat ada temuan = NORMAL, bukan gagal.
JANGAN baca output mentah ke context. Parse ringkas dengan python:
```bash
python3 -c "
import json
from collections import Counter
d=json.load(open('/tmp/slither-<prog>-<modul>.json'))
dets=d.get('results',{}).get('detectors',[])
print(len(dets), dict(Counter(x.get('impact') for x in dets)))
for x in dets:
    if x.get('impact') in ('High','Medium'):
        print('-', x['impact'], x['check'], '|', (x.get('description') or '')[:160].replace(chr(10),' '))
"
```
Baca HANYA High/Medium. Informational/Optimization di-skip saat triase.

### Gate 3 — Bedah pola berbahaya dengan grep (baca fungsi saja)
```bash
grep -rn -E "call\{value|delegatecall|tx\.origin|block\.timestamp|selfdestruct|approve\(|mint\(|upgradeTo|onlyOwner|onlyRole" <modul>/ --include='*.sol'
```
Untuk tiap hit: baca HANYA fungsi itu (`sed -n '<start>,<end>p' file`),
bukan seluruh file. Jangan pernah `cat` file >150 baris ke context.

### Gate 4 — Triase sebelum PoC (aturan `bug_bounty_triage`)
- Butuh privileged role / admin / operator / multisig? → downgrade.
- Perilaku sudah didokumentasikan / known issue? → buang.
- Ranking: submittability dulu, severity kedua. Satu temuan = satu root cause.
- PoC yang lolos = bukti mekanisme saja, BUKAN bukti payout. Jangan janji nominal.

### Gate 5 — MAKSIMAL satu PoC per run
Hanya kandidat teratas yang dibuat PoC-nya (`forge test` di folder program).
Kalau PoC lolos: STOP, tulis laporan, laporkan ke pengguna.
Kalau gagal: catat kenapa, STOP — jangan pindah ke kandidat kedua di run
yang sama. Satu run = satu modul = satu PoC.

### Gate 6 — Verifikasi live + submit
Verifikasi state on-chain di balik temuan utama dengan `cast` sebelum
submit (kontrak, call, hasil, waktu). Satu laporan per root cause.
Submit HANYA setelah fee/KYC/akun lolos DAN pengguna menyetujui draf persis
yang dikirim. Catat waktu, channel, dan respons tiap laporan.

## Aturan hemat token (keras — jangan dilanggar)

- Jangan baca file .sol utuh >150 baris. Grep + rentang baris saja.
- Jangan masukkan output slither mentah ke context. JSON → python → ringkasan.
- Jangan kerahkan subagent untuk baca kode (tiap agen baca ulang = token dobel).
  Satu agen, berurutan, satu modul per run.
- Jangan audit ulang modul yang tidak berubah: simpan JSON slither + catatan
  di folder program (`~/workspace/bugbounty/<program>/`), pakai ulang.
- Jangan jalankan `npm install`/`npm ci` repo besar tanpa perintah pengguna
  (berat + makan waktu); tawarkan dulu.
- Stop dan lapor saat budget run habis: sebut modul yang sudah diaudit,
  kandidat yang ketemu, dan apa yang belum disentuh.

## Laporan per run (format singkat)

```
Program: <nama> | Modul: <path> | LoC: <n> | Slither: H<x> M<y> L<z>
Kandidat:
1. <judul> — <severity> — privileged? <ya/tidak> — design counter? <ada/tidak> — PoC: <lolos/gagal/belum>
Token: file dibaca <n>, baris dibaca ~<n>, slither JSON <n> temuan
Belum disentuh: <modul lain>
```

## Skill terkait

- `bug_bounty_triage` — gate program + triase temuan (baca dulu tiap run).
- `bsc-contract-audit` — audit read-only kontrak/NFT/mint BSC.
- `launch-curve-audit` — audit bonding-curve/tranche launch.
- `on-chain-safety-rails` — selalu aktif saat ada transaksi.

## Bukti alat jalan (2026-11-18)

Kontrak uji Vault.sol (reentrancy + arbitrary-send + tx.origin sengaja
ditanam): slither menemukan ketiganya — High reentrancy-eth, High
arbitrary-send-eth, Medium tx-origin — dalam <1 detik, 0 token LLM
untuk membaca kode. `forge`/`cast` 1.9.0, `solc` 0.8.24 terverifikasi.
