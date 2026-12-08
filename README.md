# Shapely

[![Package Version](https://img.shields.io/hexpm/v/shapely?style=for-the-badge&color=75618E)](https://hex.pm/packages/shapely)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fshapely.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://shapely.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/shapely/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/shapely/actions/workflows/test.yml)

Check JSON values against JSON Schema in Pooka. Every problem comes back
with a JSON Pointer to the value at fault, so a form or an API can show
each one where it belongs. Schemas are plain JSON, built with helper
functions or decoded from text, and can also document an API.

## Installation

```sh
pooka add shapely
```

## Usage

```pooka
module main

import pooka/json.{JObject, JString}
import shapely.{Violation}

main() {
  let person =
    shapely.object([
      #("name", shapely.text() |> shapely.min_length(1)),
      #("email", shapely.text() |> shapely.format("email")),
    ], ["name", "email"])
  let value = JObject([#("email", JString("ada@example"))])
  assert shapely.check(person, value) == [
    Violation("#/name", "is required"),
    Violation("#/email", "must be an email address"),
  ]
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
