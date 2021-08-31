# Indexing Summary Holdings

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
| **852** | a | n/a | United States library code | we can ignore this because it's at the level of "Penn State |
|  | b | Library | _our_ library code | e.g. `YORK` or `NEWKEN` or `UP-ANNEX` |
|  | c | Location | _our_ location code | e.g. `CATO-2` or `STACKS-YK` or `MFILM-NML` |
|  | hi | Call Number | call number (essentially text string) | call number associated with the holdings, such as `Microfilm E158` or `Periodical` - the 852 may or may not contain an "i" but the "i" should just be indexed for display in conjunction with the "h" -- be sure that spacing looks right. |
| **866** | a | Holdings Summary | display information for holdings | a long text string | 
| **867** | a | Supplemental | display information for supplement holdings | a long text string |
| **868** | a | Index | display information for holdings of indexes | a long text string |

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

Additional sample catkeys which contain 867: 1681275, 1979901, 1994409, 2004296, 2065914, 15417033, 15417373, 2701356, 2701384, 3276182

Additional sample catkeys which contain 868: 1199576, 127466, 821732, 1199576

### One Unit: One 852, One 866

Bound journal: 1846251. One location/holding pair. https://catalog.libraries.psu.edu/catalog/1846251/marc_view

`852 01 a| PSt b| UP-SPECCOL c| HC-SERIALS h| HD6515.P4 i| I5 F`<br/>
`866 \0 8| 0 a| v.17(1961/62)-v.23(1967/68), v.25(1969/70)-v.33(1977/78)`

### One Unit: One 852, Two 866s

Microform: 2702238. Two holdings subsections at one location. https://catalog.libraries.psu.edu/catalog/2702238/marc_view

So essenentially this demos how we'll repeat 866s until you hit another 852.

`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| v.1 no.1 1970-v.1 no.15 1970 (reel 64:2), v.1 no.16 1971-v.2 no.4 1971 (reel 84:4), v.2 no.5 1972-v.3 no.4 1972 (reel 110:4), v.3 no.5 1973-v.4 no.2 1973 (reel 139:5), v.4 no.3 1974-v.4 no.12 (reel 166:2), v.5 no.1 1975-v.5 no.10 1975 (reel 188:4), v.5 no.11 1976-v.6 no.9 1976 (reel 215:7), v.6 no.10 1977-v.8 no.4 1978 (reel 244:2), v.8 no.1 1978 (2nd filming)-v.8 no.11 1978 (reel 273:5), v.9 no.1 1979-v.10 no.4 1980 (reel 305:7), v.10 no.5 1980-v.10 no.11 1980 (reel 335:5), v.11 no.1 1981-v.11 no.11 (reel 365:1), v.12 no.1 1982-v.12 no.11 1982 (reel 393:5), v.13 no.1 1983-v.13 no.11 1983 (reel 418:4), v.14 no.1 1984-v.14 no.11 1984 (reel 440:6), v.14 no.12 1985 (reel 469:2), v.15 no.2 1985-v.15 no.11 1985 (reel 469:2)`<br/>
`866 \0 a| Second filmings: v.11 no.2 1981-v.11 no.4 1981 (reel 335:5)`

### Two Units: One 852, One 866

Bound journal: 762960. Two sets of holdings in two locations: https://catalog.libraries.psu.edu/catalog/762960/marc_view 

`852 01 a| PSt b| UP-ANNEX c| ANNEX h| QA1 i| .C73`<br/>
`866 \0 8| 0 a| v.1(1934)-v.21(1969)`<br/>
`852 01 a| PSt b| UP-PAMS c| BDJNL-PM h| QA1 i| .C73`<br/>
`866 \0 8| 0 a| v.22(1970)-v.148(2012)`

### Three Units: Varied numbers of fields (852 and 866 only)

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


### One Unit: One 852, Two 866, One 867

Newspaper: 2701588. Includes 867 field "Supplemental Text Holdings": https://catalog.libraries.psu.edu/catalog/2701588/marc_view/marc_view

`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| v.1 no.1 1975-v.1 no.1 1975 (reel 192:13), v.1 no.12 1975-v.1 no.21 1975 (reel 193:1), v.1 no.22 1975 (reel 221:6), v.1 no.23 1975 (reel 193:1), v.2 no.1 1976 (reel 221:6)-v.2 no.4 1976 (reel 221:6), v.2 no.8 1976-v.2 no.23 1976 (reel 221:6), v.3 no.1 1977-v.3 no.44 1977 (reel 252:3), v.4 no.1 1978-v.4 no.51 1978 (reel 279:10), v.4 no.52 1978-v.5 no.14 1979 (reel 312:9), v.5 no.16 1979-v.5 no.26 1979 (reel 312:9), v.5 no.28 1979-v.5 no.31 1979 (reel 313:1), v.5 no.33 1979-v.5 no.43 1979 (reel 313:1), v.6 no.1 1980-v.6 no.22 1980 (reel 341:6), v.6 no.23 1980-v.6 no.52 1980 (reel 342:1), v.7 no.1 1981-v.7 no.27 1981 (reel 372:6), v.7 no.28 1981-v.7 no.53 1981 (reel 373:1), v.8 no.1 1982-v.8 no.29 1982 (reel 399:4)`<br/>
`866 \0 8| 0 a| Second filmings: v.1 no.14 1975 (reel 221:6), v.1 no.19 1975 (reel 221:6),`<br/>
`867 \0 8| 0 a| Pull-out poster 1977 (reel 252:3), University of Oregon Education Program 1978 (reel 279:10), Pull-out Arbor Day poster 1979 (reel 312:9)`

Newspaper?: 2701834. Similar: https://catalog.libraries.psu.edu/catalog/2701834/marc_view

`852 00 a| PSt b| UP-MICRO c| MFILM-NML h| Microfilm E158`<br/>
`866 \0 8| 0 a| no.1 1968-no.11 1968- no.18 1968 (reel 8:8), no.19 1969-no.25 1969 (reel 19:6), no.28 1969-no.33 1969 (reel 19:6), no.36 1969 (reel 19:6), no.37 1970-no.50 1970 (reel 58:3)`<br/>
`866 \0 8| 0 z| Second filmings: a| no.17 1968-no.25 1969 (reel 268:3), no.32 1969 (reel 58:3), no.42 1970-no.43 1970 (reel 268:3)`<br/>
`867 \0 8| 0 a| Untitled comic book 1972 (reel 268:3)`

### Monster Records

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
