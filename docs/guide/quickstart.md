# Quick start

## Hong-Ou-Mandel interference in three ways

Python:

```python
import lightsim_quantum as lq

c = lq.Circuit(2).bs(0, 1, cross=0.5)
print(lq.distribution(c, [1, 1]))         # {(2, 0): 0.5, (0, 2): 0.5}: no coincidences

# two Gaussian photons, 50 GHz rms bandwidth, 2 ps apart
r = lq.hom(c, {"mode": 0, "shape": "gaussian", "sigma": 50e9},
              {"mode": 1, "shape": "gaussian", "sigma": 50e9, "delay": 2e-12},
              grid={"span": 1e12, "points": 241})
print(r["coincidence"], r["visibility"])
```

JSON and the CLI:

```json
{"circuit": {"kind": "modes", "modes": 2,
             "elements": [{"modes": [0, 1], "model": "beam_splitter", "cross": 0.5}]},
 "wavelength": 1.55e-6,
 "tasks": [{"type": "distribution", "input": [1, 1]}]}
```

```bash
lightsim-quantum run hom.json
```

Rust:

```rust
use lightsim_quantum::{circuit::ModeCircuit, fock};
let mut c = ModeCircuit::new(2);
c.bs(0, 1, 0.5);
let u = c.transfer(1.934e14)?;
let d = fock::distribution(&u, &[1, 1], 1e-12)?;
```

## A gate with a simulated coupler

```python
import json, lightsim_quantum as lq
coupler = lq.table_from_sparams(sp, inputs=["o1", "o2"], outputs=["o4", "o3"])   # sp from lightsim.sparams.write_sparameters
cnot = lq.gate("cnot_postselected")     # ideal: success 1/9, fidelity 1
```

## Gaussian boson sampling

```python
doc = {"circuit": lq.Circuit(4).unitary(U),
       "tasks": [{"type": "gaussian",
                  "state": [{"op": "squeeze", "mode": k, "r": 0.6} for k in range(4)] + [{"op": "circuit"}],
                  "threshold": "all", "detector_efficiency": 0.9}]}
res = lq.run(doc)["results"][0]
res["click_numbers"]
```

See [circuits.md](circuits.md), [photons.md](photons.md),
[gaussian.md](gaussian.md), [sources.md](sources.md), [gates.md](gates.md)
and the format reference [../reference/json-spec.md](../reference/json-spec.md).
