Some time ago I started writing some notes about trough. I didn't get very far but I still refer to those notes from time to time, so they might be useful for others. And of course we can continue to flesh them out.

Some of the topics that ought to be covered here:

- segments
- in hdfs
- minimum assignments
- trough-read
- trough-write
- schemas
- write locks
- segment manager restful api (provision for write, promote to hdfs, register schemas)
- sync server - assigns segments under read to trough workers
- sync local - pulls down assigned segments, removes unassigned segments
- details of what happens when segment becomes writable, or new segment appears in hdfs

## _Trough is a system for managing many small-ish sqlite databases._

In trough parlance each of these sqlite databases is called a **segment**.
Trough uses rethinkdb to manage the state of the cluster and HDFS for long term
storage of segments.

A trough client that wants to read from a database first finds where the
segment lives by querying rethinkdb like so (rethinkdb javascript syntax):

    var url = r.db('trough_configuration').table('services')
      .getAll('my_segment', {index:'segment'})
      .filter({'role':'trough-read'})
      .filter(function(svc) { return r.now().sub(svc('last_heartbeat')).lt(svc('ttl')); })
      .orderBy('load')(0)('url')

Then the client sends raw sql `select` statements to the resulting url via
http POST. The results come back as json:

    $ curl --data-binary 'select * from host_statistics limit 3;' http://wbgrp-svc136:6444/?segment=537418
    [{"queued":0,"warc_all_content_bytes":268409,"blocked":0,"new_size":260754,"new_count":3508,"host":"dns:","all_size":268409,"out_of_scope":0,"id":1,"warc_new_count":3508,"warc_new_content_bytes":260754,"all_count":3580,"warc_all_count":3580},
    {"queued":0,"warc_all_content_bytes":76112469,"blocked":0,"new_size":2066191,"new_count":39,"host":"www.ocsec-bccst.gc.ca","all_size":76112469,"out_of_scope":2,"id":2,"warc_new_count":39,"warc_new_content_bytes":2066191,"all_count":1710,"warc_all_count":1710},
    {"queued":0,"warc_all_content_bytes":9847075,"blocked":0,"new_size":0,"new_count":0,"host":"1759.ccbn-nbc.gc.ca","all_size":9847075,"out_of_scope":0,"id":3,"warc_new_count":0,"warc_new_content_bytes":0,"all_count":125,"warc_all_count":125}]

Segments are considered read-only if there is no write lock for them.

Sync server and sync local are responsible for read-only segments.

Sync server does this over and over in a loop:

1. hold election
2. if I am the elected leader
   1. get list of trough workers from rethinkdb
   2. look up host ring assignments in rethinkdb
   3. if ring assignments are missing hosts or have extras, adjust ring assignments and save to rethinkdb
   4. list all the segments in hdfs
   5. compute segment assignments
   6. harmonize segment assignments in rethinkdb with computed assignments (add assignments, remove assignments as appropriate)
3. sleep until time for next loop

Sync local has two threads.
Thread 1:

1. loads its assignments from rethinkdb
2. pulls down missing segments from hdfs
3. deletes any segments not assigned to it, as long as there are enough other trough workers serving it

Thread 2:

1. heartbeats service entries for segments on disk
