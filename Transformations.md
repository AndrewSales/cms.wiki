# Transforms
Typically XSLT, but may also be XQuery, XProc etc.

The client may make a call to a 'transform' -- however encapsulated process may be comprised of multiple transformation steps (in effect, a processing pipeline).

# API
`POST /transform/{$name}?url=doc.xml&outputDir=path` - apply a named transform to the document at `url` and output the result to `path`.

`POST /transform/{$name}` - apply a named transform to a collection [TODO: format of XML payload describing collection]

## NOTE
Outputs will NOT be stored or managed in the database. If a point-in-time output is required, it can be re-generated easily, given that both source XML and transformations will be under version control (the latter on GitHub).