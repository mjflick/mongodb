# mongodb

A client for MongoDB for [Strada](https://github.com/strada-lang/strada-lang), after Perl's `MongoDB` module: documents, queries, updates, bulk writes, aggregation,
indexes, SCRAM login, TLS, and finding the primary of a replica set. All in Strada: no C driver is needed, only OpenSSL for TLS.

```bash
pacco add mongodb
```

```strada
use lib "pacco_modules";
use MongoDB;

func main() int {
    my $client = MongoDB->connect("mongodb://localhost:27017");
    my $books = $client->ns("readme.books");

    $books->insert_many([{ title => "Dune", year => 1965 }, { title => "Emma", year => 1815 }]);
    $books->update_one({ title => "Emma" }, { '$set' => { author => "Austen" } });

    my $c = $books->find({ year => { '$gt' => 1800 } })->sort({ year => 1 });
    while (defined(my $d = $c->next())) { say($d->{"year"} . " " . $d->{"title"}); }

    $books->drop();
    return 0;
}
```

With login and TLS: `MongoDB->connect("mongodb://user:password@db1.example,db2.example/?replicaSet=rs0&tls=true&tlsCAFile=ca.pem")` and `use IO::Socket::SSL;`.
The comments at the top of `lib/MongoDB.strada`, `MongoDB/Collection.strada` and `MongoDB/Cursor.strada` are the reference (`stradadoc FILE`).

## What is missing

- Transactions and sessions, change streams, GridFS, compression, client-side encryption.
- Reading from secondaries; `mongodb+srv://`; logins other than SCRAM (no X.509, LDAP, Kerberos).
- One connection for each client; it is not for several threads at once.
- Errors are thrown as text; `$client->last_error()` has the code and the parts.

## Tested against

MongoDB 8.0: a single server, and a replica set of three with TLS and login whose primary was killed and asked to step down while a program wrote. The document format was
compared with that of Python's driver (pymongo) on 3000 random documents. Not tried with older versions, sharded clusters, Atlas or servers of others that speak the protocol.
The tests in `t/server.strada` need a server; they make and drop databases that begin with `strada_test_`:

```bash
MONGODB_TEST_URI=mongodb://localhost:27017 pacco check
```
