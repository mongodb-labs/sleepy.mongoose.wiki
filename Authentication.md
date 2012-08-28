h3. Usage

    http://localhost:27080/dbname/_authenticate

h3. Description

Authenticates a connection.  Authentication is required before sending any reads or writes to a database started with `--auth` or `--keyFile`.  

Once a connection is authenticated, it will remain authenticated until it is closed.  Thus, reads and writes can be run normally.

h3. Request Types

POST

h3. Arguments

Required arguments:

* @username=username@ (string)
* @password=password@ (string)

Optional arguments:

None.

h3. Return Values

On success:

    {"ok" : 1}

On failure, an error message will be returned.

h3. Example

Logging into the `foo` database.

    $ curl --data 'username=someUser&password=mySecretPassword' 'http://localhost:27080/foo'
    {"ok" : 1}
    $ # now this will work:
    $ curl --data 'docs=[{"x":1}]' 'http://localhost:27080/foo/bar/_insert'
    $ # this will not (wrong database):
    $ curl --data 'docs=[{"x":1}]' 'http://localhost:27080/baz/bar/_insert'