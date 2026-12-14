# Using as a Go Module

[Back to the README](../README.md) · [Input and output reference](api.md) · [Sizing assumptions](sizing.md)

## Install

Pin a tagged release rather than a pseudo-version:

```bash
go get github.com/igroene/mongodboperatorcalculator@v0.3.0
```

Releases and their notes are listed on the [GitHub releases page](https://github.com/igroene/mongodboperatorcalculator/releases). See [Versioning and public API](#versioning-and-public-api) for what a version bump means.

## Calculate a configuration

This complete example calculates a replica-set configuration and prints the JSON result:

```go
package main

import (
    "fmt"
    "log"

    MO "github.com/igroene/mongodboperatorcalculator/src/mongodboperatorcalculator"
)

func main() {
    var conf MO.Configuration
    conf.Init()

    var calculator MO.MongoDBOperatorCalculator
    request := MO.ConfigurationRequest{
        Output:      MO.ResultOutputFormatJson,
        DBType:      MO.DbTypeReplicaSet,
        Dimension:   MO.Dimension{Id: 4},
        LoadType:    MO.LoadType{Id: MO.LoadTypeSomeWrites},
        Connections: 500,
        MongoDBVersion: MO.Version{Major: 7, Minor: 0, Patch: 0},
    }

    request = calculator.Init(request, conf)
    calculationErr, message, families := calculator.GetCalculate()
    if calculationErr != nil {
        log.Fatalf("calculation failed: %v", calculationErr)
    }

    output, err := calculator.GetJSONOutput(message, request, families)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(output.String())
}
```

The public `Init()` signature is intentionally compatible with the MySQL calculator. Validation and calculation errors are returned by `GetCalculate()`. Use `message.MType` to tell an overload (`3001`) from an invalid request (`5001`); the error text and `message.MName`/`message.MText` are descriptive and may change between releases. Unlike the HTTP API, the Go API cannot reject unknown fields; everything else is validated the same way.

## Fetch supported metadata

With the calculator above, retrieve supported layouts instead of calling the HTTP `/supported` endpoint. Add `encoding/json` to the imports:

```go
supported := calculator.GetSupportedLayouts()
metadata, err := json.MarshalIndent(supported, "", "  ")
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(metadata))
```

## Use a custom dimension

`Memory` is parsed by `Init`; you can also set `MemoryBytes` directly and leave `Memory` empty. After changing the dimension, initialize and calculate again:

```go
request.Dimension = MO.Dimension{
    Id:     MO.DimensionOpen,
    Cpu:    4000,
    Memory: "8Gi",
}
request = calculator.Init(request, conf)
calculationErr, message, families = calculator.GetCalculate()
if calculationErr != nil {
    log.Fatalf("calculation failed: %v", calculationErr)
}
```

## Access a family and parameter

After a successful calculation:

```go
mongodbFamily, err := calculator.GetFamily(MO.FamilyTypeMongoDB)
if err != nil {
    log.Fatal(err)
}

storage := mongodbFamily.Groups[MO.GroupNameStorage].Parameters
fmt.Println(storage["wiredTiger.engineConfig.cacheSizeRatio"].Value)

// The cache size the operator will pass to mongod (informational).
config := mongodbFamily.Groups[MO.GroupNameConfiguration].Parameters
fmt.Println(config["storage.wiredTiger.engineConfig.cacheSizeGB"].Value)
```

## Versioning and public API

Releases are tagged with [semantic versions](https://semver.org/), and the tag always matches the `VERSION` constant. The public API is the exported surface of the `mongodboperatorcalculator` package, listed below.

**Stable.** You can rely on these names, signatures, and values:

- Types `MongoDBOperatorCalculator`, `Configuration`, `ConfigurationRequest`, `Dimension`, `LoadType`, `Version`, `Versions`, `MongosConfiguration`, `BackupConfiguration`, `ResponseMessage`, `Family`, `GroupObj`, `Parameter`, `ProbeSettings`, and `ConfigServerTier`, including their exported fields and JSON tags.
- Methods on `MongoDBOperatorCalculator` (`Init`, `GetCalculate`, `GetFamily`, `GetJSONOutput`, `GetHumanOutput`, `GetSupportedLayouts`), on `Configuration` (`Init`, `Families`, `GetDimensionByID`, `GetLoadByID`, `ResolveDimension`), and `Dimension.ConvertMemoryToBytes`.
- Identifier constants: `DbType*`, `LoadType*`, `DimensionOpen`, `DimensionConnectionDriven`, `FamilyType*`, `GroupName*`, `ResultOutputFormat*`, and the message codes `OkI`, `ClosetolimitI`, `OverutilizingI`, `ErrorexecI`, `ConnectionRecalculated`, and `ResourcesRecalculated`.
- Input limits: `MaxDimensionCPU`, `MaxDimensionMemory`, `MaxConnections`, `MaxMongosCount`, and `DefaultMongosCount`.
- The supported MongoDB version range: `MongoDBMinSupported` and `MongoDBMaxSupported`. Widening the range is an addition; narrowing it is a breaking change.
- Group and parameter names inside the returned families, such as `net.maxIncomingConnections`.

**Sizing assumptions.** The names are stable, but the values are model inputs that can be tuned in any minor release:

- Capacity and connection model: `WiredTigerCacheRatio`, `MinCacheSizeGB`, `RequestPct`, `CloseLimitPct`, `ConnectionHeadroomPct`, `InternalConnectionOverhead`, `MongosPoolConnectionsPerShard`, `MongosPoolConnectionsPerConfig`, `ConnectionStackMemory`, and the `Mongod*`, `Mongos*`, `MinMongod*` constants.
- Sidecar and operator defaults: `PMM*`, `PBMAgent*`, `ConfigServerTiers`, and the `*Probe` variables. These follow the operator release named in `OperatorVersion`.

**Not covered.** These can change in any release:

- Message text: `OkT`, `ClosetolimitT`, `OverutilizingT`, `InvalidRequestT`, `ErrorexecT`, and the `MName`/`MText` values returned at runtime.
- The values of `VERSION` and `OperatorVersion`.
- The `Configurator` type, which is exported only for internal use, and everything unexported.

**Version bumps.** While the module is below `v1.0.0`:

| Change | Bump |
|---|---|
| Removing or renaming anything stable, changing its type or value, or changing a JSON tag | Minor |
| Changing a sizing assumption value, or anything else that changes calculation output, including bug fixes | Minor |
| Adding to the public API, or a fix that leaves calculation output unchanged | Patch |

From `v1.0.0`, a breaking change to the stable API requires a major version. Every release lists the changes to the public API and sizing assumptions in its [release notes](https://github.com/igroene/mongodboperatorcalculator/releases).
