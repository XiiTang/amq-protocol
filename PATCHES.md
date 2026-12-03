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
