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


## Documents

