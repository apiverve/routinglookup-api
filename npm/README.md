# Routing Number Lookup API

Routing Number Lookup is a bank routing number lookup and validation API for US ABA numbers. It checks the check digit, finds the bank name and state, identifies the routing type and Federal Reserve district, and says whether the number takes FedACH payments and Fedwire transfers, while paid plans add full street addresses, branch details, Fedwire and ACH directory details, and replacement numbers.

[![npm version](https://img.shields.io/npm/v/@apiverve/routinglookup.svg)](https://www.npmjs.com/package/@apiverve/routinglookup)

This is a JavaScript wrapper for the [Routing Number Lookup API](https://apiverve.com/marketplace/routinglookup?utm_source=npm&utm_medium=referral&utm_content=readme)

---

## Installation

Using npm:
```shell
npm install @apiverve/routinglookup
```

Using yarn:
```shell
yarn add @apiverve/routinglookup
```

---

## Configuration

Before using the Routing Number Lookup API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=npm&utm_medium=referral&utm_content=readme)

---

## Quick Start

[Get started with the Quick Start Guide](https://docs.apiverve.com/quickstart?utm_source=npm&utm_medium=referral&utm_content=readme)

The Routing Number Lookup API documentation is found here: [https://docs.apiverve.com/ref/routinglookup](https://docs.apiverve.com/ref/routinglookup?utm_source=npm&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```javascript
const routinglookupAPI = require('@apiverve/routinglookup');
const api = new routinglookupAPI({
    api_key: '[YOUR_API_KEY]'
});
```

---

## Usage

---

### Perform Request

Using the API is simple. All you have to do is make a request. The API will return a response with the data you requested.

```javascript
var query = {
  routing: "121000358"
};

api.execute(query, function (error, data) {
    if (error) {
        return console.error(error);
    } else {
        console.log(data);
    }
});
```

---

### Using Promises

You can also use promises to make requests. The API returns a promise that you can use to handle the response.

```javascript
var query = {
  routing: "121000358"
};

api.execute(query)
    .then(data => {
        console.log(data);
    })
    .catch(error => {
        console.error(error);
    });
```

---

### Using Async/Await

You can also use async/await to make requests. The API returns a promise that you can use to handle the response.

```javascript
async function makeRequest() {
    var query = {
  routing: "121000358"
};

    try {
        const data = await api.execute(query);
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}
```

---

## Example Response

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

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=npm&utm_medium=referral&utm_content=readme).

---

## Updates

Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=npm&utm_medium=referral&utm_content=readme) and [Privacy Policy](https://apiverve.com/privacy?utm_source=npm&utm_medium=referral&utm_content=readme).

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
