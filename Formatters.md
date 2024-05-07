|Name of formatter|Description|Example|
|--- |--- |--- |
|percent, pct, %|Formats the result as a percentage|.666 as percent = 66.6%|
|fraction, frac|Formats the result as a fraction|.666 as fraction = 2/3|
|fraction / N|Formats the result as a fraction with a specific denominator|.666 as fraction/10 = 7/10|
|decimal, dec|Formats the result as a decimal number|2/3 as decimal = 0.6666666666666666|
|hexadecimal, hex|Formats the result as a hexadecimal number|255 as hexadecimal = FF|
|octal, oct|Formats the result as an octal number|255 as octal = 377|
|binary, bin|Formats the result as a binary number|255 as binary = 11111111|
|roman numeral, roman|Formats the result as a Roman numeral|255 as roman = CCLV|
|scientific, sci|Formats the result in scientific notation|1234 as scientific = 1.234e3|
|engineering, eng|Formats the result in engineering notation|12345 as engineering = 12.345e3|
|SI|Combines base units into compound SI unit| 15 kg m/s^2 as si = 15 newton|
|SIbase, base, metric|Separates compound unit into base SI units| 15 newton -> sibase = 15 kg m/s^2|
|finance, money|Formats the result in financial notation (K/M/B)|1234567 as finance = 1.23M|
|scaled|Scales the result to the best unit|1234567 meters as scaled = 1.23 Mm|
|unit|Extracts unit from result | 12 cm as unit = 1 cm|
|value, val, number, num|Extracts raw number from result| 12 cm as value = 12|
|nearest X|Rounds the result to the nearest X|1234567 as nearest 100000 = 1200000|
|N decimal places|Rounds the result to N decimal places|1.2345 as 2 decimal places = 1.23|
|tape measure, tape|Formats the result as a tape measure (feet and inches)|1.5 feet as tape = 1' 6"|
|time_compact|Formats a time result in compact format (HH:MM:SS)|3661 seconds as time_compact = 01:01:01|
|time_units|Formats a time result in unit format (Xh Ym Zs)|3661 seconds as time_units = 1h 1m 1s|
|noformat|Removes any formatting from the result|1.23 as finance as noformat = 1.23|
