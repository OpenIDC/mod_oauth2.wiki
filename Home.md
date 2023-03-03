# Authorization

Authorization based on claims provided in the access token (JWT or introspection result) can be done using regular Apache `Require` directives. Directives can be surrounded by [`<RequireAll>`](https://httpd.apache.org/docs/2.4/mod/mod_authz_core.html#requireall) or (default) [`<RequireAny>`](https://httpd.apache.org/docs/2.4/mod/mod_authz_core.html#requireany) directives to create complex authorization logic.


## Exact String Matching
Examples using exact string matching (separator `:`):
```apache
Require oauth2_claim sub:joe
```

When the claim referred to by the provided key is an array, the array values will be looped over to find a match.

## Regular Expression Matching
Example using regular expression matching (separator `~`), e.g. to search for value `"two"` inside a comma/space separated string `"one, two, three, four, five"`:
```apache
Require oauth2_claim scope~(^|\s)two($|\s|,)
```

When the claim referred to by the provided key is an array, the array values will be looped over to find a match.
