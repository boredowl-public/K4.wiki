# POINTCLOUD: 3D point-cloud widget

[← Dashboard plug-ins](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins) | [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets)

`POINTCLOUD` displays XYZ samples on an SWT Canvas. Rotate the cloud with the mouse, zoom with the wheel and use the coloured axes to judge orientation. It uses Java projection rather than GPU rendering.

Register **POINTCLOUD** with the absolute path to `installable-jars/pointcloud/dist/pointcloud-widget.jar` in the `au.com.boredowl.kate` development checkout. See the [installation guide](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins#install-and-use-a-widget).

## Properties

| Property | Default | Meaning |
| --- | --- | --- |
| `points` | `10000` | Maximum retained points, 1–100000; oldest points are evicted. |
| `pointsize` | `3` | Point diameter in pixels, 1–16. |

## Input and commands

```forth
1 1 ." Point cloud" dashboard
0 0 ." cloud:pointcloud(points=10000,pointsize=3)" widget
render
1 2 3 cloud.add
-2 1 0 cloud.add
4 5 6 3 tuple cloud
```

| Command | Stack effect | Meaning |
| --- | --- | --- |
| `cloud` | `( xyz-tuple -- )` | Append a tuple containing exactly three numeric coordinates. |
| `cloud.add` | `( x y z -- )` | Append one point; Z is on top of the stack. |
| `cloud.clear` | `( -- )` | Remove all points, preserving camera rotation and zoom. |

Coordinates must be finite, with absolute magnitude no greater than `1e100`.

## Mouse controls and rendering

- **Left drag:** rotate around the world origin.
- **Mouse wheel:** zoom, between 0.05× and 20×.
- **Left double-click:** restore the starting rotation and zoom.

Positive axes are **red X**, **green Y** and **cyan Z**. White points use an orthographic projection with equal XYZ scale. The display fits the greatest distance from the origin: adding or removing an outer point can change the scale, while rotation alone does not. Points are painted back-to-front; reference axes are drawn behind the cloud rather than depth-tested.

This first version has no pan, point picking or GPU renderer. Points survive dashboard re-rendering and can be submitted before the first render; they are not persisted across KAT restarts. Data-driven redraws are coalesced to approximately 30 Hz.

## Torus and helix example

Run the following in KAT. `pc-helix` replaces the torus with a helix; `pc-torus` restores it.

```forth
1 1 ." Point cloud shapes" dashboard
(* Provision POINTCLOUD from pointcloud/dist/pointcloud-widget.jar first. *)
." Point cloud example" dashboard
0 0 ." cloud:pointcloud(points=10000,pointsize=3)" widget
render

(* Definitions below also run in the headless J4 integration test. *)
(* A torus: major radius 60, tube radius 20; 72 x 36 = 2592 points. *)
: pc-torus
    cloud.clear
    72 0 do
        36 0 do
            I 6.283185307179586 * 36 / cos 20 * 60 +
            J 6.283185307179586 * 72 / cos *
            I 6.283185307179586 * 36 / cos 20 * 60 +
            J 6.283185307179586 * 72 / sin *
            I 6.283185307179586 * 36 / sin 20 *
            cloud.add
        loop
    loop
;

(* Four-turn helix, radius 60, height 120; 720 points. *)
: pc-helix
    cloud.clear
    720 0 do
        I 6.283185307179586 * 180 / cos 60 *
        I 6.283185307179586 * 180 / sin 60 *
        I 120 * 719 / 60 -
        cloud.add
    loop
;

pc-torus
(* Run pc-helix to switch shape, pc-torus to restore, or cloud.clear to empty. *)
(* Left-drag rotates; wheel zooms; double-click resets the camera. *)
```

The torus has 2592 points; the helix has 720. Run `cloud.clear` to empty the display.

## Build and verification

From the pointcloud project, run `python3 build.py`. Java 21+, the KAT sources and cached dependencies are required; `JAVA_HOME`, `KAT_SOURCE` and `ECLIPSE_PLUGIN_DIR` can override defaults. The build checks JAR loading, J4 commands, geometry and concurrent ingestion. Native interaction remains unverified.
