## Version

A new version shall be triggered by a *significant change* to content committed to the system.
A significant change is defined as a change to one or both of:
- the non-structural composition of the content (additions, deletions, or modifications: e.g. textual changes or changes to any non-textual elements that participate in the content, such as images);
- the structure of the content when captured as structured data, i.e. a change of any kind that has an impact on the _logical_ structure of the XML. For example, a change to the ordering of attributes or to insignificant whitespace in the _physical_ XML document does not affect the logical structure.

The latter class of significant change may therefore be taken to mean a change as identified by a structure-aware comparison of the previous with the current instance of a document.

### NOTE
The system may impose further, localised conditions on the significance of changes to markup beyond those detailed above, as required. These will not be part of the core versioning functionality and will be configured as needed.

### API
`{$content-item}/`

`~versions` retrieves the URLs of the available versions of a given item of content [format?]

`~versions/latest` retrieves the latest version

`~versions/{$version-number}` retrieves a version by number

`~versions/before/{$date}` retrieves any version(s) before a given (ISO 8601) date [format?]

`~versions/after/{$date}` retrieves any version(s) after a given date [format?]

`~versions/between/{$from-date}/{$to-date}` retrieves any version(s) between the given date range [format?]