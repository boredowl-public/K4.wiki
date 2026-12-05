# J4 dashboard plug-ins

[← J4 Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets)

KAT can load additional dashboard widget types from separate Java JAR files. Once registered, a plug-in is used with the same `widget` and `twidget` words, placement rules and J4 data flow as a built-in widget. Installing a new widget does not require adding it to KAT's built-in widget catalogue or rebuilding KAT, provided the installed KAT version supports the plug-in API used by the JAR.

## Available plug-ins

| Registered type | Guide | Purpose | JAR within its project |
| --- | --- | --- | --- |
| `2DPOLAR` | [Polar plots and RADAR](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plugin-2DPOLAR) | Polar traces, sweep beams, persistence and fade controls | `dist/2dpolar.jar` |
| `POINTCLOUD` | [3D point clouds](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plugin-POINTCLOUD) | XYZ points with mouse rotation, zoom and axes | `dist/pointcloud-widget.jar` |
| `HISTOGRAM` | [Histograms and expected distributions](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plugin-HISTOGRAM) | Frequency bins, range expansion and predicted-value markers | `dist/histogram-widget.jar` |

The standalone development projects are `installable-jars/2dpolar/`, `installable-jars/pointcloud/` and `installable-jars/histogram/` under `au.com.boredowl.kate`. These paths identify development projects, not downloadable wiki attachments. Obtain or build the JAR before registering it.

## Install and use a widget

1. Use a KAT build supporting **Local dashboard widgets** and the APIs required by the plug-in. These three plug-ins require the per-trace method hook; the slider examples also require isolated widget callback stacks.
2. Keep the JAR at a stable local path.
3. Open **About KAT → Local dashboard widgets…**.
4. Add the registered type name and the **absolute path** to its JAR, then save with **OK** in that dialog.
5. Create a dashboard and use the registered type in a widget description.

```forth
1 1 ." Point cloud" dashboard
0 0 ." cloud:pointcloud(points=10000,pointsize=3)" widget
render
1 2 3 cloud.add
```

Registered type names are case-insensitive; built-in names are reserved. Property names follow each widget's own documented spelling. Paths can contain spaces but must be absolute: `~` and environment variables are not expanded.

A newly registered type is available to subsequent widget creation without restarting. Configuration is stored in the **selected KAT database**, in OptionsStore's `widget.jars` setting. It does not automatically apply to every database. Saving a registration does not execute JAR code; a missing JAR is reported when its widget is first requested.

## Placement and J4 commands

A widget normally occupies one cell. Prefix its name with `#` to supply horizontal and vertical spans:

```forth
10 2 ." Measurements" dashboard
0 0 1 9 ." #observed:histogram(min=1.5,max=12.5,bin-width=1)" widget
0 1 1 9 ." #reference:histogram(min=1.5,max=12.5,bin-width=1)" widget
render
7 observed
8 observed.add
```

Coordinates are zero-based; the two histograms above occupy rows 0–8, leaving row 9 for controls. Named tabs use the ordinary `tabs` and `twidget` mechanism described in [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets).

Each plug-in documents its input format and commands. Single-trace widgets can expose dotted methods such as `cloud.add`, `cloud.clear` and `observed.refresh-expected`. Multi-trace words use `~`, for example `radar~returns` and `radar~beam.fade`. Auxiliary commands are separate words: the polar widget uses `0 radar-clear` to clear all traces. These naming forms are intentionally different; use the commands documented for that widget.

## Updating or removing a plug-in

**Restart KAT after replacing an already loaded JAR.** KAT retains loaded classes for existing instances and detects changed JAR contents; it does not support live class replacement, unloading or state migration. Removing a registration prevents new instances but leaves existing widget instances alive.

The JAR is used at its configured location. KAT does not copy it into the application, download updates or distribute it to other machines. Only load trusted JARs: plug-in code executes inside KAT.

## Java implementation contract

Build with Java 21 or later against the compatible KAT, J4 and SWT dependencies. Each JAR declares one public implementation class in `META-INF/MANIFEST.MF`:

```text
Manifest-Version: 1.0
KAT-Widget-Class: example.ExampleWidget

```

The class extends `WidgetInstance` and has a public constructor accepting the instance name as a single `String`.

| Entry point | Responsibility |
| --- | --- |
| Constructor | Register supported property validators and initialise non-UI state; do not create SWT controls here. |
| `fill(Composite)` | Create SWT controls inside the supplied dashboard container. |
| `setJ4Object(J4Word, J4Object)` | Accept data sent to the widget's J4 word. |
| `getAuxWordDefs()` | Return auxiliary words, exposed as `instance-command`; return an empty array if unused. |
| `getTraceWordDefs(int)` | Optionally return dotted methods for each trace; identifiers omit the leading dot. |

Keep SWT operations on the UI thread, dispose owned resources and timers with their controls, and allow dashboard re-rendering. Widget action callbacks use separate J4 execution stacks while sharing the originating vocabulary and project services; consume their input values.

This is a plain Java class loader, **not an OSGi bundle installer**. It does not resolve OSGi imports or manage third-party dependencies. Do not package copies of KAT, J4 or SWT in the plug-in JAR. Package private helper dependencies as required. There is no separately versioned, stable widget API yet; incompatible KAT API changes may require a plug-in rebuild.

## Validation status

The three projects include headless tests for their models and J4 integration. Headless tests do not establish native appearance or mouse interaction. Native SWT checks for the polar and histogram plug-ins encountered a macOS Cocoa/Swift array error; live visual verification remains outstanding.
