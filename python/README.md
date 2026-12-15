Routing Number Lookup API
============

Routing Number Lookup is a bank routing number lookup and validation API for US ABA numbers. It checks the check digit, finds the bank name and state, identifies the routing type and Federal Reserve district, and says whether the number takes FedACH payments and Fedwire transfers, while paid plans add full street addresses, branch details, Fedwire and ACH directory details, and replacement numbers.


[![PyPI version](https://img.shields.io/pypi/v/apiverve-routingnumberlookup.svg)](https://pypi.org/project/apiverve-routingnumberlookup/)

This is a Python wrapper for the [Routing Number Lookup API](https://apiverve.com/marketplace/routinglookup?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Installation

Using `pip`:

```bash
pip install apiverve-routingnumberlookup
```

Using `pip3`:

```bash
pip3 install apiverve-routingnumberlookup
```

---

## Configuration

Before using the Routing Number Lookup API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```python
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient

# Initialize the client with your APIVerve API key
api = RoutinglookupAPIClient("[YOUR_API_KEY]")

query = { "routing": "121000358" }

try:
    # Make the API call
    result = api.execute(query)

    # Print the result
    print(result)
except Exception as e:
    print(f"Error: {e}")
```

---

## Usage

The Routing Number Lookup API documentation is found here: [https://docs.apiverve.com/ref/routinglookup](https://docs.apiverve.com/ref/routinglookup?utm_source=pypi&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```python
# Import the client module
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient

# Initialize the client with your APIVerve API key
api = RoutinglookupAPIClient("[YOUR_API_KEY]")
```

---

## Perform Request

Using the API client, you can perform requests to the API.

###### Define Query

```python
query = { "routing": "121000358" }
```

###### Simple Request

```python
# Make a request to the API
result = api.execute(query)

# Print the result
print(result)
```

###### Example Response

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

## Error Handling

The API client provides comprehensive error handling through the `RoutinglookupAPIClientError` exception. Here are some examples:

### Basic Error Handling

```python
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient, RoutinglookupAPIClientError

api = RoutinglookupAPIClient("[YOUR_API_KEY]")

query = { "routing": "121000358" }

try:
    result = api.execute(query)
    print("Success!")
    print(result)
except RoutinglookupAPIClientError as e:
    print(f"API Error: {e.message}")
    if e.status_code:
        print(f"Status Code: {e.status_code}")
    if e.response:
        print(f"Response: {e.response}")
```

### Handling Specific Error Types

```python
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient, RoutinglookupAPIClientError

api = RoutinglookupAPIClient("[YOUR_API_KEY]")

query = { "routing": "121000358" }

try:
    result = api.execute(query)

    # Check for successful response
    if result.get('status') == 'success':
        print("Request successful!")
        print(result.get('data'))
    else:
        print(f"API returned an error: {result.get('error')}")

except RoutinglookupAPIClientError as e:
    # Handle API client errors
    if e.status_code == 401:
        print("Unauthorized: Invalid API key")
    elif e.status_code == 429:
        print("Rate limit exceeded")
    elif e.status_code >= 500:
        print("Server error - please try again later")
    else:
        print(f"API error: {e.message}")
except Exception as e:
    # Handle unexpected errors
    print(f"Unexpected error: {str(e)}")
```

### Using Context Manager (Recommended)

The client supports the context manager protocol for automatic resource cleanup:

```python
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient, RoutinglookupAPIClientError

query = { "routing": "121000358" }

# Using context manager ensures proper cleanup
with RoutinglookupAPIClient("[YOUR_API_KEY]") as api:
    try:
        result = api.execute(query)
        print(result)
    except RoutinglookupAPIClientError as e:
        print(f"Error: {e.message}")
# Session is automatically closed here
```

---

## Advanced Features

### Debug Mode

Enable debug logging to see detailed request and response information:

```python
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient

# Enable debug mode
api = RoutinglookupAPIClient("[YOUR_API_KEY]", debug=True)

query = { "routing": "121000358" }

# Debug information will be printed to console
result = api.execute(query)
```

### Manual Session Management

If you need to manually manage the session lifecycle:

```python
from apiverve_routingnumberlookup.apiClient import RoutinglookupAPIClient

api = RoutinglookupAPIClient("[YOUR_API_KEY]")

query = { "routing": "121000358" }

try:
    result = api.execute(query)
    print(result)
finally:
    # Manually close the session when done
    api.close()
```

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=pypi&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=pypi&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
