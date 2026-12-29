# B0011 Distribution Fuse Calculator

Places and sizes fuses on radial medium-voltage distribution feeders. The feeder is drawn as a one-line diagram. The program calculates the single-line-to-ground (SLG) fault current at each fuse and picks EEI-NEMA T links that coordinate with the fuses below them.

ECE 6320 term project by Gabriel Chamon and Micheal Elrod-Mocek.

![Screenshot](docs/screenshot.png)

## Setup

Requires Python 3.10 or later.

```sh
git clone https://github.com/MichealElrodMocek/B0011-dist-fuse-calculator.git
cd B0011-dist-fuse-calculator
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Usage

```sh
fusecalc                                              # empty feeder
fusecalc examples/demo_first_fuse_per_lateral.json    # example feeder
pytest                                                # tests
```

| Tool or command | Key |
|---|---|
| Select | `V` or `Esc` |
| Bus | `B` |
| Transformer | `T` |
| Line | `L` |
| Fuse | `F` |
| Auto-place fuses | `Ctrl+Shift+A` |
| Autosize fuses | `Ctrl+Shift+F` |
| Run study | `F5` |

- Auto-place adds transformer cutouts, lateral and sub-lateral fuses, and sectionalizing fuses on long laterals. Fuses placed by hand are kept.
- Autosize sets every fuse to Auto and sizes it.
- Run study recalculates but keeps ratings that were typed in. It also runs after each edit unless turned off in the Protection menu.
- Feeders are saved as JSON.

## Method

A study makes two passes over the feeder:

1. Fault current, from the source down. The first fuse on a branch uses `feederTapCurrent`. Fuses below it use `latFuseCurrent`, one call per line segment.
2. Fuse size, from the ends up. `fuseSize` uses the fault current, the connected load, the largest downstream transformer, and the largest fuse directly below. Transformer cutouts use `xfmrFuseSize` (125% of rated current).

The solver functions are in `fusecalc/engine/fuse_sizing.py`:

| Function | Returns |
|---|---|
| `feederTapCurrent` | SLG fault current at a tap on the feeder, A |
| `latFuseCurrent` | SLG fault current at the end of a lateral segment, A |
| `fuseSize` | T link rating for a line fuse |
| `xfmrFuseSize` | T link rating for a transformer cutout |

`fusecalc/engine/adapter.py` builds the arguments from the drawing. The conductor order in `fusecalc/data/conductors.json` and the temperature order in `fusecalc/model.py` must match the arrays in the solver. `tests/test_engine.py` checks this.

## Files

| Path | Purpose |
|---|---|
| `fusecalc/model.py` | Feeder data model, JSON load and save |
| `fusecalc/topology.py` | Radial tree, validation, load totals |
| `fusecalc/placement.py` | Fuse placement rules |
| `fusecalc/library.py` | Conductor list |
| `fusecalc/engine/` | Solver and adapter |
| `fusecalc/gui/` | PySide6 editor |
| `examples/` | Example feeders |
| `tests/` | Tests |

## Limitations

- Coordination pass/fail and margin are not shown. `fuseSize` does not return the table limit.
- A fuse above a 200T fuse is also sized at 200T, with no warning that the two cannot coordinate.
- Three-phase and minimum fault currents are not calculated.
- Laterals use the neutral conductor set for the whole study.

## License

GPL-3.0. See [LICENSE](LICENSE).
