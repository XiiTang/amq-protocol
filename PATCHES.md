# Boundless patches

Base: amq-protocol v10.9.0 (f03eb210259ad265e9526178d2082b3e8a220de8).

## Receive at most 16 nested field containers

The upstream recursive parser now carries depth and admits up to 64
containers. Boundless's AMQP 0-9-1 receive budget is 16. The existing
array/table dispatch checks that limit for all enclosing frames, including
method tables and Basic content-header properties. The outer container
counts once. Outbound generation keeps the release's separate limit.

Regression: `mixed_received_containers_have_the_same_bound_at_each_entry`
exercises both direct container entries, tagged values and parser reuse.
Boundless qualifies the Connection.Start and Basic content-header effects
through its Lapin integration.

## Zero private LongString storage on drop

The codec owns its LongString allocation, including SASL response/challenge
values. Zero that storage at Drop. Lapin separately clears the frame buffer
that held it on the wire. The codec and Lapin tests qualify the same login
and field handling with this retained duty.

## Preserve non-UTF-8 message fields

RabbitMQ relays arbitrary publisher bytes. Parse Basic.Deliver, GetOk and
Return exchange and routing key, Return reply text, Basic properties and
recursive header keys with byte preservation. Use ShortString::as_bytes
for received data. The legacy text view gives binary values a NUL-prefixed
diagnostic so outbound generation rejects them. Remove Borrow<str> since
that view cannot define key identity. Registration tags and other control
fields retain strict decoding.

The same applies to the reply text of Connection.Close and Channel.Close and
the reason of Connection.Blocked (Boundless #3872). RabbitMQ 3.12 and 3.13
write a name's Latin-1 letters as single bytes there. The strict parser ended
the connection over an explanation, so a 404 for one channel lost the reply
code and every other channel. Upstream refuses such a method as malformed.

Regression in message_keys_preserve_bytes_at_every_depth checks nested
keys, strict control tables and outbound refusal.
explanations_preserve_bytes_and_names_stay_strict checks the three
explanations, a strict name beside them and that none can be sent back. Check template parity
with regen-code.sh and exercise the content paths through Lapin.

## Refuse malformed Basic property headers (Boundless #2520)

10.9.0 reads one word even when the continuation bit is set and ignores
weight. Boundless Get, Consume and returned publishes could expose invented
properties. Reject unsupported continuation and nonzero weight before
decoding values. Keep the normal parser failure path for lapin to report.
Covered by basic_header_requires_zero_weight_and_one_flag_word. Inherited,
unreported by owner decision. Recheck each release and retire when the
decoder rejects both cases.
