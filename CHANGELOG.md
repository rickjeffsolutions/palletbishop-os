# Changelog

All notable changes to PalletBishop are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-30

- Fixed a bug where phytosanitary certificates with non-Latin characters in the issuing authority field would silently fail validation and drop the record entirely — this was affecting some users importing EU certificates (#1337)
- Rotterdam port detention alerts were firing 24 hours late due to a timezone offset issue I introduced in 2.4.0, sorry about that (#1341)
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added bulk import for ISPM 15 heat treatment records — you can now upload a CSV of treatment timestamps and kiln temperatures and PalletBishop will match them to open batches automatically (#1298)
- Fumigation certificate expiry tracking now accounts for methyl bromide vs. heat treatment differently since they have different validity windows depending on destination country; this was long overdue (#1304)
- Dashboard now shows a 14-day lookahead for batches at risk of phytosanitary expiry before their scheduled departure, not just batches already flagged
- Performance improvements

---

## [2.3.2] - 2025-11-03

- Patched the certificate PDF renderer which was cutting off the IPPC mark stamp on certain A4 templates — several users reported their docs were getting rejected at inspection because of this and I feel terrible it took me this long to catch (#892)
- Country compliance rules updated for Chile, South Korea, and Australia; Australia in particular tightened their treatment temperature minimums earlier this year (#901)

---

## [2.2.0] - 2025-08-19

- Forwarder portal is live — freight forwarders can now log in with a read-only link and pull certs directly instead of you having to email them a PDF every single time (#441)
- Added support for tracking multiple treatment facilities per batch, which apparently a lot of larger operations need and I somehow missed during planning
- Fax-to-record ingestion (beta): point a eFax number at PalletBishop and it will attempt to parse inbound phytosanitary docs and create draft records; works maybe 80% of the time depending on scan quality, but 80% is better than manually typing it in
- Various UI fixes to the batch detail view