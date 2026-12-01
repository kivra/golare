golare
=====

A sentry SDK for erlang

Build
-----

    $ rebar3 compile

OTP Logger
-----

Golare will register itself as an OTP logger handler. The handler will re-shape the logged event to be a sentry event, and send it to the
transport `gen_statem`.

The handler takes events from `notice` up (`logger_level`, or
`SENTRY_LOGGER_LEVEL`). Handler filters belong to one handler, so the ones on
your default handler do not apply to golare's. Give golare its own in
`logger_filters`, a list of `{FilterId, {Fun, Args}}`, which run after
golare's own filter:

```erlang
{golare, [
    {logger_filters, [
        {sasl, {fun logger_filters:domain/2, {stop, sub, [otp, sasl]}}}
    ]}
]}
```

- Write each fun as `fun Module:Function/2`. A sys.config can hold that
  form, but not a `fun(...) -> ... end`.
- golare reads `logger_filters` when it adds its handler: at start, and
  again whenever the transport restarts. Setting it with
  `application:set_env/3` while golare runs does nothing until then.
- A malformed list fails the handler's start, which stops golare's
  supervisor, so the node doesn't boot.
- Don't use `golare` as a filter id. That id is golare's own filter.
- A filter that raises, or returns something that isn't an event, `stop`
  or `ignore`, is removed by OTP. That event, and every later one, then
  goes to Sentry without it, until the transport restarts. A filter that
  keeps secrets out must never raise.
- Filters only see logger events. A direct `golare:capture_event/1` call
  goes to Sentry without passing through them.

Transport states
-----

Initial state is `started` and it will send itself an internal event to connect to the configured DSN, so it transitions to `connecting`. 

The `connecting` state waits for the sentry link to be up, at which point it transitions to `available`.

If the transport is `available` we will transition to `sending` if an event capture happens.

In state `sending` we have outstanding requests on the wire waiting for responses. When all responses have been
received and there are no more events to send it goes back to `available`.

During `sending` sentry can respond with a HTTP 429 (too many requests), and transport goes into `rate-limited`
state until the backoff expires.

When `rate-limited` expires, it will go back to `sending` or `available` depending on if there is events queued to send.

During `rate-limited` any captured events are queued up, and if the queue is too long it will spill events, just like other
states.

In any connected state, if the link goes down it tries to reconnect and goes to state `connecting`.

```mermaid
flowchart TD
    started --> connecting
    connecting --> available
    available --> sending
    available --> connecting
    sending --> available
    sending --> rate-limited
    sending --> connecting
    rate-limited --> available
    rate-limited --> sending
    rate-limited --> connecting
```

