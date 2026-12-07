# Cosmotown for MyBill

Cosmotown reseller API. Register, transfer, renew, sync, nameservers, transfer lock, auth code, privacy and DNS records.

This is the official Cosmotown domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Cosmotown website: https://cosmotown.com

## What it does

- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Manage DNS records

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Cosmotown** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Cosmotown credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Coupon code | text | No |

- **API Key** — Cosmotown → My Account → Reseller API. If your account shows an IP allow list, add this server's public IP there.
- **Coupon code** — Optional Cosmotown coupon applied to registrations and renewals.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-cosmotown/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
