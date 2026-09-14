# property

Property-based testing with deterministic generators, shrinking, seed replay, integer and ASCII sources, pairs, and custom objects.

```text
cpm install property@1.0.0
```

```celest
import "property";
property.forAll(42, 500, property.integer(-100, 100), function(value) {
    return value + 0 == value;
});
```

`integer`, `ascii`, `pair`, and `object` create deterministic generators; `generator` wraps a custom producer. `next` returns the next generated value and `replaySeed` exposes the seed needed to reproduce it. `verify` checks one generated case, while `forAll` and `check` run a bounded series and shrink a failing input.

Property callbacks return a truth value or throw. A false result and an exception are failures, not discarded cases. Generated composite values are owned by the runner for the duration of the check; callbacks must clone retained data. The package has no platform-specific backend.
