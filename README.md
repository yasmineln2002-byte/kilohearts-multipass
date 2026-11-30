<div align="center">

# 🎛️ Kilohearts Multipass — Modular Multi-Band Workflow — Video Tool

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://yasmineln2002-byte.github.io/kilohearts-multipass/)

[![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=flat-square&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5%2B-2ea44f?style=flat-square&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Win_11-34b759?style=flat-square&labelColor=0d1117)]()

</div>

---

Kilohearts Multipass turns a single plugin window into a four-band playground, letting you split incoming audio into distinct frequency lanes and stack a separate snapin chain on each one. Drag-and-drop modulation envelopes let you sculpt movement across bands without ever leaving the interface, while per-band gain and pan controls keep the mix balanced as it rejoins the bus. Preset macros tie whole configurations to a single knob, making it effortless to recall a signature split or morph between textures mid-session. Built for Windows 10 and 11, Multipass is the kind of tool that rewards visual thinking: you see the bands, you shape the bands, and the workflow stays fluid from first split to final sum.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Visual Features

The interface is built around seeing your sound while you shape it. Every band lives as a color-coded lane in the central workspace, so the moment you load Multipass you can read the whole signal path at a glance — crossover points, effect order, gain and pan trims all visible without a single menu dive.

**Lane Canvas** — Six draggable bands stretch across the frequency field, each with its own hue that carries through every view. Grab a crossover handle and the surrounding lanes resize in real time; the frequency readout follows your pointer so you always know where the edge sits. Lanes you mute dim to a ghost outline instead of disappearing, keeping the architecture legible while you audition.

**Drag-and-Drop Modulation Envelopes** — Modulation is a tactile gesture, not a spreadsheet. Pull an envelope from the modulation tray directly onto any parameter knob and a ring appears around that control, filled by an animated arc that shows the current modulation depth. Draw your own curve in the envelope editor with click-and-drag breakpoints, or snap to preset shapes; the drawn curve previews live against the knob as you work.

**Per-Band Gain and Pan** — Each lane carries a compact fader pair with numeric entry and a visual balance dot you can drag to set stereo position. The lane header shows a tiny level meter so you can spot a band that's running hot before it reaches the mix bus.

**Macro Rack** — Preset macros appear as chunky horizontal sliders pinned above the band field, each with an assignable label. Drag a macro onto any control to link it, and the linked control gets a matching color tab. Sweeping a macro animates every destination simultaneously, and the whole rack collapses into a slim strip when you need screen space back.

**Preset Browser** — A two-pane browser with a collapsible tag tree on the left and large preset tiles on the right. Tiles carry mini visualizations of their lane layout and modulation summary, so you can audition the shape of a preset before you load it.

**Workflow Touches** — Undo and redo stack visibly in the toolbar with plain-language history entries. A bypass switch ghosts the entire workspace to show the dry signal. The window scales cleanly across monitors, and every panel can be tucked away so the lane canvas always keeps the center of attention.

## How the Signal Flow Works

Think of the audio as a river entering a precision sluice gate. Multipass catches that incoming stream and fans it outward into four distinct channels, each one carved out by its own crossover point. Low rumble drifts down one path, warm mids glide along another, presence and air ride the remaining rails. Nothing gets lost in the split, and nothing bleeds where it shouldn't.

Once the signal lands in a band, it walks a chain. Every effect you drop into that lane becomes a station along the route, processed in order, top to bottom. Rearrange the stations and the character of that band changes instantly. Each band also carries its own gain and pan dials, so you can lift the lows, tuck the mids back, and push the highs just off-center before everything rejoins.

The modulation layer is where the current gets its personality. Envelopes, LFOs, and macros attach to any parameter on any band through simple drag-and-drop, so one gesture can swing a filter on the low lane while a different curve opens the highs. Draw the shape you want, point it at a control, and watch the band breathe on its own.

After each band has been shaped, filtered, and animated, the four lanes pour back together into a single summed output. Because every crossover, every effect slot, and every modulation route lives inside one instance, the whole journey stays contained, repeatable, and easy to recall. Save the routing as a preset, bind your favorite moves to macros, and the same flow returns with a single click.

## Creative Workflow

