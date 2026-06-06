[Bulk Address Parser](https://apify.com/inquisitive_sarangi/bulk-address-parser?fpr=data)

# What is Address Parser?

Address Parser is an NLP tool that can parse unstructured address string into clean and structure address object.You can also export listings to JSON/CSV or any other as format
supported by Apify.

# Input

Click on the input tab for a full explanation of input in JSON.

**Input sample**

```
{
    "addresses": [
        "257 Fireweed Ln Ketchikan Alaska 99901 USA",
        "3448 Ile De France St #242, Fort Wainwright, Alaska 99703, USA",
    ],
    "batchSize": 20
}
```

### Required:

**addresses** - you can provide in a list of address strings.

**Output sample**

```
[
    {
        "state": "alaska",
        "building_number": "257",
        "country": "usa",
        "city": "ketchikan",
        "street": "fireweed ln",
        "zipcode": "99901"
    },
    {
        "unit": "#242",
        "state": "alaska",
        "building_number": "3448",
        "country": "usa",
        "city": "fort wainwright",
        "street": "ile de france st",
        "zipcode": "99703"
    }
]
```

# Fields

**NOTE**: as Address Parse is NLP based there can be results that might not match reality 100%.

- building_name
- category
- nearby
- building_number
- street
- unit
- pobox
- zipcode
- suburb
- city
- district
- floor
- state
- county
- country
- staircase
- region