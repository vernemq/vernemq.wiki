# Shared Subscriptions

## I don' get messages when subscribing to the shared topic, but it's fine directly

Please check that your client is allowed on the '#' topic in you ACL and not just the real topic as ACL are enforced before the $share 

# Plugins

## I get a `mandatory chunk of type 'Atom' not found` error when loading a plugin

This happens if a plugin is compiled with Erlang/OTP20 and is being loaded into
VerneMQ compiled with an earlier version of Erlang/OTP.

Either build VerneMQ with Erlang/OTP20 or build the plugin with the Erlang/OTP
version used to compile VerneMQ.
