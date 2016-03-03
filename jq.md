# Body parsing with [jq](http://stedolan.github.io/jq/)
## Syntax highlight JSON

    curl -s localhost/api/foo | jq .
    
## Count number of returned objects

    curl -s localhost/api/foo | jq length
    curl -s localhost/api/foo | jq '.[] | length'
    
## Return partial JSON properties

    curl -s localhost/api/foo | jq '.[] | { name: .author.name }'

or shorthand for top-level properties

    curl -s localhost/api/foo | jq '.[] | { name }'
    
## Collapse JSON objects to single line

    curl -s localhost/api/foo | jq -c '.[] | { name }'

## Only return object meeting criteria

    curl -s localhost/api/foo | jq 'select(.arrayProperty | length > 0)'

## List Keys
    
    curl -s localhost/api/foo | jq '.[0] | keys'