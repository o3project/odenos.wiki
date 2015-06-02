Concurrency
===========

ODENOS follows [Actor Model](http://en.wikipedia.org/wiki/Actor_model) for concurrency.

Although Actor Model is thought of as a very old technique for concurrency and linear scalability (e.g., a similar technique was used by central office switches (Telephony) some ten years ago), relatively new languages such as Scala adopted the model.

Since ODENOS support multi-languages (Java, Python, Ruby...), ODENOS uses Redis as a messaging bus and ODENOS-original Actor Model implementation.

ODENOS assigns virtually a single thread to each actor (an instance of ODENOS RemoteObject class), and ODENOS's MessagaDispatcher put a mail in a mailbox for each actor.

Running ODENOS on cloud is an interesting idea in a sense that you may add actors on demand to deal with bursty load.

