# Indexing Summary Holdings

Currently handled by [a special processor](https://github.com/psu-libraries/psulib_traject/blob/main/lib/psulib_traject/processors/summary_holdings.rb) **2024-04**

First, what are summary holdings? Summary holdings provide information "at a glance" regarding our journals, magazines, newspapers, and other periodicals. For example, if we have over 100 volumes, the summary holdings could provide you with the basic, helpful information: 1893-1922; 1931-1935; 1937-1992; Indexes to 1980-1990. --- which helps you know you won't find anything more recent than 1992 and there are some gaps.

It might also explain what a call number like "Periodical" means -- e.g. that we have "Current issue" or "Current year only."

## What Summary Holdings Consist Of

Summary holdings consist of "units" with some combination of the following 3 fields:

* 852 - the location data and call number of these holdings (required)
* 866 - the actual holdings information (common)
* 867 - holdings information about supplemental material (uncommon)
* 868 - holdings information about indexes (uncommon)

| Field | subfield | label | expectation | notes |
| --- | --- | --- | --- | --- |
| **852** | a | n/a | United States library code | we can ignore this because it's at the level of "Penn State" |
|  | b | Library | _our_ library code | e.g. `YORK` or `NEWKEN` or `UP-ANNEX` |
|  | c | Location | _our_ location code | e.g. `CATO-2` or `STACKS-YK` or `MFILM-NML` |
|  | hi | Call Number | call number (essentially text string) | call number associated with the holdings, such as `Microfilm E158` or `Periodical` - the 852 may or may not contain an "i" but the "i" should just be indexed for display in conjunction with the "h" -- be sure that spacing looks right. |
| **866** | ATOZ | Holdings Summary | display information for holdings | a long text string | 
| **867** | ATOZ | Supplemental | display information for supplement holdings | a long text string |
| **868** | ATOZ | Index | display information for holdings of indexes | a long text string |

(text strings may be _quite_ long as repetition is based on a difference in the material, not the fact that a list is going on _forever_ -- so you'll see repetitions here which are "supplemental filmings," for example, which are probably duplicates.)

## Why Summary Holdings Are Weird

Summary holdings fields will group and may repeat in a record. It's best to think of them as "units". Each unit is connected to a unique location. Each location _should_ only have one unit associated with it.

Each "unit" begins with an 852 but the 866, 867, and 868 may recur multiple times in a "unit" (mostly just the 866). Some very basic examples of how this might look:

```
852 (unit 1)
866
852 (unit 2) 
866
866
852 (unit 3)
866
867
852 (unit 4)
866
866
868
```

```
852 (unit 1)
866
868
```

```
852 (unit 1)
866 
867
852 (unit 2)
866
```

```
852 (unit 1)
867 
```

## What We Can Expect

These are things we should be able to expect when parsing holdings:

1. Each holding "unit" will begin with an 852 which ties it to a specific location. (1,1)
2. Each holding "unit" may contain one or more 866s (0,~)
3. Each holding "unit" may contain one or more 867s (0,~)
4. Each holding "unit" may contain one or more 868s (0,~)
5. Within each holding "unit" the MARC fields will be in order (so we could test for each one's existence if there's more than one 852)

It is _unlikely_ that a unit will be just 852 and 867 or that it will contain repeating 867s or 868s, but we should not rule out these possibilities. Repetition is primarily based around any differentiation in the data, not length. Note: I don't have proof that 867 or 868 ever repeat within a unit, I just also don't have proof that they don't--we could analyze the data if that would be helpful, but since 866 can also repeat it makes about as much sense just to plan for three possibly-repeating fields.

## Sample Data

### Edge Cases

These edge cases were handled in 2023.

#### 126670

Location is same, but call # is different (Dewey vs. LC

```json
[
  {
    "UP-ANNEX": {
      "ANNEX": [
        {
          "call_number": "TN823.P4 M3",
          "summary": [
            "1952, 1957, 1962"
          ],
          "supplement": [],
          "index": []
        },
        {
          "call_number": "338.272 An86m",
          "summary": [
            "1948, 1953, 1955, 1958, 1960"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 3865799

Everything except |i ("Item part") repeats:

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "AN302.B48 B48",
          "summary": [
            "Jan.1906-Apr.1906"
          ],
          "supplement": [],
          "index": []
        },
        {
          "call_number": "AN302.B48 D35",
          "summary": [],
          "supplement": [
            "Bridge suppl. (Nov.16,1921)"
          ],
          "index": []
        }
      ]
    }
  }
]
```

### Structured Fields

These were the records originally used as structures. This is the current indexed data as of April 2024.

* Contain 866: 1846251, 2702238, 762960, 811044, 483004
* Contain 867: 1681275, 1979901, 1994409, 2004296, 2065914, 15417033, 15417373, 2701356, 2701384, 3276182, 2701588, 2701834
* Contain 868: 1199576, 821732, 189479

```json
[
  {
    "library": "",
    "location": "",
    "call": "",
    "summary": [],
    "supplement": [],
    "index": []
  }
]
```

#### 1846251

```json
[
  {
    "UP-SPECCOL": {
      "SPC-CATOII": [
        {
          "call_number": "HD6515.P4 I5 F",
          "summary": [
            "v.12(1956/57)-v.40:1-7/8(1984)"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 2702238

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "v.1 no.1 1970-v.1 no.15 1970 (reel 64:2), v.1 no.16 1971-v.2 no.4 1971 (reel 84:4), v.2 no.5 1972-v.3 no.4 1972 (reel 110:4), v.3 no.5 1973-v.4 no.2 1973 (reel 139:5), v.4 no.3 1974-v.4 no.12 (reel 166:2), v.5 no.1 1975-v.5 no.10 1975 (reel 188:4), v.5 no.11 1976-v.6 no.9 1976 (reel 215:7), v.6 no.10 1977-v.8 no.4 1978 (reel 244:2), v.8 no.1 1978 (2nd filming)-v.8 no.11 1978 (reel 273:5), v.9 no.1 1979-v.10 no.4 1980 (reel 305:7), v.10 no.5 1980-v.10 no.11 1980 (reel 335:5), v.11 no.1 1981-v.11 no.11 (reel 365:1), v.12 no.1 1982-v.12 no.11 1982 (reel 393:5), v.13 no.1 1983-v.13 no.11 1983 (reel 418:4), v.14 no.1 1984-v.14 no.11 1984 (reel 440:6), v.14 no.12 1985 (reel 469:2), v.15 no.2 1985-v.15 no.11 1985 (reel 469:2)",
            "Second filmings: v.11 no.2 1981-v.11 no.4 1981 (reel 335:5)"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 762960

```json
[
  {
    "UP-ANNEX": {
      "ANNEX": [
        {
          "call_number": "QA1 .C73",
          "summary": [
            "v.1(1934)-v.21(1969)"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "UP-PAMS": {
      "BDJNL-PM": [
        {
          "call_number": "QA1 .C73",
          "summary": [
            "v.22(1970)-v.148(2012)"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 811044

```json
[
  {
    "UP-ANNEX": {
      "CATO-2": [
        {
          "call_number": "HX1 .M3",
          "summary": [
            "v.45(1981)-v.66(2002)"
          ],
          "supplement": [],
          "index": []
        }
      ],
      "CATO-PARK": [
        {
          "call_number": "HX1 .M53",
          "summary": [
            "v.36 (Aug.11) 1972-v.44 1980"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "v.32 no.1 1968-v.34 no.48 1970 (reel 62:1)",
            "Duplicate filmings: v.33 no.6 1969-v.33 no.9 1969 (reel 38:5), v.33 no.22 1969 (reel 38:5)"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 483004

```json
[
  {
    "SHENANGO": {
      "STACKS-SV": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current 2 Years only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "ABINGTON": {
      "STACKS-AB": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current 3 months"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "WSCRANTON": {
      "STACKS-WS": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current 6 Months only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "WILKESBAR": {
      "STACKS-WB": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current Year only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "BEAVER": {
      "STACKS-BR": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current 5 Years only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "NEWKEN": {
      "STACKS-NK": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current Issue only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "YORK": {
      "STACKS-YK": [
        {
          "call_number": "Periodical",
          "summary": [
            "Current 3 Years only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    },
    "ALTOONA": {
      "STACKS-AA": [
        {
          "call_number": "AP2 .P417",
          "summary": [
            "Current Issue only"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```


#### 1681275

```json
[
  {
    "UP-SPECCOL": {
      "RARE-BOOK": [
        {
          "call_number": "ML156 .C6",
          "summary": [
            "1926"
          ],
          "supplement": [
            "Jan.1927"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 1979901

```json
[
  {
    "UP-SPECCOL": {
      "HUNTINGTON": [
        {
          "call_number": "F497.H74 O35",
          "summary": [
            "1965, 1973, 1981, 1988, 1993, 1996, 2000"
          ],
          "supplement": [
            "1988"
          ],
          "index": []
        }
      ],
      "SPC-CATOII": [
        {
          "call_number": "F497.H74 O35",
          "summary": [
            "1965, 1973, 1981, 1981 suppl., 1988, 1988 suppl., 1993, 1999, 2000, 2005"
          ],
          "supplement": [],
          "index": []
        }
      ],
      "HOSTETLER": [
        {
          "call_number": "F497.H74 O35",
          "summary": [
            "1973, 1981"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 1994409

```json
[
  {
    "UP-PAT": {
      "PATERNO-4": [
        {
          "call_number": "SB320.43.B7 H67",
          "summary": [
            "v.1:no.2(1983), v.2:no.2(1984), v.3:no.2(1985)"
          ],
          "supplement": [
            "v.2:no.1(1984) suppl."
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 2004296

```json
[
  {
    "UP-PAT": {
      "DOC-INTL": [
        {
          "call_number": "UN/E/",
          "summary": [
            "1986:suppl.1-1986:suppl.11, 1986:suppl.13-1987:suppl.15, 1987:suppl.17-1988:suppl.12, 1988:suppl.14-1989:suppl.15, 1990:suppl.1-1990:suppl.3, 1990:suppl.5-1990:suppl.12, 1990:suppl.14, 1991:suppl.2-1991:suppl.3, 1991:suppl.5-1991:suppl.15, 1992:suppl.1-1992:suppl.3, 1992:suppl.5-1992:suppl.12, 1992:suppl.15-1993:suppl.12, 1993:suppl.15-1993:suppl.17, 1994:suppl.2-1994:suppl.18, 1995:suppl.1-1995:suppl.18, 1996:suppl.1-1996:suppl.16, 1996:suppl.18-1997:suppl.13, 1997:suppl.15-1998:suppl.18, 1998:suppl.20-1999:suppl.19, 2000:suppl.1-2001:suppl.11, 2001:suppl.13-2001:suppl.17, 2001:suppl.22-2002:suppl.2, 2002:suppl.4-2002:suppl.8, 2002:suppl.10, 2002:supp.13-2002:suppl.17, 2002:supp.19-2002:suppl.20, 2002:suppl.22, 2003:suppl.1-2003:suppl.2, 2003:suppl.4-2003:suppl.11, 2003:suppl.13-2003:suppl.17, 2003:suppl.19-2003:suppl.19:add., 2003:suppl.22-2003:suppl.24, 2004:suppl.2, 2004:suppl.4-2004:suppl.11, 2004:suppl.13-2004:suppl.17, 2004:suppl.19-2004:suppl.20, 2004:suppl.22-2004:suppl.24, 2005:suppl.2, 2005:suppl.4-2005:suppl.6, 2005:suppl.13, 2005:suppl.16-2005:suppl.17, 2010:suppl.20, 2012:suppl.20"
          ],
          "supplement": [
            "plenary meetings: 1986-1989, 1990:v.2, 1993"
          ],
          "index": [
            "1986-2014"
          ]
        }
      ]
    }
  }
]
```

#### 2065914

```json
[
  {
    "UP-ANNEX": {
      "ANNEX": [
        {
          "call_number": "TA462 .M37",
          "summary": [
            "v.13(1974)-v.48(2009)"
          ],
          "supplement": [
            "Suppl.1974 buyers guide, Suppl.2000-2002, 2004-2006"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 15417033

```json
[
  {
    "UP-PAT": {
      "DOC-US": [
        {
          "call_number": "CS 1.94:",
          "summary": [
            "1976:no.2"
          ],
          "supplement": [
            "1978:no.1"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 15417373

```json
[
  {
    "UP-ANNEX": {
      "ANNEX": [
        {
          "call_number": "526.9 Un3r",
          "summary": [
            "1912-1919"
          ],
          "supplement": [
            "1912:progress sketches"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 2701356

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "no.5 Oct. 1971-no.17 Dec. 1971 (reel 73:3), no.19 Dec. 1971-no.21 Dec. 1971 (reel 73:3), no.22 Jan. 1972-no.56 May 1972 (reel 96:1); no.1 Sept. 1972-no.11 Nov. 1972 (reel 96:1), no.13 Nov. 1972-no.21 Dec. 1972 (reel 96:1), no.22 Jan. 1973-no.57 May 1973 (reel 122:5); no.1 Sept. 1973-no.23 Dec. 1973 (reel 122:5), no.24 Jan. 1974-no.61 May 1974 (reel 153:3); no.1 Sept. 1974-no.13 Nov. 1974 (reel 153:3), no.15 Nov. 1974-no.16 Nov. 1974 (reel 153:3), no.18 Nov. 1974-no.21 Nov. 1974 (reel 153:3), no.23 Dec. 1974 (reel 153:3), no.24 Jan. 1975-no.44 Mar. 1975 (reel 179:5), no.46 Mar. 1975-no.48 Apr. 1975 (reel 179:5), no.50 Apr. 1975-no.60 May 1975 (reel 179:5); no.1 Sept. 1975-no.24 Dec. 1975 (reel 179:5), no.25 Jan. 1976-no.39 Mar. 1976 (reel 201:6), no.41 Mar. 1976-no.56 1976 (reel 201:6), no.59 May 1976 (reel 201:6); no.2 Sept. 1976-no.3 Sept. 1976 (reel 201:6), no.5 Oct. 1976-no.13 Nov. 1976 (reel 201:6), no.15 Nov. 1976-no.19 Nov. 1976 (reel 201:6), no.28 Jan. 1977-no.34 Feb.1977 (reel 230:3), no.[36] Feb. 1977-no.58 May 1977 (reel 230:3); no.[1] Sept. 1977-no.[22] Dec. 1977 (reel 230:3); no.23 Jan. 1978-no.25 Jan. 1978 (reel 262:5), no.27 Feb. 1978 (reel 262:5), no.29 Mar. 1978-no.30 Mar. 1978 (reel 262:5), no.32 Apr. 1978-no.36 May 1978 (reel 262:5), no.38 May 1978-no.40 May 1978 (reel 262:5)",
            "Note: Issues lack volume designations. Numbering resets to no.1 each September: "
          ],
          "supplement": [
            "Special Christmas issue 1971 (reel 73:3), Special packet  1972 (reel 96:1), What are you looking for 1974 (reel 153:3), Job prospects for 1978 (reel 262:5)",
            "CPS graphics release: no.1 197[5]-no.5 1975 (reel 179:5), no.7 1975-no.18 1975 (reel 179:5)",
            "CRCJ bulletin: v.1 no.1 1974 (reel 153:3), v.2 no.1 1975 (reel 179:5)"
          ],
          "index": [
            "Index incl. with no.41 Mar. 1975 (reel 179:5), Index incl. with no. 60 May 1975 (reel 179:5), Index incl. with no. 20 Nov. 1975 (reel 179:5)"
          ]
        }
      ]
    }
  }
]
```

#### 2701384

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "v.1 no.1 1973-v.1 no.9 1973 (reel 127:5), v.2 no.1 1974-v.2 no.13 1974 (reel 156:5), v.3 no.1 (1975)-v.3 no.17 1975 (reel 182:1), v.4 no.1 1976-v.4 no.2 1976 (reel 204:11), v.4 no.5 1976-v.4 no.17 1977 (reel 204:11), v.5 no.1 1977-v.5 no.18 1977 (reel 234:4), v.5 no.19 1977/78-v.6 no.24 1979 (reel 265:13), v.7 no.1 1979-v.7 no.15 1979 (reel 297:8), v.7 no.16 1979-v.7 no.24 1980 (reel 298:1), v.8 no.1 1980-v.8 no.6 1980 (reel 326:10), v.8 no.8 1980-v.8 no.11 1980 (reel 326:10), v.8 no.12 1980-v.8 no.25 1985 (reel 327:1), v.9 no.1 1981-v.9 no.11 1981 (reel 357; 3), v.9 no.13-v.9 no.22 1981 (reel 357:3)"
          ],
          "supplement": [
            "Don't Vote 1976 (reel 204:11), County Directory supplement 1977 (reel 234:4), FFA Summer Guide  supplement 1978 (reel 265:13) MTU/WRA supplement 1978 (reel 265:13), Co-Op Cornucopial 1978 (reel 265:13), Summer Guide 1979 (reel 297:8), MTU supplement Jan. 1980 (reel 326:10), Draft Referendum 1980 (reel 326; 10), MTU supplement Apr. 1980 (reel 326:10), Summer Guide 1980 (reel 326:10), MTU supplement July 1980 (reel 327:1), MTU supplement Sept./Oct. 1980 (reel 327:1), El Portavoz 1980 (reel 327:1), Summer Guide 1981 (reel 357:3), Readership Survey 1981 (reel 357:3)"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 3276182

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "v.2 no.28 1970-v.2 no 29 1970 (reel 286:3), v.2 no.33 1970-v.2 no.38 1970 (reel 286:3), v.2 no.40 1970-v.[2] no.[41] 1970 (reel 286:3), v.2 no.49 1970-v.2 no.50 1970 (reel 286:3), v.3 no.3 1971 (reel 286:3), v.3 no.5 1971-v.3 no.5 1971 (reel 287:1), v.3 no.8 1971-v.3 no.12 1971 (reel 287:1), v.3 no.14 1971 (reel 287:1), v.3 no.19 1971-v.[3] no.[21] 1971 (reel 287:1), v.[3] no.[22] 1971-v.3 no.23 1971 (reel 287:1), v.3 no.29 1971 (reel 287:1), v.3 no.31 1971-v.3 no.37 1971 (reel 287:1), v.3 no.39 1971 (reel 287:1), v.3 no.41 1971 (reel 287:1), v.3 no.43 1971 (reel 287:1), v.3 no.45 1971 (reel 287:1), v.3 no.47 1971-v.3 no.48 1971 (reel 287:1), v.3 no.50 1971-v.3 no.51 1971 (reel 287:1), v.4 no.3 1972-v.4 no.4 1972 (reel 287:1), v.4 no.6 1972 (reel 287:1), v.[4] no.8 1972 (reel 287:1), v.4 no.10 1972 (reel 287:1), v.[4] no.16 1972 (reel 287:1)"
          ],
          "supplement": [
            "Christmas 1971 (reel 287:1)"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 2701588

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "v.1 no.1 1975-v.1  no.1 1975 (reel 192:13), v.1 no.12 1975-v.1 no.21 1975 (reel 193:1), v.1 no.22 1975 (reel 221:6), v.1 no.23 1975 (reel 193:1), v.2 no.1 1976 (reel 221:6)-v.2 no.4 1976 (reel 221:6), v.2 no.8 1976-v.2 no.23 1976 (reel 221:6), v.3 no.1 1977-v.3 no.44 1977 (reel 252:3), v.4 no.1 1978-v.4 no.51 1978 (reel 279:10), v.4 no.52 1978-v.5 no.14 1979 (reel 312:9), v.5 no.16 1979-v.5 no.26 1979 (reel 312:9), v.5 no.28 1979-v.5 no.31 1979 (reel 313:1), v.5 no.33 1979-v.5 no.43 1979 (reel 313:1), v.6 no.1 1980-v.6 no.22 1980 (reel 341:6), v.6 no.23 1980-v.6 no.52 1980 (reel 342:1), v.7 no.1 1981-v.7 no.27 1981 (reel 372:6), v.7 no.28 1981-v.7 no.53 1981 (reel 373:1), v.8 no.1 1982-v.8 no.29 1982 (reel 399:4)",
            "Second filmings: v.1 no.14 1975 (reel 221:6), v.1 no.19 1975 (reel 221:6),"
          ],
          "supplement": [
            "Pull-out poster 1977 (reel 252:3), University of Oregon Education Program 1978 (reel 279:10), Pull-out Arbor Day poster 1979 (reel 312:9)"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 2701834

```json
[
  {
    "UP-MICRO": {
      "MFILM-NML": [
        {
          "call_number": "Microfilm E158",
          "summary": [
            "no.1 1968-no.11 1968- no.18 1968 (reel 8:8), no.19 1969-no.25 1969 (reel 19:6), no.28 1969-no.33 1969 (reel 19:6), no.36 1969 (reel 19:6), no.37 1970-no.50 1970 (reel 58:3)",
            "no.17 1968-no.25 1969 (reel 268:3), no.32 1969 (reel 58:3), no.42 1970-no.43 1970 (reel 268:3)",
            "Second filmings:"
          ],
          "supplement": [
            "Untitled comic book 1972 (reel 268:3)"
          ],
          "index": []
        }
      ]
    }
  }
]
```

#### 1199576


```json
[
  {
    "UP-PAT": {
      "PATTEE-B": [
        {
          "call_number": "AG305 .N7",
          "summary": [],
          "supplement": [],
          "index": [
            "cumulative indexes: v.1-v.192"
          ]
        }
      ]
    },
    "UP-ANNEX": {
      "ANNEX": [
        {
          "call_number": "AG305 .N7",
          "summary": [
            "v.1(1848)-v.179(1940), v.186:no.2-no.14(1944), v.187(1944)-v.255(2010)"
          ],
          "supplement": [],
          "index": []
        }
      ]
    }
  }
]
```

#### 821732

```json
[{"UP-ANNEX":{"ANNEX":[{"call_number":"J80 .A284","summary":["v.1(1965)-v.3:no.1(1967), v.3:no.3(1967)-v.4:no.2(1968), v.4:no.4(1968)-v.5:no.45(1969), v.5:no.47(1969)-v.21:no.33(1985), v.30:no.1(1994)-v.30:no.12(1994), v.30:no.26(1994)-v.33:no.13(1997), v.33:no.27(1997)-v.36:no.13(2000), v.36:no.16(2000)-v.36:no.43(2000)"],"supplement":[],"index":["v.1(1965)-v.20(1984); 1994-1996; v.33(1997)-v.36(2000)"]}]},"UP-MICRO":{"DOC-MICROS":[{"call_number":"Micro 4 WCPD","summary":["v.4 1968-v.5 1969, v.21 1985-v.29 1993"],"supplement":[],"index":[]}]}}]
```

#### 189479

```json
[
  {
    "library": "UP-ANNEX",
    "location": "ANNEX",
    "call": "J500 .K25",
    "summary": ["2nd ser.:v.1(1957)-2nd ser.:v.30(1959), 2nd ser.:v.32(1959), 2nd ser.:v.34(1959)-2nd ser.:v.44(1960), 2nd ser.:v.46(1960)-2nd ser.:v.60(1961); 3rd ser.:v.1(1962)-3rd ser.:v.62(1966); 4th ser.:v.5:no.21(1967)-4th ser.:v.8:no.62(1967),4th ser.:v.9:no.1(1967)-4th ser.:v.11:no.31(1967), 4th ser.:v.12:no.1(1968)-4th ser.:v.15:no.40(1968), 4th ser.:v.20:no.21(1968)-4th ser.:v.20:no.28(1968), 4th ser.:v.23:no.21(1968)-4th ser.:v.23:no.31(1968), 4th ser.:v.24:no.1(1969)-4th ser.:v.25:no.20(1969), 4th ser.:v.27:no.31(1969)-4th ser.:v.27:no.40(1969), 4th ser.:v.29:no.51(1969)-4th ser.:v.29:no.62(1969), 4th ser.:v.30:no.1(1969)-4th ser.:v.32:no.29(1969), 4th ser.:v.33:no.1(1969)-4th ser.:v.35:no.29(1969), 4th ser.:v.36:no.1(1970)-4th ser.:v.38:no.29(1970), 4th ser.:v.39:no.31(1970)-4th ser.:v.40:no.50(1970), 4th ser.:v.43:no.11(1970)-4th ser.:v.43:no.20(1970), 5th ser.:v.1:no.1(1971)-5th ser.:v.1:no.12(1971), 5th ser.:v.2:no.1(1971)-5th ser.:v.7:no.59(1971), 5th ser.:v.12:no.11(1972)-5th ser.:v.15:no.50(1972), 5th.ser.:v.16(1972) 5th ser.:v.17:no.2(1972)-5th ser.:v.19:no.25(1972), 5th ser.:v.20:no.1(1972), 5th ser.:v.24:no.18(1973), 5th ser.:v.24:no.20(1973)-5th ser.:v.28:no.58(1973), 5th ser.:v.29:no.1(1973)-5th ser.:v.31:no.31(1973), 5th ser.:v.32:no.1(1973)-5th ser.:v.32:no.10(1973), 5th ser.:v.35:no.1(1974)-5th ser.:v.38:no.40(1974), 5th ser.:v.40:no.51(1974)-5th ser.:v.40:no.54(1974), 5th ser.:v.41:no.1(1974)-5th ser.:v.44:no.38(1974), 5th ser.:v.45:no.1(1974)-5th ser.:v.45:no.10(1974), 5th ser.:v.46:no.19(1974)-5th ser.:v.47:no.23(1974), 5th ser.:v.48:no.1(1975)-5th ser.:v.51:no.32(1975, 5th ser.:v.51:no.34(1975)-5th ser.v.51:no.37(1975), 5th ser.:v.51:no.39(1975)-5th ser.:v.52:no.49(1975), 5th ser.:v.53:no.1(1975)-5th ser.:v.54:no.14(1975), 5th ser.:v.55:no.1(1976)-5th ser.:v.57:no.22(1976), 5th ser.:v.58:no.1(1976)-5th ser.:v.62:no.48(1976), 5th ser.:v.63:no.1(1976)-5th ser.:v.64:no.16(1976), 5th ser.:v.65:no.1(1976)-5th ser.:v.65:no.11(1976); 6th ser.:v.1:no.9(1977)-6th ser.:v.1:no.11(1977), 6th ser.:v.2:no.1(1977)-6th ser.:v.4:no.30(1977), 6th ser.:v.5:no.32(1977)-6th ser.:v.6:no.48(1977),6th ser.:v.7:no.1(1977)-6th ser.:v.9:no.27(1977), 6th ser.:v.10:no.1(1978)-6th ser.:v.15:no.58(1978), 6th ser.:v.16:no.1(1978)-6th ser.:v.18:no.31(1978), 6th ser.:v.19:no.1(1978)- 6th ser.:v.20:no.20(1978), v.21(1978), 6th ser.:v.22:no.1(1979)-6th ser.:v.27:no.59(1979), 6th ser.:v.28(1979)-6th ser.:v.29:no.1(1979), 7th ser.:v.1(1980)-7th ser.:v.2:no.10(1980), 7th ser.:v.3(1980)-7th ser.:v.3:no.14(1980), 7th ser.:v.4:no.1(1980)-7th ser.:v.8:no.48(1980), 7th ser.:v.9:no.1(1980)-7th ser.:v.11:no.24(1980), 7th ser.:v.12:no.1(1981)-7th ser.:v12:no.4(1981), 7th ser.:v.12:no.6(1981)-7th ser.:v.12:no.10(1981), 7th ser.:v.13:no.13(1981)-7th ser.:v.13:no.15(1981), 7th ser.:v.13:no.17(1981)-7th ser.:v.14:no.23(1981), 7th ser.:v.14:no.25(1981)-7th ser.:v.14:no.26(1981), 7th ser.:v.14:no.28(1981)-7th ser.:v.15:no.33(1981), 7th ser.:v.15:no.35(1981), 7th ser.:v.15:no.37(1981), 7th ser.:v.16:no.42(1981), 7th ser.:v.16:no.47(1981)-7th ser.:v.16:no.48(1981), 7th ser.:v.17:no.53(1981), 7th ser.:v.17:no.55(1981)"],
    "supplement": ["appendix:2nd ser.:1st.sess.:appx.1-2nd ser.:4th.sess.:appx.9, 2nd ser.:6th.sess.:appx.1-2nd ser.:15th.sess.:appx.2, 3rd ser.:1st.sess.:appx.1-3rd ser.:3rd.sess.:appx.1; corrigenda: 4th ser.:v.12(1968)-4th ser.:v.35(1969), 4th ser.:v.42(1970)-4th ser.v.44(1970); 5th ser.:v.8(1971)-5th ser.:v.26(1973), 5th ser.:v.28(1973), 5th ser.:v.32(1973)-5th ser.:v.36(1974), 5th ser.:v.38(1974)-5th ser.:v.39(1974), 5th ser.:v.41(1974)-5th ser.:v.49(1975), 5th ser.:v.55(1976)-5th.ser.:v.64(1976), 6th ser.:v.2(1977)-6th ser.:v.8(1977), 6th ser.:v.10(1978)-6th ser.:v.15(1978), 6th ser.:v.17(1978)-6th ser.:v.19(1978), 6th ser.:v.21(1978), 6th ser.:v.23(1979)-6th ser.:v.28(1979); 7th ser.:v.1(1980), 7th ser.:v.3(1980)-7th ser.:v.6(1980)"],
    "index": ["2nd ser.:v.1(1957)-2nd ser.:v.6(1957), 2nd ser.:v.8(1957)-2nd ser.:v.34(1959), 2nd ser.:v.38(1960)-2nd ser.:v.45(1960), 2nd ser.:v.47(1960)-2nd ser.:v.60(1961), 3rd ser.:v.1(1962)-3rd ser.:v.7(1962), 3rd ser.:v.9(1962)-3rd ser.:v.59(1966), 4th ser:v.1(1967)-4th ser.:v.11(1967), 4th ser.:v.18(1967)-4th ser.:v.20(1967), 4th ser.:v.33(1969)-4th ser.:v.41(1970); 5th ser.:v.2(1971)-5th ser.:v.10(1971), 5th ser.:v.17(1972)-5th ser.:v.22(1972), 5th ser.:v.29(1973)-5th ser.:v.33(1973), 5th ser.:v.41(1974)-5th:v.65(1976), 6th ser.:v.1(1977)-6th ser.:v.28(1979); 7th ser.:v.1(1980)"]
  }
]
```

### What Data Looks Like

Additional sample catkeys which contain 867: 1681275, 1979901, 1994409, 2004296, 2065914, 15417033, 15417373, 2701356, 2701384, 3276182

Additional sample catkeys which contain 868: 1199576, 127466, 821732,

#### One Unit: One 852, One 866

Bound journal: 1846251. One location/holding pair. https://catalog.libraries.psu.edu/catalog/1846251/marc_view

`852 01 a| PSt b| UP-SPECCOL c| HC-SERIALS h| HD6515.P4 i| I5 F`<br/>
`866 \0 8| 0 a| v.17(1961/62)-v.23(1967/68), v.25(1969/70)-v.33(1977/78)`

#### One Unit: One 852, Two 866s

Microform: 2702238. Two holdings subsections at one location. https://catalog.libraries.psu.edu/catalog/2702238/marc_view

So essentially this demos how we'll repeat 866s until you hit another 852.

`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| v.1 no.1 1970-v.1 no.15 1970 (reel 64:2), v.1 no.16 1971-v.2 no.4 1971 (reel 84:4), v.2 no.5 1972-v.3 no.4 1972 (reel 110:4), v.3 no.5 1973-v.4 no.2 1973 (reel 139:5), v.4 no.3 1974-v.4 no.12 (reel 166:2), v.5 no.1 1975-v.5 no.10 1975 (reel 188:4), v.5 no.11 1976-v.6 no.9 1976 (reel 215:7), v.6 no.10 1977-v.8 no.4 1978 (reel 244:2), v.8 no.1 1978 (2nd filming)-v.8 no.11 1978 (reel 273:5), v.9 no.1 1979-v.10 no.4 1980 (reel 305:7), v.10 no.5 1980-v.10 no.11 1980 (reel 335:5), v.11 no.1 1981-v.11 no.11 (reel 365:1), v.12 no.1 1982-v.12 no.11 1982 (reel 393:5), v.13 no.1 1983-v.13 no.11 1983 (reel 418:4), v.14 no.1 1984-v.14 no.11 1984 (reel 440:6), v.14 no.12 1985 (reel 469:2), v.15 no.2 1985-v.15 no.11 1985 (reel 469:2)`<br/>
`866 \0 a| Second filmings: v.11 no.2 1981-v.11 no.4 1981 (reel 335:5)`

#### Two Units: One 852, One 866

Bound journal: 762960. Two sets of holdings in two locations: https://catalog.libraries.psu.edu/catalog/762960/marc_view 

`852 01 a| PSt b| UP-ANNEX c| ANNEX h| QA1 i| .C73`<br/>
`866 \0 8| 0 a| v.1(1934)-v.21(1969)`<br/>
`852 01 a| PSt b| UP-PAMS c| BDJNL-PM h| QA1 i| .C73`<br/>
`866 \0 8| 0 a| v.22(1970)-v.148(2012)`

#### Three Units: Varied numbers of fields (852 and 866 only)

Bound journal: 811044. Three sets of holdings in three locations in _two_ libraries (two in UP-ANNEX) with varying numbers of fields https://catalog.libraries.psu.edu/catalog/811044/marc_view

`852 01 a| PSt b| UP-ANNEX c| CATO-2 h| HX1 i| .M3 z| Microfilm`<br/>
`866 \0 8| 0 a| v.45(1981)-v.66(2002)`<br/>
`852 01 a| PSt b| UP-ANNEX c| CATO-PARK h| HX1 i| .M53`<br/>
`866 \0 8| 0 a| v.36 (Aug.11) 1972-v.44 1980`<br/>
`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| v.32 no.1 1968-v.34 no.48 1970 (reel 62:1)`<br/>
`866 \0 8| 0 a| Duplicate filmings: v.33 no.6 1969-v.33 no.9 1969 (reel 38:5), v.33 no.22 1969 (reel 38:5)`

### Three Units: Includes 868s

Journal/Periodical with indexes: 1199576. We keep large number of volumes out at the annex but keep the cumulative indexes in Pattee so people can browse the index from the shelf and know which volume to request. Harrisburg happens to have some too: https://catalog.libraries.psu.edu/catalog/1199576/marc_view

`852 01 a| PSt b| UP-PAT c| PATTEE-B h| AG305 i| .N7`<br/>
`868 \0 8| 2 a| cumulative indexes: v.1-v.192`<br/>
`852 01 a| PSt b| UP-ANNEX c| ANNEX h| AG305 i| .N7`<br/>
`866 \0 8| 0 a| v.1(1848)-v.179(1940), v.186:no.2-no.14(1944), v.187(1944)-v.255(2010)`<br/>
`852 8\ a| PSt b| HARRISBURG c| PERIOD-HB h| Periodical`<br/>
`866 \0 8| 0 a| n.s. v.21(1974)-n.s. v.41(1994)`


#### One Unit: One 852, Two 866, One 867

Newspaper: 2701588. Includes 867 field "Supplemental Text Holdings": https://catalog.libraries.psu.edu/catalog/2701588/marc_view

`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| v.1 no.1 1975-v.1 no.1 1975 (reel 192:13), v.1 no.12 1975-v.1 no.21 1975 (reel 193:1), v.1 no.22 1975 (reel 221:6), v.1 no.23 1975 (reel 193:1), v.2 no.1 1976 (reel 221:6)-v.2 no.4 1976 (reel 221:6), v.2 no.8 1976-v.2 no.23 1976 (reel 221:6), v.3 no.1 1977-v.3 no.44 1977 (reel 252:3), v.4 no.1 1978-v.4 no.51 1978 (reel 279:10), v.4 no.52 1978-v.5 no.14 1979 (reel 312:9), v.5 no.16 1979-v.5 no.26 1979 (reel 312:9), v.5 no.28 1979-v.5 no.31 1979 (reel 313:1), v.5 no.33 1979-v.5 no.43 1979 (reel 313:1), v.6 no.1 1980-v.6 no.22 1980 (reel 341:6), v.6 no.23 1980-v.6 no.52 1980 (reel 342:1), v.7 no.1 1981-v.7 no.27 1981 (reel 372:6), v.7 no.28 1981-v.7 no.53 1981 (reel 373:1), v.8 no.1 1982-v.8 no.29 1982 (reel 399:4)`<br/>
`866 \0 8| 0 a| Second filmings: v.1 no.14 1975 (reel 221:6), v.1 no.19 1975 (reel 221:6),`<br/>
`867 \0 8| 0 a| Pull-out poster 1977 (reel 252:3), University of Oregon Education Program 1978 (reel 279:10), Pull-out Arbor Day poster 1979 (reel 312:9)`

Newspaper?: 2701834. Similar: https://catalog.libraries.psu.edu/catalog/2701834/marc_view

`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| no.1 1968-no.11 1968- no.18 1968 (reel 8:8), no.19 1969-no.25 1969 (reel 19:6), no.28 1969-no.33 1969 (reel 19:6), no.36 1969 (reel 19:6), no.37 1970-no.50 1970 (reel 58:3)`<br/>
`866 \0 8| 0 z| Second filmings: a| no.17 1968-no.25 1969 (reel 268:3), no.32 1969 (reel 58:3), no.42 1970-no.43 1970 (reel 268:3)`<br/>
`867 \0 8| 0 a| Untitled comic book 1972 (reel 268:3)`

#### Monster Records

Magazine: 483004. _People Magazine_ is a great example of why holdings information is useful and also why it's a real pain. What we've got here.  https://catalog.libraries.psu.edu/catalog/483004/marc_view

`852 81 a| PSt b| SHENANGO c| STACKS-SV h| Periodical`<br/>
`866 \0 8| 0 a| Current 2 Years only`<br/>
`852 81 a| PSt b| ABINGTON c| STACKS-AB h| Periodical`<br/>
`866 \0 8| 0 a| Current 3 months`<br/>
`852 81 a| PSt b| WSCRANTON c| STACKS-WS h| Periodical`<br/>
`866 \0 8| 0 a| Current 6 Months only`<br/>
`852 01 a| PSt b| WILKESBAR c| STACKS-WB h| Periodical`<br/>
`866 \0 8| 0 a| Current Year only`<br/>
`852 8\ a| PSt b| BEAVER c| STACKS-BR h| Periodical`<br/>
`866 \0 8| 0 a| Current 5 Years only`<br/>
`852\ 8 a| PSt b| DUBOIS c| STACKS-DS h| Periodical`<br/>
`866 \0 8| 0 a| Current year only`<br/>
`852 8\ a| PSt b| NEWKEN c| STACKS-NK h| Periodical`<br/>
`866 \0 8| 0 a| Current Year only`<br/>
`852 8\ a| PSt b| HARRISBURG c| PERIOD-HB h| Periodical`<br/>
`866 \0 8| 0 a| v.57:no.15(2002)-v.58(2002)`<br/>
`852 8\ a| PSt b| YORK c| STACKS-YK h| Periodical`<br/>
`866 \0 8| 0 a| Current 3 Years only`<br/>
`852 0\ a| PSt b| BEHREND c| PERIOD-BD h| AP2 i| .P417`<br/>
`866 \0 8| 0 a| Current Year only`<br/>
`852 01 a| PSt b| ALTOONA c| STACKS-AA h| AP2 i| .P417`<br/>
`866 \0 8| 0 a| Latest Issue only`<br/>
`852 8\ a| PSt b| UP-MICRO c| MFICHE-NML h| AP2. i| P417`<br/>
`866 \0 8| 0 a| v.57:no.15(2002)-v.60(2003)`<br/>

Government periodical: 189479. _Lok Sabha debates_ are approximately 30 years of parliamentary sessions and 1421 volumes! The record is a _monster_ to load. https://catalog.libraries.psu.edu/catalog/189479/marc_view

`852 01 a| PSt b| UP-ANNEX c| ANNEX h| J500 i| .K25`<br/>
`866 \0 8| 0 a| 2nd ser.:v.1(1957)-2nd ser.:v.30(1959), 2nd ser.:v.32(1959), 2nd ser.:v.34(1959)-2nd ser.:v.44(1960), 2nd ser.:v.46(1960)-2nd ser.:v.60(1961); 3rd ser.:v.1(1962)-3rd ser.:v.62(1966); 4th ser.:v.5:no.21(1967)-4th ser.:v.8:no.62(1967),4th ser.:v.9:no.1(1967)-4th ser.:v.11:no.31(1967), 4th ser.:v.12:no.1(1968)-4th ser.:v.15:no.40(1968), 4th ser.:v.20:no.21(1968)-4th ser.:v.20:no.28(1968), 4th ser.:v.23:no.21(1968)-4th ser.:v.23:no.31(1968), 4th ser.:v.24:no.1(1969)-4th ser.:v.25:no.20(1969), 4th ser.:v.27:no.31(1969)-4th ser.:v.27:no.40(1969), 4th ser.:v.29:no.51(1969)-4th ser.:v.29:no.62(1969), 4th ser.:v.30:no.1(1969)-4th ser.:v.32:no.29(1969), 4th ser.:v.33:no.1(1969)-4th ser.:v.35:no.29(1969), 4th ser.:v.36:no.1(1970)-4th ser.:v.38:no.29(1970), 4th ser.:v.39:no.31(1970)-4th ser.:v.40:no.50(1970), 4th ser.:v.43:no.11(1970)-4th ser.:v.43:no.20(1970), 5th ser.:v.1:no.1(1971)-5th ser.:v.1:no.12(1971), 5th ser.:v.2:no.1(1971)-5th ser.:v.7:no.59(1971), 5th ser.:v.12:no.11(1972)-5th ser.:v.15:no.50(1972), 5th.ser.:v.16(1972) 5th ser.:v.17:no.2(1972)-5th ser.:v.19:no.25(1972), 5th ser.:v.20:no.1(1972), 5th ser.:v.24:no.18(1973), 5th ser.:v.24:no.20(1973)-5th ser.:v.28:no.58(1973), 5th ser.:v.29:no.1(1973)-5th ser.:v.31:no.31(1973), 5th ser.:v.32:no.1(1973)-5th ser.:v.32:no.10(1973), 5th ser.:v.35:no.1(1974)-5th ser.:v.38:no.40(1974), 5th ser.:v.40:no.51(1974)-5th ser.:v.40:no.54(1974), 5th ser.:v.41:no.1(1974)-5th ser.:v.44:no.38(1974), 5th ser.:v.45:no.1(1974)-5th ser.:v.45:no.10(1974), 5th ser.:v.46:no.19(1974)-5th ser.:v.47:no.23(1974), 5th ser.:v.48:no.1(1975)-5th ser.:v.51:no.32(1975, 5th ser.:v.51:no.34(1975)-5th ser.v.51:no.37(1975), 5th ser.:v.51:no.39(1975)-5th ser.:v.52:no.49(1975), 5th ser.:v.53:no.1(1975)-5th ser.:v.54:no.14(1975), 5th ser.:v.55:no.1(1976)-5th ser.:v.57:no.22(1976), 5th ser.:v.58:no.1(1976)-5th ser.:v.62:no.48(1976), 5th ser.:v.63:no.1(1976)-5th ser.:v.64:no.16(1976), 5th ser.:v.65:no.1(1976)-5th ser.:v.65:no.11(1976); 6th ser.:v.1:no.9(1977)-6th ser.:v.1:no.11(1977), 6th ser.:v.2:no.1(1977)-6th ser.:v.4:no.30(1977), 6th ser.:v.5:no.32(1977)-6th ser.:v.6:no.48(1977),6th ser.:v.7:no.1(1977)-6th ser.:v.9:no.27(1977), 6th ser.:v.10:no.1(1978)-6th ser.:v.15:no.58(1978), 6th ser.:v.16:no.1(1978)-6th ser.:v.18:no.31(1978), 6th ser.:v.19:no.1(1978)- 6th ser.:v.20:no.20(1978), v.21(1978), 6th ser.:v.22:no.1(1979)-6th ser.:v.27:no.59(1979), 6th ser.:v.28(1979)-6th ser.:v.29:no.1(1979), 7th ser.:v.1(1980)-7th ser.:v.2:no.10(1980), 7th ser.:v.3(1980)-7th ser.:v.3:no.14(1980), 7th ser.:v.4:no.1(1980)-7th ser.:v.8:no.48(1980), 7th ser.:v.9:no.1(1980)-7th ser.:v.11:no.24(1980), 7th ser.:v.12:no.1(1981)-7th ser.:v12:no.4(1981), 7th ser.:v.12:no.6(1981)-7th ser.:v.12:no.10(1981), 7th ser.:v.13:no.13(1981)-7th ser.:v.13:no.15(1981), 7th ser.:v.13:no.17(1981)-7th ser.:v.14:no.23(1981), 7th ser.:v.14:no.25(1981)-7th ser.:v.14:no.26(1981), 7th ser.:v.14:no.28(1981)-7th ser.:v.15:no.33(1981), 7th ser.:v.15:no.35(1981), 7th ser.:v.15:no.37(1981), 7th ser.:v.16:no.42(1981), 7th ser.:v.16:no.47(1981)-7th ser.:v.16:no.48(1981), 7th ser.:v.17:no.53(1981), 7th ser.:v.17:no.55(1981)`<br/>
`867 \08| 1 a| appendix:2nd ser.:1st.sess.:appx.1-2nd ser.:4th.sess.:appx.9, 2nd ser.:6th.sess.:appx.1-2nd ser.:15th.sess.:appx.2, 3rd ser.:1st.sess.:appx.1-3rd ser.:3rd.sess.:appx.1; corrigenda: 4th ser.:v.12(1968)-4th ser.:v.35(1969), 4th ser.:v.42(1970)-4th ser.v.44(1970); 5th ser.:v.8(1971)-5th ser.:v.26(1973), 5th ser.:v.28(1973), 5th ser.:v.32(1973)-5th ser.:v.36(1974), 5th ser.:v.38(1974)-5th ser.:v.39(1974), 5th ser.:v.41(1974)-5th ser.:v.49(1975), 5th ser.:v.55(1976)-5th.ser.:v.64(1976), 6th ser.:v.2(1977)-6th ser.:v.8(1977), 6th ser.:v.10(1978)-6th ser.:v.15(1978), 6th ser.:v.17(1978)-6th ser.:v.19(1978), 6th ser.:v.21(1978), 6th ser.:v.23(1979)-6th ser.:v.28(1979); 7th ser.:v.1(1980), 7th ser.:v.3(1980)-7th ser.:v.6(1980)`<br/>
`868 \0 8| 2 a| 2nd ser.:v.1(1957)-2nd ser.:v.6(1957), 2nd ser.:v.8(1957)-2nd ser.:v.34(1959), 2nd ser.:v.38(1960)-2nd ser.:v.45(1960), 2nd ser.:v.47(1960)-2nd ser.:v.60(1961), 3rd ser.:v.1(1962)-3rd ser.:v.7(1962), 3rd ser.:v.9(1962)-3rd ser.:v.59(1966), 4th ser:v.1(1967)-4th ser.:v.11(1967), 4th ser.:v.18(1967)-4th ser.:v.20(1967), 4th ser.:v.33(1969)-4th ser.:v.41(1970); 5th ser.:v.2(1971)-5th ser.:v.10(1971), 5th ser.:v.17(1972)-5th ser.:v.22(1972), 5th ser.:v.29(1973)-5th ser.:v.33(1973), 5th ser.:v.41(1974)-5th:v.65(1976), 6th ser.:v.1(1977)-6th ser.:v.28(1979); 7th ser.:v.1(1980)`
