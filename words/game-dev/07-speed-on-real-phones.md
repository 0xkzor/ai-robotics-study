# Game words: Speed on real phones

Words from the game development lists that spread after xQc’s streams. Explanations written fresh in easy English.

- Frame pacing: every picture takes the same time.
- Percentile frame times: look at the worst one percent, not the average.
- Hitch: one sudden long picture.
- CPU bound or GPU bound: which chip is the slow one.
- Fill rate: how many dots it can paint.
- Draw call: one order to draw something.
- State change: switching materials costs time.
- Instancing: draw one thing a thousand times cheaply.
- Batching: join small things into one order.
- GPU driven rendering: the graphics chip decides what to draw.
- Indirect draw: the chip fills its own orders.
- Level of detail: simpler models far away.
- Mesh simplification: fewer triangles.
- Hierarchical level of detail: far groups become one simple thing.
- Impostor: a flat picture that looks like the 3D thing.
- Billboard: a flat picture that always faces you.
- Culling: don’t draw what can’t be seen.
- Hierarchical Z buffer: a quick test for hidden things.
- Streaming: load as you go.
- Texture streaming: sharp pictures only near you.
- Asset compression: smaller files.
- Shader precompilation: prepare effects before play so it doesn’t stutter.
- Shader permutations: too many versions of one effect.
- Register pressure: an effect needs more fast memory than there is.
- Async compute: extra work beside drawing.
- Time slicing: split a job over many frames.
- Job system: split work over all cores.
- Data oriented design: arrange data the way the chip likes.
- Memory pool: reuse memory and don’t ask again.
- Dynamic resolution: fewer dots when it’s busy.
- Variable rate shading: less detail where the eye doesn’t look.
- Profiling: measure before you fix.
- Overdraw: painting the same dot many times.
- Thermal throttling: a hot phone slows down.
- Render graph: a plan of all drawing steps.
