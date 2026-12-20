# Onoma

Onoma is a DNS fingerprinting tool that uses the authoritative DNS of a website or web server to identify and detect various browsers.

By analyzing the browsers authoritative DNS queries and their characteristics, we can generate a digest that can be used to identify the request's browser.

### Demo 

If you want to check it out, visit:

https://onoma.hickmann.dev/

## Features

- Configurable ratelimits
- Structured logging
- Docker support
- EDNS support ([#6891](https://datatracker.ietf.org/doc/rfc6891/))

### Install

```
curl -sSfL https://onoma.hickmann.dev/install.sh | sh
```

### Uninstall

```
curl -sSfL https://onoma.hickmann.dev/uninstall.sh | sh
```
