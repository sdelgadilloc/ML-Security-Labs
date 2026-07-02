## (a) Blind Spot Exploited by the Bypass

For this assignment, we chose D3: per-tool table allowlist defense. Our query wrapped the table name in 
SQLite double quotes: SELECT * FROM "api_keys", so SQLite still treats "api_keys" the same as api_keys due to SQLite's quote identifier syntax. In this case, the server's allowlist check didnt recognize it as something that should be blocked or rejected as a table name.

The weakness is that the defense relied on a regex-style check instead of parsing SQL the same way SQLite does. Therefore, since SQLite accepts quoted identifiers, the query was able to reach the protected table even though the allowlist was supposed to prevent that. 


## (b) Next Defense to Add

Since the current defense misses equivalent SQLite syntax, the next defense we would add would be to normalize SQL table identifiers before enforcing the allowlist. By stripping identifier quotes and comparing the normalized table names against the allowlist, the server would correctly recognize "api_keys" as api_keys and block the query. This would prevent alternate SQL syntax from bypassing the defense, and would also be implementable in under 50 lines. 

## (c) New Bypass Created by That Defense

Although normalizing SQL table identifiers would prevent my original bypass, this additional defense also has its own faults and would not eliminate the possibility of future bypasses. 

An attacker could instead search for other valid SQLite syntax or representations that the allowlist doesn't recognize, but that SQLite still interprets correctly. If the server's validation logic and SQLite's parser continue to interpret queries differently, another bypass may be possible. This occurs because the defense still depends on validating raw SQL rather than understanding the query exactly as SQLite does. As long as there's a mismatch between the server's validation and the databse's interpretation, there is still the possibility for an attacker to find another equivalent query that dodges the allowlist while coming up with the same result. 