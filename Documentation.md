# Overview
This page documents the CSAF folder structure in use and specifies which files are publicly accessible and which are protected. The files can also be found in the distribution repository at https://github.com/csaf-testsuite/distribution/tree/Providerstructure.

# Server Configuration
This section outlines the required server settings to achieve full CSAF compliance.

| Status | Task                                                            | CSAF Req | Comments                          |
|--------|-----------------------------------------------------------------|----------|-----------------------------------|
|        | Enforce HTTPS (TLS 1.2+, HSTS recommended)                      | 3        | #PR 2                             |
|        | Disable HTTP fallback / prevent mixed-content links             | 3        |                                   |
|        | Require access control for TLP:AMBER / TLP:RED                  | 5        | #PR 1                             |
| X      | Serve CSAF files with `Content-Type: application/json; charset=utf-8` | —        | Chapter 5.2 “Media types”         |
|        | No redirects except 30x HTTP headers                            | 6        |  postponed, discussion needed                                 |
| X      | Enable directory listings on CSAF folders                       | 14       |                                   |
|        | DNS config                                                      | 10       | postponed                         |

# Access Level Overview
This subsection lists the relevant folders and files and marks whether each is publicly accessible or protected.

```
.
├── csaf
│   ├── amber                          # PROTECTED (complete folder)
│   │   ├── 2018
│   │   │   ├── amber_3.json
│   │   │   ├── amber_3.json.asc
│   │   │   ├── amber_3.json.sha256
│   │   │   └── amber_3.json.sha512
│   │   ├── 2019
│   │   │   ├── amber_2.json
│   │   │   ├── amber_2.json.asc
│   │   │   ├── amber_2.json.sha256
│   │   │   └── amber_2.json.sha512
│   │   ├── 2020
│   │   │   ├── amber_1.json
│   │   │   ├── amber_1.json.asc
│   │   │   ├── amber_1.json.sha256
│   │   │   └── amber_1.json.sha512
│   │   ├── category-amber.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-amber.json
│   │   └── index.txt
│   ├── green                           # PUBLIC, optional: PROTECTED (complete folder)
│   │   ├── 2018
│   │   │   ├── green_3.json
│   │   │   ├── green_3.json.asc
│   │   │   ├── green_3.json.sha256
│   │   │   └── green_3.json.sha512
│   │   ├── 2019
│   │   │   ├── green_2.json
│   │   │   ├── green_2.json.asc
│   │   │   ├── green_2.json.sha256
│   │   │   └── green_2.json.sha512
│   │   ├── 2020
│   │   │   ├── green_1.json
│   │   │   ├── green_1.json.asc
│   │   │   ├── green_1.json.sha256
│   │   │   └── green_1.json.sha512
│   │   ├── category-green.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-green.json
│   │   └── index.txt
│   ├── openpgp
│   │   └── publickey.asc
│   ├── provider-metadata.json        # PUBLIC
│   ├── red                           # PROTECTED (complete folder)
│   │   ├── 2018
│   │   │   ├── red_3.json
│   │   │   ├── red_3.json.asc
│   │   │   ├── red_3.json.sha256
│   │   │   └── red_3.json.sha512
│   │   ├── 2019
│   │   │   ├── red_2.json
│   │   │   ├── red_2.json.asc
│   │   │   ├── red_2.json.sha256
│   │   │   └── red_2.json.sha512
│   │   ├── 2020
│   │   │   ├── red_1.json
│   │   │   ├── red_1.json.asc
│   │   │   ├── red_1.json.sha256
│   │   │   └── red_1.json.sha512
│   │   ├── category-red.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-red.json
│   │   └── index.txt
│   ├── service.json                   # PUBLIC
│   └── white                          # PUBLIC (complete folder)
│       ├── 2018
│       │   ├── white_3.json
│       │   ├── white_3.json.asc
│       │   ├── white_3.json.sha256
│       │   └── white_3.json.sha512
│       ├── 2019
│       │   ├── white_2.json
│       │   ├── white_2.json.asc
│       │   ├── white_2.json.sha256
│       │   └── white_2.json.sha512
│       ├── 2020
│       │   ├── white_1.json
│       │   ├── white_1.json.asc
│       │   ├── white_1.json.sha256
│       │   └── white_1.json.sha512
│       ├── category-white.json
│       ├── changes.csv
│       ├── csaf-feed-tlp-white.json
│       └── index.txt
└── security.txt                       # PUBLIC
```
