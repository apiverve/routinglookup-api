# [Routing Number Lookup API](https://apiverve.com/marketplace/routinglookup?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)

Routing Number Lookup is a bank routing number lookup and validation API for US ABA numbers. It checks the check digit, finds the bank name and state, identifies the routing type and Federal Reserve district, and says whether the number takes FedACH payments and Fedwire transfers, while paid plans add full street addresses, branch details, Fedwire and ACH directory details, and replacement numbers.

The Routing Number Lookup API provides a simple, reliable way to integrate routing number lookup functionality into your applications. Built for developers who need production-ready routing number lookup capabilities without the complexity of building from scratch.

**[View API Details →](https://apiverve.com/marketplace/routinglookup?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![API Status](https://img.shields.io/badge/Status-Active-green.svg)](https://apiverve.com/marketplace/routinglookup?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
[![Method](https://img.shields.io/badge/Method-GET-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Multi--Platform-orange.svg)](#installation)

**Available on:**
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@apiverve/routinglookup)
[![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat&logo=nuget&logoColor=white)](https://www.nuget.org/packages/APIVerve.API.RoutingNumberLookup)
[![PyPI](https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=python&logoColor=white)](https://pypi.org/project/apiverve-routinglookup/)
[![RubyGems](https://img.shields.io/badge/RubyGems-E9573F?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/apiverve_routinglookup)
[![Packagist](https://img.shields.io/badge/Packagist-F28D1A?style=flat&logo=packagist&logoColor=white)](https://packagist.org/packages/apiverve/routinglookup)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](#-go)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)](https://pub.dev/packages/apiverve_routinglookup)
[![JitPack](https://img.shields.io/badge/JitPack-2E7D32?style=flat&logo=android&logoColor=white)](#-android-jitpack)

---

## Quick Start

### Using JavaScript

```javascript
async function callRoutingNumberLookupAPI() {
    try {
        const params = new URLSearchParams({
            routing: '121000358'
        });

        const response = await fetch(`https://api.apiverve.com/v1/routinglookup?${params}`, {
            method: 'GET',
            headers: {
                'x-api-key': 'YOUR_API_KEY_HERE'
            }
        });

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Error:', error);
    }
}

callRoutingNumberLookupAPI();
```

### Using cURL

```bash
curl -X GET "https://api.apiverve.com/v1/routinglookup?routing=121000358" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

**Get your API key:** [https://apiverve.com](https://apiverve.com)

**📁 For more examples, see the [examples folder](./examples/)**

---

## Installation

Choose your preferred programming language:

### 📦 NPM (JavaScript/Node.js)

```bash
npm install @apiverve/routinglookup
```

[**View NPM Package →**](https://www.npmjs.com/package/@apiverve/routinglookup) | [**Package Code →**](./npm/)

---

### 🔷 NuGet (.NET/C#)

```bash
dotnet add package APIVerve.API.RoutingNumberLookup
```

[**View NuGet Package →**](https://www.nuget.org/packages/APIVerve.API.RoutingNumberLookup) | [**Package Code →**](./nuget/)

---

### 🐍 Python (PyPI)

```bash
pip install apiverve-routinglookup
```

[**View PyPI Package →**](https://pypi.org/project/apiverve-routinglookup/) | [**Package Code →**](./python/)

---

### 💎 Ruby (RubyGems)

```bash
gem install apiverve_routinglookup
```

[**View RubyGems Package →**](https://rubygems.org/gems/apiverve_routinglookup) | [**Package Code →**](./ruby/)

---

### 🐘 PHP (Packagist)

```bash
composer require apiverve/routinglookup
```

[**View Packagist Package →**](https://packagist.org/packages/apiverve/routinglookup) | [**Package Code →**](./php/)

---

### 🎯 Dart (pub.dev)

```bash
dart pub add apiverve_routinglookup
```

[**View pub.dev Package →**](https://pub.dev/packages/apiverve_routinglookup) | [**Package Code →**](./dart/)

---

### 🤖 Android (JitPack)

```gradle
implementation 'com.github.apiverve:routinglookup-api:1.0.0'
```

[**Package Code →**](./android/)

---

### 🐹 Go

```bash
go get github.com/apiverve/routinglookup-api/go
```

[**Package Code →**](./go/)

---

## Why Use This API?

| Feature | Benefit |
|---------|---------|
| **Multi-language SDKs** | Native packages for JavaScript, Python, C#, Go, and Android |
| **Simple Integration** | Single API key authentication, consistent response format |
| **Production Ready** | 99.9% uptime SLA, served from 24 global regions |
| **Comprehensive Docs** | Full examples, OpenAPI spec, and dedicated support |

---

## Documentation

- 🏠 **API Home:** [Routing Number Lookup API](https://apiverve.com/marketplace/routinglookup?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 📚 **API Reference:** [docs.apiverve.com/ref/routinglookup](https://docs.apiverve.com/ref/routinglookup)
- 📖 **OpenAPI Spec:** [openapi.yaml](./openapi.yaml)
- 💡 **Examples:** [examples/](./examples/)

---

## What Can You Build?

The Routing Number Lookup API is commonly used for:

- **Web Applications** - Add routing number lookup features to your frontend or backend
- **Mobile Apps** - Native SDKs for Android development
- **Automation** - Integrate with n8n, Zapier, or custom workflows
- **SaaS Products** - Enhance your product with routing number lookup capabilities
- **Data Pipelines** - Process and analyze data at scale

---

## API Reference

### Authentication
All requests require an API key in the header:
```
x-api-key: YOUR_API_KEY_HERE
```

Get your API key: [https://apiverve.com](https://apiverve.com)

### Response Format

Every APIVerve endpoint returns the same envelope — check `status`, then read `data`:

```json
{
  "status": "ok",
  "error": null,
  "data": { ... }
}
```

### Example Response

A real response from the Routing Number Lookup API:

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "routing_number": "121000358",
    "office_code": "O",
    "record_type_code": "1",
    "new_routing_number": "000000000",
    "bank": "BANK OF AMERICA, N.A.",
    "address": "8001 VILLA PARK DRIVE",
    "city": "HENRICO",
    "state": "VA",
    "zip": "23228",
    "zip_extension": "0000",
    "country": "US",
    "federal_reserve_district": "San Francisco",
    "federal_reserve_district_number": 12,
    "federal_reserve_states": [
      "AK",
      "AS",
      "AZ",
      "CA",
      "GU",
      "HI",
      "ID",
      "MP",
      "NV",
      "OR",
      "UT",
      "WA"
    ],
    "address_in_district": false,
    "states_served": [
      "CA"
    ],
    "latitude": 37.621745,
    "longitude": -77.48896,
    "timezone": "America/New_York",
    "routing_type": "primary",
    "is_valid_checksum": true,
    "routing_analysis": {
      "is_head_office": true,
      "is_branch": false,
      "is_federal_reserve_bank": false,
      "is_active": true,
      "replaced_by": null
    },
    "ach_participant": true,
    "fedwire_participant": true,
    "ach": {
      "servicing_frb_number": "121000374",
      "servicing_fed_office": "Federal Reserve Bank of San Francisco",
      "record_type_code": "1",
      "change_date": "2010-10-13"
    },
    "fedwire": {
      "telegraphic_name": "BK AM SF",
      "funds_transfer_eligible": true,
      "book_entry_securities_eligible": false
    },
    "swift_codes": [
      "BOFAUS3DAU2",
      "BOFAUS3DAUS",
      "BOFAUS3DCCD",
      "BOFAUS3DCRD",
      "BOFAUS3DEQN",
      "BOFAUS3DFPS",
      "BOFAUS3DHK2",
      "BOFAUS3DHKG",
      "BOFAUS3DIND",
      "BOFAUS3DJAP",
      "BOFAUS3DKOR",
      "BOFAUS3DSG2",
      "BOFAUS3DSG3",
      "BOFAUS3DSG4",
      "BOFAUS3DSHA",
      "BOFAUS3DSIG",
      "BOFAUS3DTAI",
      "BOFAUS3DTSY",
      "BOFAUS3M",
      "BOFAUS3N",
      "BOFAUS3NINQ",
      "BOFAUS3NLMA",
      "BOFAUS3NLTS",
      "BOFAUS3NTRS",
      "BOFAUS6H",
      "BOFAUS6N",
      "BOFAUS6NCAN",
      "BOFAUS6NGFX",
      "BOFAUS6NLON",
      "BOFAUS6S",
      "BOFAUS6SBND",
      "BOFAUS6SFCD",
      "BOFAUS6SGCI",
      "BOFAUS6SGDS",
      "BOFAUS6SIGC",
      "BOFAUS6SINQ",
      "BOFAUS6SIPB",
      "BOFAUS6SMET",
      "BOFAUS6SSFX",
      "BOFAUSV1",
      "BOFAUSV1UST"
    ]
  }
}
```

---

## Support & Community

- 🏠 **API Home**: [Routing Number Lookup API](https://apiverve.com/marketplace/routinglookup?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 💬 **Support**: [https://apiverve.com/contact](https://apiverve.com/contact)
- 🐛 **Issues**: [GitHub Issues](../../issues)
- 📖 **Documentation**: [https://docs.apiverve.com](https://docs.apiverve.com)
- 🌐 **Website**: [https://apiverve.com](https://apiverve.com)

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

For security concerns, please review our [Security Policy](SECURITY.md).

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with ❤️ by [APIVerve](https://apiverve.com)

Copyright © 2026 APIVerve. All rights reserved.