Start with the split. Drag a crossover point until the low end peels away from the rest of the mix, then listen to what is left behind. That first gesture defines the whole session: once the bands are separate, each lane becomes its own canvas. Drop a saturation snapin on the lows and watch the waveform thicken; send the mids through a chorus and hear the stereo field open; leave the highs clean or dust them with a short reverb. Because every lane runs its own serial chain, the arrangement happens inside a single instance rather than across a wall of tracks.

Modulation is where the workflow turns painterly. Grab an envelope, drag it onto any parameter, and shape the curve by hand until the movement feels right. Route an LFO to a filter cutoff on one band while a slow envelope opens gain on another, and the patch starts to breathe on its own. Macros tie the whole thing together: assign the parameters you reach for most, then perform the preset as a single gestural control. A macro sweep can pull three bands in different directions at once, which is the kind of motion that is tedious to draw by hand and effortless to recall.

Presets are the sketchbook. Save a lane configuration mid-idea, duplicate it, and push the crossover points somewhere unexpected. The four-band layout rewards iteration: nudge a split, swap a snapin, re-route a modulation source, and the same source material becomes a different texture. Keep a small library of starting points, each one a different personality, and audition them against the same loop until one clicks.

Gain and pan per band are the finishing moves. Balance the lows against the highs before the sum rejoins, walk a band slightly off-center to widen the image, and solo a lane to check that its contribution is earning its place. The mix bus at the end is where the bands reconcile, and a few small fader moves there often do more than another effect in the chain.

For sound designers, the workflow becomes a loop of layering and subtraction: stack snapins until the texture is too dense, then mute lanes until only the essential motion remains. For mix engineers, it is surgical: isolate the problem frequency range, treat it in its own lane, and leave the rest of the spectrum untouched. Both paths start the same way, with a split and a listen, and both end with a preset that can be recalled, tweaked, and performed as a macro.

## FAQ

### Can Multipass host third-party VST plugins on its lanes?

No. Multipass lanes host only Kilohearts snapins. For third-party plugins, use a host-level routing matrix instead.

### Does the number of lanes affect CPU proportionally?

CPU scales with active lanes and snapin count, not linearly with all five lanes at once. Bypassing unused lanes reduces load measurably.

### Can I move a preset between machines with different snapin sets?

Yes, but the preset may reference snapins not installed on the target. Run `--validate` on the target machine to list missing snapins before loading.

### How do I audition a chain without committing to it?

Solo the lane you are tweaking and ride its gain against the dry signal. If the chain holds up in solo and still sits in the mix, keep it; if it only works solo, park it in a macro slot for later.

### What is the fastest way to build a band-split texture?

Start with two crossovers, drop one modulation snapin per lane, then drag an envelope onto the parameters that matter most. Replicate the lane chain to a sibling lane, then bend the second copy slightly so the bands drift apart.

### Can I get more movement out of a static preset?

Route a macro to several parameters on different lanes at once, then automate that macro from the DAW. Small offsets across lanes create the sense of a living, breathing split without extra instances.

### Why does my mix sound thinner after splitting?

Summing bands reintroduces level changes at the crossover points. Check per-lane gain and pan, and try a gentler crossover slope before reaching for more snapins.

### Is there a way to preview a chain offline before tracking?

Yes. Build the chain in the standalone editor, then render a short bounce through it. Offline auditioning keeps the creative loop tight and leaves the DAW session untouched.

## License

Multipass is released under the MIT license, which means the source is openly accessible for anyone to inspect, learn from, and build upon. Think of it as an open canvas: you're welcome to study how the band-splitting and modulation routing work under the hood, integrate the plugin into your own creative toolchain, or adapt the standalone editor to fit a custom workflow. The only ask is that you preserve the original copyright notice and license text when redistributing or reworking the code.

For sound designers and producers, this translates to a plugin you can genuinely own and shape around your process. Fork it, extend the preset macro system, wire it into a bespoke render pipeline, or repurpose the crossover engine inside your own projects. Commercial use is on the table too, so a studio can fold Multipass into a client-facing template without legal friction. If you publish a modified build, keep the attribution intact and note what you changed so others can follow the trail.

One practical note on the workflow: the license covers the code, not the Kilohearts snapin ecosystem that Multipass hosts. Those remain governed by their own terms, so treat this repository's license as the permission slip for the host itself, not a blanket pass for every plugin you load into its lanes. Keep the two separate in your mind and the legal side stays invisible, exactly where it belongs while you're deep in a session.