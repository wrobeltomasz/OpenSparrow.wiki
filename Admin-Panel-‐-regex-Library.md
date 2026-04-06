## How to Build Regular Expressions in OpenSparrow Admin

1.  Use Raw Patterns: Do not include the enclosing forward slashes (/) or flags (like /g, /i, /m) in the OpenSparrow input field. The system automatically converts your string into a RegExp object.
2.  Exact Matching: Always use the caret (^) at the beginning and the dollar sign ($) at the end of your pattern. This ensures the entire input is validated, rather than just a part of it (e.g., ^[0-9]+$ ensures ONLY numbers are typed).
3.  Escape Special Characters: If you want to validate characters that have special meaning in regex (like dots, pluses, parentheses), remember to escape them with a backslash (e.g., . for a literal dot).
4.  Custom Messages: Always provide a clear "Validation Error Message" alongside your regex so users know exactly what format is expected.

## 50 RegExp Examples for Validation

1.  ^[a-zA-Z0-9.\_%+-]+@[a-zA-Z0-9.-]+.[a-zA-Z]{2,}$ - Standard Email Address
2.  ^+?[0-9]{9,15}$ - International Phone Number (allows optional leading plus and 9-15 digits)
3.  ^[0-9]{2}-[0-9]{3}$ - Polish Postal Code (format: XX-XXX)
4.  ^[a-zA-Z0-9\_]{3,16}$ - Username (3 to 16 characters, alphanumeric and underscores only)
5.  ^\\d+(.\\d{1,2})?$ - Decimal or Price (allows up to two decimal places, e.g., 10 or 10.99)
6.  ^\\d{4}-\\d{2}-\\d{2}$ - Date in ISO format (YYYY-MM-DD)
7.  ^([01]\\d|2[0-3]):[0-5]\\d$ - Time in 24-hour format (HH:MM)
8.  ^(?=.*[a-z])(?=.*[A-Z])(?=.\*\\d).{8,}$ - Strong Password (minimum 8 characters, at least 1 uppercase, 1 lowercase, and 1 number)
9.  ^(?:[0-9]{1,3}.){3}[0-9]{1,3}$ - IPv4 Address

10. ^[A-Za-z]+$ - Alphabetic characters only (no spaces, no numbers)
11. ^[0-9]+$ - Numeric characters only (no spaces, no letters)
12. ^[A-Za-z0-9]+$ - Alphanumeric characters only (no spaces or special characters)
13. ^\#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$ - HEX Color Code (e.g., \#FFFFFF or \#FFF)
14. ^[A-Z]{2}\\d{4}$ - Custom Code (exactly 2 uppercase letters followed by 4 digits)
15. ^[A-Z]{2}[0-9]{2}[A-Z0-9]{4}[0-9]{7}([A-Z0-9]?){0,16}$ - IBAN (International Bank Account Number)
16. ^[0-9]{11}$ - Polish PESEL Number (exactly 11 digits)
17. ^[A-Z]{3}[0-9]{6}$ - Polish ID Card Number (Dowod Osobisty - 3 letters, 6 digits)
18. ^[0-9]{10}$ - Polish NIP (Tax Identification Number - exactly 10 digits)
19. ^[0-9]{9}$ - Polish REGON (National Business Registry Number - exactly 9 digits)
20. ^[A-HJ-NPR-Z0-9]{17}$ - VIN (Vehicle Identification Number - exactly 17 uppercase alphanumeric characters, excluding I, O, Q)
21. ^(0[1-9]|1[0-2])/?([0-9]{2}|[0-9]{4})$ - Credit Card Expiration Date (MM/YY or MM/YYYY)
22. ^[0-9]{16}$ - Standard Credit Card Number (exactly 16 digits, no spaces)
23. ^[0-9]{3,4}$ - CVV or CVC Security Code (3 or 4 digits)
24. ^[a-z0-9-]+$ - URL Slug (lowercase alphanumeric characters and hyphens only)
25. ^[a-zA-Z\\s-]+$ - Full Name (allows upper/lowercase letters, spaces, and hyphens)
26. ^([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})$ - MAC Address (e.g., 00:1A:2B:3C:4D:5E)
27. ^(?:[A-F0-9]{1,4}:){7}[A-F0-9]{1,4}$ - IPv6 Address (Standard format)
28. ^-?\\d+$ - Integer Number (allows positive or negative whole numbers)
29. ^[1-9]\\d\*$ - Strictly Positive Integer (greater than zero, no leading zeros)
30. ^(100|[1-9]?[0-9])$ - Percentage Value (whole numbers from 0 to 100)
31. ^\\d{5}(?:[-\\s]\\d{4})?$ - US ZIP Code (supports standard 5-digit and ZIP+4 formats)
32. ^[A-Za-z]\\d[A-Za-z][ -]?\\d[A-Za-z]\\d$ - Canadian Postal Code (e.g., K1A 0B1)

33. ^[a-zA-Z0-9]{10}$ - Exact 10-Character Alphanumeric ID
34. ^\\d{4}$ - Standard 4-Digit PIN Code
35. ^[A-Z]{3}$ - 3-Letter Currency Code (ISO 4217, e.g., USD, EUR, PLN)
36. ^[A-Z]{2}$ - 2-Letter Country Code (ISO 3166-1 alpha-2, e.g., US, PL)
37. ^[A-Z]{4}$ - 4-Letter Airport Code (ICAO format)
38. ^[A-Z]{3}$ - 3-Letter Airport Code (IATA format)

39. ^([0-1]?[0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]$ - Time with Seconds (HH:MM:SS)
40. ^[-+]?([1-8]?\\d(.\\d+)?|90(.0+)?)$ - Geographical Latitude (-90 to 90)
41. ^[-+]?(180(.0+)?|((1[0-7]\\d)|([1-9]?\\d))(.\\d+)?)$ - Geographical Longitude (-180 to 180)
42. ^[1-9][0-9]{3} ?[a-zA-Z]{2}$ - Dutch Postal Code (4 digits followed by 2 letters)
43. ^[A-Z0-9]{8,11}$ - SWIFT / BIC Bank Code (8 to 11 uppercase alphanumeric characters)
44. ^\\s\*$ - Only whitespace characters allowed (spaces, tabs, newlines)
45. ^\\S+$ - No whitespace characters allowed anywhere in the string
46. ^[A-Z][a-z]+$ - Capitalized Word (First letter exactly uppercase, all following letters exactly lowercase)