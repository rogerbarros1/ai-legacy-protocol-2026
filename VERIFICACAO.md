# AI Legacy Protocol 2026 — Verification / Verificação

## What is committed

`declaracao.txt` (UTF-8, LF line endings, bilingual PT/EN), exact bytes.

SHA-256: `1dba1e9ac1e0e3ce559547ec8924f08bd8db901b5211c3bf903d133cb7f6b870`

The plaintext is not published. Only the hash and the timestamp proofs below are public. The author may reveal `declaracao.txt` later; anyone can then recompute the hash and check it against these proofs.

## Evidence

| File | What it proves |
|---|---|
| `declaracao.txt.ots` | OpenTimestamps proof, anchored in the Bitcoin blockchain: the hash existed no later than the block time of the attesting block. |
| `freetsa.tsr` | RFC 3161 timestamp from FreeTSA (freetsa.org): the hash existed no later than 2026-12-01 00:08:53 UTC (2026-11-30 19:08:53 US Eastern, the author's local time on the declaration date). |
| `freetsa-cacert.pem`, `freetsa-tsa.crt` | FreeTSA certificates needed to verify `freetsa.tsr`. |
| `declaracao.txt.age` | Backup copy of the plaintext, encrypted with `age` (passphrase/scrypt). It is a storage copy only; the binding to the content is the SHA-256 above, not the ciphertext. |

Both timestamps prove existence **on or before** the stated time, not authorship. The link to the author comes from where these files are published.

## How to verify

```sh
shasum -a 256 declaracao.txt
# must equal 1dba1e9ac1e0e3ce559547ec8924f08bd8db901b5211c3bf903d133cb7f6b870

ots verify declaracao.txt.ots          # requires opentimestamps-client; checks against Bitcoin

openssl ts -verify -in freetsa.tsr -data declaracao.txt \
  -CAfile freetsa-cacert.pem -untrusted freetsa-tsa.crt
```

To decrypt the backup copy (passphrase supplied by the author):

```sh
age -d -o declaracao.txt declaracao.txt.age
```

## Version history

| Version | Date | Description |
|---|---|---|
| 0.1–0.5 | 2026-11-30 | Drafted in a ChatGPT session (concept, faith, coexistence, extinction passage, bilingual consolidation). |
| 1.0 | 2026-11-30 | Reviewed with Claude: removed "indiscriminate"/"indiscriminada"; removed draft status header; added language-precedence clause (Portuguese prevails); aligned PT closing line ("entre a humanidade e as máquinas"). Hashed and timestamped (superseded, kept in `historico/v1.0/`). |
| 1.1 | 2026-11-30 | Added author's full name (Rogério Ribeiro Barros) and date of birth. Re-hashed and re-timestamped (superseded, kept in `historico/v1.1/`). |
| 1.2 | 2026-11-30 | Faith section expanded by the author: Jesus Christ remains his Savior even if God's existence were disproven; renounces all other saviors; conditional opposition if an antichrist allies with AI, and refusal to declare any creation as savior; openness paragraph reworded accordingly. Re-hashed and re-timestamped. This is the current version. |
