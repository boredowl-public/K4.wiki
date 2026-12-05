# 2DPOLAR: polar plots and RADAR

[← Dashboard plug-ins](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins) | [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets)

`2DPOLAR` plots angle/radius samples, with up to seven traces. Its sector, bearing convention, radial traces and fading support radar-style displays. **RADAR is an application of the `2DPOLAR` widget, not a separate registered type.**

Register **2DPOLAR** with the absolute path to `installable-jars/2dpolar/dist/2dpolar.jar` in the `au.com.boredowl.kate` checkout. See the [installation guide](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins#install-and-use-a-widget).

## Properties

| Property | Default | Meaning |
| --- | --- | --- |
| `degrees` | `360` | Angular span, greater than 0 and at most 360; fractions allowed. |
| `start` | `0` | First logical angle of the sector, in degrees. |
| `zero` | `right` | Zero-bearing direction: `right`, `up`, `left`, `down`. |
| `direction` | `ccw` | Increasing-angle direction: `ccw` or `cw`. |
| `rmin` | `0` | Nonnegative radius mapped to the centre. |
| `rmax` | `100` | Radius at the outer ring; must exceed `rmin`. |
| `points` | `1000` | Retained samples per trace, 1–100000. |
| `lines` | `0` | 0: points; 1: points and straight connecting lines. |
| `<trace>-style` | inherits `lines` | `points`, `lines`, or `radial`. |
| `<trace>-points` | inherits `points` | Per-trace retained-sample limit, 1–100000. |
| `<trace>-fade` | `0` | Seconds until invisible; 0 disables fading. |
| `rlabel` | `Radius` | Radial quantity or units shown beside the title. |

Angles are in **degrees**. `zero=right,direction=ccw` gives mathematical angles; `zero=up,direction=cw` gives compass bearings. A forward half-circle uses `degrees=180,start=-90,zero=up,direction=cw`. Angles wrap at 360°. `rmin` maps to the centre; it does not create an empty inner annulus.

## Traces and data

```forth
1 1 ." Radar" dashboard
0 0 ." radar[returns,beam]:2dpolar(degrees=180,start=-90,zero=up,direction=cw,rmax=100,points=600,beam-style=radial,beam-points=180,returns-fade=4,beam-fade=0.6)" widget
render
45 60 2 tuple radar~returns
45 100 2 tuple radar~beam
```

Input is `( angle radius 2 tuple trace-word )`. `radar[returns,beam]` creates the words `radar~returns` and `radar~beam`. A single-trace widget named `scan` accepts `45 75 2 tuple scan`.

A radial trace draws from the centre to the supplied radius. Use `rmax` for a full-length sweep beam. `beam-points=1` retains only the latest beam; a larger value permits a fading trail. Property prefixes are the short trace names (`beam`, not `radar~beam`).

| Command | Meaning |
| --- | --- |
| `0 radar-clear` | Clear all traces. |
| `1 radar-clear` | Clear the first trace; use 2 for the second, etc. |
| `4 radar~returns.fade` | Set return persistence to four seconds. |
| `0.6 radar~beam.fade` | Set beam persistence to 0.6 seconds. |
| `0 radar~returns.fade` | Disable fading for returns. |

Fade methods consume one finite, nonnegative number of seconds. A single-trace widget uses `scan.fade`.

## Persistence and limits

Fading is linear and uses monotonic time since sample receipt, independently of tuple timestamps. Changing a fade duration retains the samples and their original ages; increasing persistence can reveal old samples still in the buffer. Expired samples remain in bounded history until evicted or cleared. Connecting lines use timestamp order and the lower opacity of their endpoints; invisible or out-of-range samples break connections. The grid and legend do not fade.

Samples outside the visible sector or radial range are not drawn. Negative radii and non-finite coordinates are rejected. Samples are retained before first render and across re-renders. Fade redraws run at up to 25 frames per second while needed.

## Continuous sweep with fade sliders

This example uses independent sliders for return and beam persistence. Ctrl+C stops acquisition; the sliders can still adjust retained data.

```forth
(* Provision 2DPOLAR 1.3.0 first. Run this record; Ctrl+C stops the sweep. *)
9 2 ." Radar sweep" dashboard
0 0 2 8 ." #radar[returns,beam]:2dpolar(degrees=180,start=-90,zero=up,direction=cw,rmax=100,points=600,lines=1,rlabel=Range,beam-style=radial,beam-points=180,returns-fade=4,beam-fade=0.6)" widget

: set-returns-fade radar~returns.fade ;
: set-beam-fade radar~beam.fade ;

8 0 ." returns-fade-control:value(prefix=Returns fade:,suffix=_s,width=5,decimals=1,min=0,max=10,slider=true,onchange=set-returns-fade)" widget
8 1 ." beam-fade-control:value(prefix=Beam fade:,suffix=_s,width=5,decimals=1,min=0,max=5,slider=true,onchange=set-beam-fade)" widget
render
4 returns-fade-control
0.6 beam-fade-control

-90 parameter sweep-angle
2 parameter sweep-step
0 parameter sweep-phase
30 parameter sweep-ms

(* Simulated range: changing angular profile plus small random noise. *)
: radar-range
  sweep-angle 3 * 0.0174532925199433 * sweep-phase + sin
  18 * 60 +
  random 7 mod 3 - +
;

: radar-tick
  sweep-angle radar-range 2 tuple radar~returns
  sweep-angle 100 2 tuple radar~beam

  sweep-angle sweep-step + sweep-angle.set
  sweep-angle 90 < not if
    90 sweep-angle.set -2 sweep-step.set
  then
  sweep-angle -90 > not if
    -90 sweep-angle.set 2 sweep-step.set
  then

  sweep-phase 0.03 + sweep-phase.set
;

: radar-run
  0 radar-clear
  -90 sweep-angle.set
  2 sweep-step.set
  0 sweep-phase.set
  begin
    radar-tick
    sweep-ms delay
    false
  until
;

radar-run
```

## Build and verification

From the 2dpolar project, run `python3 build.py --test`. Use `--kat-root` or `--classpath` for another KAT installation. Java 21+ is required. Tests cover geometry, histories, fading, methods and the sweep example. Native SWT validation encountered a macOS Cocoa/Swift array error; visual behaviour remains unverified.
