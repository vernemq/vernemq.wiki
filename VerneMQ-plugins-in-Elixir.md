This is a guide to writing a very basic VerneMQ plugin in Elixir. [This repo](https://github.com/trarbr/vernemq_elixir_plugin) contains an Elixir project which is identical to what you'll have when you're done, and also has a Vagrantfile that sets up an environment with all the prerequisites.

## Prerequisites

To build a the plugin you'll need versions of Elixir and Erlang/OTP installed which are compatible to the one that VerneMQ was built with. As of VerneMQ 1.2.0, the binaries provided by VerneMQ are built with Erlang/OTP 19.This means you'll need to use Elixir 1.4 or below (Elixir 1.5 requires Erlang/OTP 20).

This guide was built with the following versions:

- VerneMQ 1.2.0 (installed with binary from VerneMQ's download page)
- Erlang 19.3.6
- Elixir 1.4.5 

The guide was written for Ubuntu, but should work on any OS that VerneMQ can be built for.

## Project setup

First create a new project by running `mix new vernemq_elixir_plugin --sup`.

We'll use [distillery](https://hex.pm/packages/distillery) to compile our project into an Erlang release. This makes it easier to use as a VerneMQ plugin as it will bundle Elixir with your code.

Add `distillery` as a dependency by adding it to your `mix.exs` file:

```elixir
defp deps do
  [
    {:distillery, "~> 1.5", runtime: false},
  ]
end
```

Then run `mix deps.get` and generate the release configuration file with `mix release.init`.

VerneMQ is going to load your application into its own instance of the Erlang VM. For this reason, we don't need to include ERTS. Open `rel/config.exs` and specify:

```elixir
environment :prod do
  set include_erts: false
  ...
end
```

## Writing the code

The first thing VerneMQ will do when starting your plugin is to call the `start/2` function in your application module. Let's leave a print statement so we can check it's been started. Open `lib/vernemq_elixir_plugin/application.ex` and add this line at the top of the `start/2` function:

```elixir
  def start(_type, _args) do
    IO.puts("*** VernemqElixirPlugin starting")
    ...
  end
```

We'll implement a handler for all VerneMQ hooks - see [the docs](https://vernemq.com/docs/plugindevelopment/) for a description of each hook. For this basic plugin we'll simply print a message to stdout whenever a hook is called. Open `lib/vernemq_elixir_plugin.ex`and replace the text there with the following:

```elixir
defmodule VernemqElixirPlugin do
  # Session lifecycle
  def auth_on_register(_peer, {_mountpoint, clientid}, _username, _password, _clean_session?) do
    IO.puts("*** auth_on_register #{clientid}")
    {:ok, []}
  end

  def on_register(_peer, {_mountpoint, clientid}, username) do
    IO.puts("*** on_register #{clientid} / #{username}")
    :ok
  end

  def on_client_wakeup({_mountpoint, clientid}) do
    IO.puts("*** on_client_wakeup #{clientid}")
    :ok
  end

  def on_client_offline({_mountpoint, clientid}) do
    IO.puts("*** on_client_offline #{clientid}")
    :ok
  end

  def on_client_gone({_mountpoint, clientid}) do
    IO.puts("*** on_client_gone #{clientid}")
    :ok
  end

  # Subscribe flow
  def auth_on_subscribe(_username, {_mountpoint, clientid}, topics) do
    IO.puts("*** auth_on_subscribe #{clientid}")
    {:ok, topics}
  end

  def on_subscribe(_username, {_mountpoint, clientid}, _topics) do
    IO.puts("*** on_subscribe #{clientid}")
    :ok
  end

  def on_unsubscribe(_username, {_mountpoint, clientid}, _topics) do
    IO.puts("*** on_unsubscribe #{clientid}")
    :ok
  end

  # Publish flow
  def auth_on_publish(_username, {_mountpoint, clientid}, _qos, topic, payload, _flag) do
    IO.puts("*** auth_on_publish #{clientid} / #{topic} / #{payload}")
    {:ok, payload}
  end

  def on_publish(_username, {_mountpoint, clientid}, _qos, topic, payload, _retain?) do
    IO.puts("*** on_publish #{clientid} / #{topic} / #{payload}")
    :ok
  end

  def on_deliver(_username, {_mountpoint, clientid}, topic, payload) do
    IO.puts("*** on_deliver #{clientid} / #{topic} / #{payload}")
    :ok
  end

  def on_offline_message({_mountpoint, clientid}, _qos, topic, payload, _retain?) do
    IO.puts("*** on_offline_message #{clientid} / #{topic} / #{payload}")
    :ok
  end
end
```

You'll also need to tell VerneMQ which hooks are implemented in the plugin. This is done by adding the following in the `mix.exs` file:

```elixir
  def application do
    [
      env: [vmq_plugin_hooks()],
      ...
    ]
  end

  defp vmq_plugin_hooks do
    hooks = [
      {VernemqElixirPlugin, :auth_on_register, 5, []},
      {VernemqElixirPlugin, :on_register, 3, []},
      {VernemqElixirPlugin, :on_client_wakeup, 1, []},
      {VernemqElixirPlugin, :on_client_offline, 1, []},
      {VernemqElixirPlugin, :on_client_gone, 1, []},
      {VernemqElixirPlugin, :on_register, 3, []},
      {VernemqElixirPlugin, :on_register, 3, []},
      {VernemqElixirPlugin, :auth_on_subscribe, 3, []},
      {VernemqElixirPlugin, :on_subscribe, 3, []},
      {VernemqElixirPlugin, :on_unsubscribe, 3, []},
      {VernemqElixirPlugin, :auth_on_publish, 6, []},
      {VernemqElixirPlugin, :on_publish, 6, []},
      {VernemqElixirPlugin, :on_deliver, 4, []},
      {VernemqElixirPlugin, :on_offline_message, 5, []}
    ]
    {:vmq_plugin_hooks, hooks}
  end
```

Now all we need is to bundle the plugin. This is done with `MIX_ENV=prod mix release --env prod`.

## Enabling the plugin

The console output from the release command above should tell you the path to directory containing your release. In my case it's `/home/ubuntu/vernemq_elixir_plugin/_build/prod/rel/vernemq_elixir_plugin`. To enable the plugin you'll have to add this path to the VerneMQ configuration file. Add the following to `/etc/vernemq/vernemq.conf`:

```
plugins.vernemq_elixir_plugin = on
plugins.vernemq_elixir_plugin.path = /home/ubuntu/vernemq_elixir_plugin/_build/prod/rel/vernemq_elixir_plugin
```

Then start VerneMQ:

```sh
sudo systemctl enable vernemq
sudo systemctl start vernemq
```

## Testing the plugin

The output from the calls to `IO.puts` will be visible in the file `/var/log/vernemq/erlang.log.1`. If you open it, you should see a line with the text `*** VernemqElixirPlugin starting`.

To test the hooks we'll need to subscribe and publish messages. This is easily achieved with the tools `mosquitto_sub` and `mosquitto_pub` from [Mosquitto](https://mosquitto.org/). Start a subscriber in one terminal:

```sh
mosquitto_sub -t '#'
```

Use another terminal to publish messages:

```sh
mosquitto_pub -t 'hello' -m 'vernemq plugin in elixir!'
```

If you check `/var/log/vernemq/erlang.log.1` you should see that all the messages for the hooks have been printed!

## Other resources

- [A blog post](https://vernemq.com/blog/2016/09/29/building-an-elixir-plugin-for-vernemq.html) from the VerneMQ team. It shows how to make a plugin that performs HTTP requests, and how to use `vmq-admin` to administrate plugins.