Include snippets of the record as Schema.org in the header of single item view pages.

Generate the following fields using Solr data:

* title: from the 245ab field
* author: check author type, create `{ }` with type based on author type and name as the full name.
* @type: map the formats we've mapped from format to the schema.org types. Use CreativeWork for Other/not.

Should we consider adding other things? Start here?

This is a post-initial-release project.

## Code Reference from Searchworks

https://github.com/sul-dlss/SearchWorks/blob/master/app/views/catalog/_schema_dot_org_default.html.erb

https://github.com/sul-dlss/SearchWorks/blob/master/app/models/concerns/schema_dot_org.rb