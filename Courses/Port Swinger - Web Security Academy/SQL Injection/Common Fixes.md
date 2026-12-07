- SQL should never be built by concatenating user input. The **category** value should be a bound parameter so everything after '  is treated as data, not the SQL .
- **category** is a set of values so validate it against the allow-list only and reject everything else.
- The DB user should only see the information which it needs, this way will limit the damage even if the SQL injection slips through.

