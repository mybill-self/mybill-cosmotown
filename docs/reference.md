# Cosmotown integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `cosmotown`
- Class: `Modules\DomainProviders\Cosmotown\CosmotownRegistrar`
- Installed path: `modules/domain_providers/cosmotown/CosmotownRegistrar.php`

## Capabilities reported to MyBill

- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy
- `dns` — manage DNS records

## Settings

- `api_key` (password), required — API Key. Cosmotown → My Account → Reseller API. If your account shows an IP allow list, add this server's public IP there.
- `coupon` (text) — Coupon code. Optional Cosmotown coupon applied to registrations and renewals.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
