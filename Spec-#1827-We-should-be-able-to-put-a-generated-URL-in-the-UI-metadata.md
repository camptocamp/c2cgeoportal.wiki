## Features

* [ ] We should be able to have generated URL in UI metadata

## Layout


## External Resources


## Architecture

Use the get URL function:
https://github.com/camptocamp/c2cgeoportal/blob/master/c2cgeoportal/lib/__init__.py#L41-L66

## Configuration

```yaml
admin_interface:
  available_metadata:
  - a_string
  - name: an_other_string:
    type: string
    regex: an expression to validate
  - name: a_number:
    type: number
  - name: an_url:
    type: url
  available_functionalities:
    # same...
```

## Implementation Examples


## Exit-criteria

* In the vars.yaml define:
```yaml
servers:
   test: http://examle.com/test
```
* In the admin interface add a metadata
* In the we will get the right value

| admin | theme |
|---|---|
| static:///icon.png | `https://geomapfish-demo.camptocamp.net/2.1/wsgi/static/<cache>/icon.png` |
| static://c2cgeoportal/icon.png | `https://geomapfish-demo.camptocamp.net/2.1/wsgi/c2cgeoportal/<cache>/static/icon.png` |
| static://project/img/icon.png | `https://geomapfish-demo.camptocamp.net/2.1/wsgi/static/<cache>//img/icon.png` |
| static://c2cgeoportal:static/icon.png | `https://geomapfish-demo.camptocamp.net/2.1/wsgi/c2cgeoportal/<cache>/static/icon.png` |
| static://project:static/img/icon.png | `https://geomapfish-demo.camptocamp.net/2.1/wsgi/static/<cache>//img/icon.png` |
| config://server | `http://examle.com/test` |
| config://server/index.html | `http://examle.com/test/index.html` |
| http://example.com/icon.png | `http://example.com/icon.png` |
| https://example.com/icons.png | `https://example.com/icons.png` |
| https | => an error in the theme |



## Documents

