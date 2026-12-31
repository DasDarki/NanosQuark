# quark-types

[Nebra](https://github.com/nebra-lang/nebra) type declarations for [Quark](../README.md), the utility library for the nanos world server.

Types-only package: it emits no Lua. The declarations are discovered from `nebra_modules/` once the package is installed, and depend on [nanos-world-types](https://github.com/nebra-lang/nanos-world-types) for `Vector`, `Rotator` and `Color`.

## Install

```bash
nebra add @dasdarki/quark-types
```

The Quark package itself still has to be installed on the server and listed in `packages_requirements`, see the [usage](../README.md#usage).

## What you get

The global `Quark` with every module, object and method, generated from the [LuaLS definitions](../library). `Quark` is marked `@side(server)`, so with a `[sides]` block in `nebra.toml` using it from a client file is a compile error.

```lua
local image = Quark.Image.New(256, 256, "#000000")
local width, height = image:GetSize()

Quark.Worker.Run("return ... * 2", 21, nil, function(value: any)
    print(value)
end)
```

Objects such as `QuarkImage` or `QuarkBigInt` are declared as classes, module tables and data shapes like options as interfaces. The operators Quark implements are declared as well:

```lua
local total = Quark.Decimal.New("19.99") * 3
local view = Quark.Buffer.New(16):View("f32")
view[0] = 1.5
local formula = Quark.Math.Compile("2 * x + 1")
local value = formula({ x = 3 })
```

Requires Nebra 0.6.0 or newer.

## Async functions

Every Quark function with an optional callback can be awaited, options that are not needed can be left out. A failure gives `nil` and a message, as in the calls without a callback:

```lua
async function findPlayer(id: string): any
    local response, message = await Quark.HTTP.Get("https://api.example.com/players/" .. id)
    if response == nil then
        error(message)
    end

    return response:Json()
end
```

With a callback the functions return a `QuarkTask` that can be cancelled:

```lua
local task = Quark.HTTP.Get("https://api.example.com/", function(response: QuarkHTTPClientResponse?, message: string?): void
    print(response?.Status ?? message)
end)
task:Cancel()
```

Redis methods with any number of arguments, such as `ListPush`, can be awaited with up to four of them. Use `Quark.Await` for more.

### HTTP handlers

A handler has to send its response before it returns, and an `async` function returns at its first `await`. Do not pass one to `server:Get` directly, the request would be answered with 500. Let the handler wait for it with `Quark.Await`:

```lua
async function login(request: QuarkHTTPRequest, response: QuarkHTTPResponse): void
    local valid = await Quark.Crypto.PasswordVerify(request:Json().password, storedHash)
    response:Json({ ok = valid })
end

server:Post("/login", function(request: QuarkHTTPRequest, response: QuarkHTTPResponse): void
    Quark.Await(login, request, response)
end)
```

An error raised in `login` after an `await` is logged, and the request is only answered with 504 when the `Timeout` of the server is over. Send a response for failures you expect.

## Regenerating

The declarations are generated, do not edit `src/quark.d.neb` by hand. After changing the definitions in `library/`, run from the repository root:

```bash
python3 tools/nebra-types/generate.py
```

`python3 tools/nebra-types/generate.py --check` fails when the declarations are out of date.

`tools/nebra-types/check` is a Nebra project that uses the declarations. It is compiled and then run against the built module with the test host:

```bash
cd tools/nebra-types/check && nebra install && nebra build && cd ../../..
target/test-host/host tools/test-host/host.lua target/release tools/nebra-types/check/out 30
```

## Publishing

The package lives in the `nebra` directory of the Quark repository, versions are the repository's `vX.Y.Z` tags:

```bash
cd nebra
nebra login
nebra publish --description "Nebra type declarations for Quark, the nanos world server utility library"
```
