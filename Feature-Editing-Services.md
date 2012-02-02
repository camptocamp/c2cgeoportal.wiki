# Feature Editing Services

## Functional Specs

- Editable layers are PostGIS tables.
- Administrator uses the admin interface to add/remove/modify editable layers.

## Web Services

- We need to have metadata web services (DescribeFeatureType-like).
 - Example: ```GET /layers/countries/md.xsd```
- We need to have feature editing web services.
 - Example: ```PUT /layers/countries/34```

The layers description in the HTML page should provide a URL for each layer. The client-side app will use this URL to get the layer's metadata, and do CRUD operations on the layer.

To be able to create metadata web services we need

- Database metadata reflection - to dynamically create SQLalchemy ```Table``` objects and model classes.
- Database metadata serialization - to produce XSD/GML docs from SQLAlchemy model classes.

## Database Metadata Reflection

We can rely on SQLAlchemy's [Inspector](http://docs.sqlalchemy.org/en/latest/core/schema.html#fine-grained-reflection-with-inspector). The [reflectable](http://docs.sqlalchemy.org/en/latest/core/schema.html#sqlalchemy.engine.reflection.Inspector.reflecttable) function is of particular interest.

## Database Metadata Serialization

We can create APIs that build serializable Python objects from mapped SQLAlchemy model classes, and generate XSD/GML docs from these serializable Python objects.

Such APIs are of general interest and could therefore be implemented in a separate Python package.
