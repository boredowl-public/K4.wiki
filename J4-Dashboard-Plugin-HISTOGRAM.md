# HISTOGRAM: frequency bins and expected distributions

[← Dashboard plug-ins](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins) | [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets)

`HISTOGRAM` counts numeric samples into bins. It supports expanding ranges and a J4 callback for predicted probabilities, displayed as markers with optional connecting lines.

Register **HISTOGRAM** with the absolute path to `installable-jars/histogram/dist/histogram-widget.jar` in the `au.com.boredowl.kate` checkout. See the [installation guide](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins#install-and-use-a-widget).

## Properties

| Property | Default | Meaning |
| --- | --- | --- |
| `min` | `0` | Initial lower bin edge. |
| `max` | `100` | Requested initial upper bin edge; must exceed `min`. |
| `bin-width` | `10` | Positive, finite bin width. |
| `discard-outside` | `true` | Discard out-of-range samples; `false` adds bins instead. |
| `expected` | unset | J4 word returning a bin probability from its lower and upper edges. |
| `expected-lines` | `false` | Connect expected markers with lines; markers remain visible. |

`min` and `max` must be finite. Bins include the lower edge and exclude the upper edge: **[lower, upper)**. The requested upper edge rounds up to a complete bin if necessary. For example, `min=0,max=1,bin-width=0.3` produces four bins ending at 1.2, so 1.1 is in range. Use aligned bounds when `max` must be the precise cutoff.

With `discard-outside=true`, a sample beyond the effective range increments the discarded counter. A sample exactly at the effective upper edge is outside. With `false`, bins are added at either end without moving existing boundaries or clamping samples into edge bins.

At most 10000 bins are permitted. Excessive expansion or non-finite input reports an error before changing counts. Increase `bin-width` for a wider numeric span.

## Input and methods

```forth
1 1 ." Histogram" dashboard
0 0 ." hist:histogram(min=0,max=100,bin-width=5,discard-outside=true)" widget
render
42 hist
37 hist.add
```

| Command | Stack effect | Meaning |
| --- | --- | --- |
| `hist` or `hist.add` | `( value -- )` | Count one sample. |
| `hist.add-count` | `( value count -- )` | Add a nonnegative integer frequency; 0 is a no-op. Maximum count per call is 2^53−1. |
| `hist.clear` | `( -- )` | Clear counts and discarded total; restore the current initial range. |
| `hist.range` | `( min max -- )` | Set a new initial range and clear counts, retaining bin width and discard policy. |
| `hist.refresh-expected` | `( -- )` | Run the expected callback for every bin and cache its probabilities. |

Invalid range changes preserve existing data. Counts are cumulative and survive dashboard re-rendering, but not application restarts; raw samples are not retained. The count axis scales automatically. With more bins than screen pixels, neighbouring bars can overlap visually.

## Expected-value markers

The callback contract is:

```forth
( lower-edge upper-edge -- probability )
```

It must consume both edges and leave exactly one finite probability between 0 and 1. For each bin the widget draws a yellow marker at:

- **X:** the centre of the bin.
- **Y:** predicted probability × accepted sample count.

`expected-lines=true` joins adjacent markers; `false` draws markers only. The vertical scale includes predictions as well as observed counts.

Call `hist.refresh-expected` after defining the callback, changing its underlying distribution, or changing the range (including automatic expansion). Each callback runs with an isolated J4 stack. Probabilities are cached: painting does not execute J4, and subsequent samples rescale predicted counts without repeating the callback. Predictions for mismatched boundaries are hidden until refreshed. Invalid or undefined callbacks report an error and remove cached predictions. Do not change the histogram range or recursively refresh from inside the callback.

Probabilities are multiplied by the **accepted** count even when out-of-range values were discarded. For a truncated population, return probabilities conditional on the population represented by the accepted samples if that is the comparison you intend.

## Dice sums with a slider

The complete example below uses a ten-row, two-column dashboard. Each histogram spans nine rows; the dice-count slider spans both columns in the final row.

The slider selects 1–12 dice and, after a 300 ms pause, generates 10000 simulated sums and recalculates the exact distribution by discrete convolution. One die is uniform, two form a triangle, and twelve approximate a normal curve with mean 42 and standard deviation √35 ≈ 5.916.

Both histograms show yellow expected markers with connecting lines. On the observed plot these reveal random sampling variation; on the exact plot they coincide with the bars. Count axes scale independently: the observed total is 10000, while exact frequencies total 6^N. This example shows the **exact dice expectation**, not a fitted Gaussian curve.

```forth
(* Register HISTOGRAM using the updated dist/histogram-widget.jar first. *)
10 2 ." Dice sums: observed and exact" dashboard
0 0 1 9 ." #observed:histogram(min=1.5,max=12.5,bin-width=1,discard-outside=true,expected=dice-expected,expected-lines=true)" widget
0 1 1 9 ." #exact:histogram(min=1.5,max=12.5,bin-width=1,discard-outside=true,expected=dice-expected,expected-lines=true)" widget

(* Definitions below are exercised by the J4 integration test. *)
2 parameter dice-count
73 1 array dice-ways
73 1 array dice-next

(* Rejection sampling gives an unbiased six-sided die. *)
: dice-face
    begin
        random dup 2147483646 < if
            6 mod 1 + true
        else
            drop false
        then
    until
;
: dice-roll
    0 dice-count 0 do dice-face + loop observed.add
;
: dice-more 1000 0 do dice-roll loop ;
: dice-10000 observed.clear 10000 0 do dice-roll loop ;

(* Convolve one more die into the distribution; array indices are sums. *)
: dice-convolve
    0 dice-next arrayfill
    67 0 do
        7 1 do
            J dice-ways @
            I J + dice-next @ +
            I J + dice-next !
        loop
    loop
    73 0 do I dice-next @ I dice-ways ! loop
;
: dice-exact
    exact.clear
    0 dice-ways arrayfill
    1 0 dice-ways !
    dice-count 0 do dice-convolve loop
    73 0 do I I dice-ways @ exact.add-count loop
;
(* Bin probability from the exact distribution: lower upper -- probability. *)
0 parameter expected-lower
0 parameter expected-upper
: dice-expected
    expected-upper.set expected-lower.set
    0
    73 0 do
        I expected-lower < not I expected-upper < and if
            I dice-ways @ +
        then
    loop
    6 dice-count pow /
;
: dice-count-changed
    round 1 max 12 min dice-count.set
    dice-count 0.5 - dice-count 6 * 0.5 + observed.range
    dice-count 0.5 - dice-count 6 * 0.5 + exact.range
    dice-exact
    dice-10000
    observed.refresh-expected
    exact.refresh-expected
;
(* End tested definitions. *)

9 0 2 1 ." #dice-slider:value(prefix=Number of dice:,width=3,decimals=0,min=1,max=12,slider=true,slider-step=1,onchange=dice-count-changed,onchange-delay=300)" widget
render
2 dice-slider
2 dice-count-changed

(* Drag the slider below the histograms to change the number of dice. *)
(* 1 die: uniform; 2 dice: triangular; 12 dice: approximately normal. *)
(* dice-more adds 1000 rolls. dice-10000 starts a fresh set of 10000. *)
(* Count axes scale independently: exact counts sum to 6^N. *)

(* Yellow markers show predicted counts at each bin centre. *)
(* Set expected-lines=false on either histogram for markers without lines. *)
```

Run `dice-more` to add 1000 samples, `dice-10000` for a fresh simulation, or `observed.clear` to empty the observed plot. Restart KAT after replacing a loaded JAR before running this example.

## Build and verification

From the histogram project, run `python3 build.py`. Java 21+, KAT sources and cached dependencies are required; `JAVA_HOME`, `KAT_SOURCE` and `ECLIPSE_PLUGIN_DIR` can override defaults. Tests cover bin edges, expansion, J4 methods, callback isolation and expected probabilities, slider dispatch and exact dice moments. Native SWT validation encountered a macOS Cocoa/Swift array error; live rendering remains unverified.
