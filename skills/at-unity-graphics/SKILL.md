---
name: at-unity-graphics
description: Use when making a Unity scene look realistic (interiors, archviz, outdoor terrain, game levels) or when it looks flat, fake, too dark, blotchy or runs slowly. Covers project setup, URP/HDRP/built-in, modeling for games (LODs, lightmap UVs, high-to-low baking), PBR materials, trim sheets, channel packing, baked or mixed lighting, light and reflection probes, screen-space reflections, volumetrics, decals, terrain and vegetation, and post-processing.
version: 1.0.0
author: Team
status: published
---

# Realistic Graphics in Unity

Sources: five tutorials, all from independent educators, none from Unity
staff: Isto Inc.'s beginner's guide (fBQvL5YR3eg), SpeedTutor's ArchVizPRO
Vol.10 breakdown in Unity 6 URP (i6m0RVHyaWQ), Seta's HDRP terrain
(g1e-fftV1gE), Sketch's photorealism tips (Rfn9zM8Dfog, 2019, built-in
pipeline) and TheChunkierBean's one-minute setup (-Q076-nxRLs, 2021,
built-in). Several promote assets or add-ons. Lines marked *(standard)* are
common Unity practice the videos don't state.

## The principles

1. **Realism is mostly light.** Materials make surfaces believable, but
   indirect light (bounces, soft shadows, light from the sky) separates a
   real-looking scene from a game-looking one. Fix lighting before anything
   else.
2. **Every technique trades quality for frame time and memory.** An offline
   render takes seconds per frame; a game has about 16 ms. LODs, trim sheets,
   channel packing, baking and probes exist to fake expensive effects
   cheaply.
3. **Precompute what doesn't move.** Bake light and reflections for static
   things, sample probes for moving ones, and pay real-time cost only where
   something changes.
4. **Fake detail in textures, not geometry.** A normal map on a 12-triangle
   cube reads like a 12,000-triangle brick wall.
5. **Break up perfection.** Real places have dirt, wear, height variation,
   mixed plants and uneven light. Decals, varied terrain and vegetation, and
   local light pools add that.
6. **Imitate a camera and an eye.** Filmic tone mapping, exposure that
   adapts, light bloom and lens effects read as "real" because people know
   photos. Use them lightly.
7. **Start from reference.** Gather photos for layout, form and where light
   comes from before you build.

## Mechanisms that add realism

| Mechanism | What it fakes | Cost |
|---|---|---|
| Linear colour space | Physically correct light blending | None |
| PBR materials (base colour, normal, smoothness/metallic or specular, occlusion, height) | How surfaces respond to any light | Texture memory |
| Normal and height maps | Bumps, grooves and depth | Very low |
| Ambient occlusion (map and post effect) | Contact shadows in cracks and corners | Low |
| Baked lightmaps (several bounces) | Indirect light and soft shadows on static objects | Bake time, lightmap memory |
| Light probes | Bounced light on moving objects | Low |
| Reflection probes | Reflections and reflected light colour | Low baked, high real-time |
| Screen-space reflections | Reflections that follow the camera | High; even the lowest preset helps |
| HDRI sky as environment | Ambient light and sky colour | Low |
| Baked area lights under shelves, fixtures, windows | Soft local light pools | Free at runtime |
| Volumetric light and fog | Light shafts, atmosphere at sunrise and sunset | Medium to high |
| Decals | Stains, dirt, puddles, bullet holes | Low |
| Terrain height variation, distant mountains, layered vegetation | Natural scale and variety | Draw calls; use LODs and culling |
| ACES tone mapping, exposure, eye adaptation | A film or eye's response to light | Low |
| Bloom, vignette, film grain, lens distortion, chromatic aberration | A real lens | Low; easy to overdo |
| Ray and path tracing | All of the above, physically | Very high; preview-quality in Unity |

## Setup first

- **Linear colour space:** Edit > Project Settings > Player > Other Settings
  > Color Space.
- **Pick the pipeline.** URP runs everywhere, mobile included, and reaches
  archviz quality. HDRP targets modern PCs and consoles and adds built-in
  volumetrics and stronger bloom and contrast. Built-in is legacy; a custom
  pipeline needs rendering engineers. Skill matters more than the choice.
- **Built-in only:** set the camera's Rendering Path to **Deferred** (needed
  for screen-space reflections), and install **Post Processing** (stack v2)
  from the Package Manager. URP and HDRP have post-processing built in as
  Volumes *(standard)*.
- For a learning reference, Unity's **Spotlight Tunnel** sample exists for
  both URP and HDRP.

## Modeling for real-time

- Give each asset a polygon count suited to how close the camera gets.
- **LODs** for anything repeated or seen far away; Unity swaps them by
  distance. Plugins can generate them.
- **Bake high to low:** sculpt or model a high-resolution version, then bake
  its detail into normal, occlusion and height maps for the low-poly model.
  This beats generating maps from a photo.
- **Lightmap UVs** in UV channel 2: no overlapping islands, with padding, or
  light bleeds and pixelates. Try *Generate Lightmap UVs* in the model's
  import settings; author them by hand if that shows artefacts.
- Blender is the place to start; many studios use Maya.

## Materials

- Use a **PBR workflow** so assets work in any lighting. Sources: the Asset
  Store (works out of the box, mostly paid), ambientCG (free; shows what
  each map does), Substance Painter for authoring, **Materialize** (free) to
  generate the other maps from an albedo, or scanning.
- An albedo alone looks flat. Use normal, occlusion and height, plus
  smoothness/metallic or specular.
- **Map names differ.** Albedo = base colour = diffuse = base map. Unity
  uses *smoothness*, most libraries *roughness*: smoothness = 1 − roughness
  *(standard)*. Use DirectX-style normals in Unity and OpenGL in Blender; a
  "two normals" download gives both *(standard)*.
- Blender's **Node Wrangler** (Ctrl+Shift+T) wires a texture set into a
  material. Exporting maps to Unity by hand is slow; a bake add-on (the
  source uses Simple Bake) does it and packs channels.
- **Share materials.** A 4K texture set per object reaches gigabytes.
- **Trim sheets:** one texture holding strips of trims, bricks, frames and
  ornaments; each model's UVs pick the part it needs. One 2K material can
  dress a whole modular interior.
- **Channel packing:** greyscale maps each need one channel, so pack up to
  four into R, G, B and A. HDRP's mask map is R metallic, G occlusion,
  B detail mask, A smoothness *(standard)*; URP Lit keeps smoothness in the
  metallic map's alpha *(standard)*.

## Lighting

| Mode | Use for | Trade-off |
|---|---|---|
| Real-time | Prototypes, fully dynamic scenes | Direct light only: flat |
| Baked | Static scenes | Best quality per frame; moving objects leave stale shadows |
| Mixed (baked + probes) | Most games and archviz | Static baked; moving objects lit from probes and still cast real-time shadows |
| Real-time GI | Moving lights, day-night | No lightmaps, all probes; costs more |
| Ray / path tracing | High-end or offline | Easiest setup, highest cost, noisy in Unity |

- Mark everything that never moves **Static** (Contribute GI). Leave moving
  objects dynamic.
- Keep most lights **baked**. Use **mixed** for lights that must shadow
  moving objects; its intensity sets how strong those shadows are. Each
  real-time light adds a full set of calculations.
- Set the environment to an **HDRI sky** so the bake picks up its light.
- Use **area lights** (baked) under shelves and fixtures and in windows for
  soft local light.
- Press **Generate Lighting**. Use the Progressive GPU lightmapper with high
  samples and bounces.
- **Per-object detail:** Mesh Renderer > Lightmapping > *Scale in Lightmap*.
  Raise it for detailed areas (the example uses 5); keep big plain walls at
  1. Check in the Baked Lightmap debug view.
- **Memory:** the example scene's lightmaps are about 1.3 GB. If video memory
  is tight, lower *Lightmap Resolution*, *Max Lightmap Size* and the
  anti-aliasing samples in the Lighting window.

### Probes
- **Light probes** store bounced light in empty space; a moving object takes
  light from the nearest ones. Place them where light or colour visibly
  changes, not on a uniform grid. Edit them with *Edit Light Probes*, *Add
  Probe* or Ctrl+C / Ctrl+V. In Unity 6, Adaptive Probe Volumes fill a space
  without hand placement; legacy probe groups still work.
- **Reflection probes** capture a 360° view and project it onto nearby
  objects. Put one in almost every room or section, and turn on **box
  projection** indoors. Fit the bounds to the space with *Edit Bounds*.
  - **Baked:** almost free, for static scenes.
  - **Real-time:** for moving objects or lights. *Every Frame* is
    expensive; prefer *Via Scripting* and refresh on a timer.
  - *Importance* picks between overlapping probes; leave *Intensity* at 1.
  - Keep the resolution low unless a mirror or puddle needs crisp
    reflections.
- **Screen-space reflections** follow the camera, so they fix the mismatches
  a fixed probe gives. They need deferred rendering in built-in and cost a
  lot; even the lowest preset helps.

### Volumetrics
Light shafts and atmospheric fog add depth and draw the eye, especially at
sunrise and sunset. HDRP has them built in; built-in needs an asset such as
Aura. Keep them subtle.

## Set dressing

- **Decals:** URP and HDRP decal projectors put dirt, debris and stains on
  any surface without flicker. Without a decal system, a quad with a
  transparent texture (material in Fade mode, collider removed, Cast Shadows
  off) works on flat surfaces only and can z-fight.
- Place foliage and props deliberately, not evenly everywhere.

## Terrain and vegetation

1. **Shape** with stamps (the source uses the free *Stamp It!*): set the
   stamp to add to the current height, and vary the brush size and stamps.
   Add small height variations first, then the big mountains. Variation
   looks organic and lets frustum culling hide more.
2. **Backdrop:** surround the playable terrain with separate, low-detail
   terrains holding distant peaks. Sculpt them yourself so the style and
   colour match.
3. **Texture** procedurally (the source uses the free *Procedural Terrain
   Painter*): raise the splatmap resolution, stack layers (higher ones
   cover lower ones), and drive each with modifiers, such as height (max
   height and falloff) for grass and slope for rock. Then fix spots like a
   riverbed by hand.
4. **Water** if needed (HDRP: Water Surface > River); set its flow with the
   wind orientation.
5. **Trees:** a forest needs layers of different heights: canopy, smaller
   trees and undergrowth. *Mass Place Trees* with a height range and a count
   (the example uses 5,000), Ctrl-paint to clear water and paths, then place
   key trees by hand.
6. **Grass and details:** install **Terrain Tools** from the Package
   Manager, then **Spray Details** with a few grass models mixed by target
   density and a **layer brush-mask filter** so grass grows only on the
   grass layer. Set grass Healthy and Dry colours to white or near white. If
   the wind tint flickers, set Terrain Settings > Wind Settings for Grass >
   *Grass Tint* to grey.
7. **Light and post:** a post-processing volume, then a reflection probe.

## Post-processing

Start every project from this base and adjust:

- **Built-in (stack v2):** create a layer, add *Post-process Layer* to the
  camera on that layer with an anti-aliasing method, and add a global *Post-
  process Volume* on the same layer. **URP/HDRP:** a global Volume
  *(standard)*.
- **Tone mapping: ACES** for filmic colour. It darkens the image, so raise
  **post-exposure** (about 1) or the main light.
- **Ambient occlusion** (Amplify Occlusion is a free alternative in
  built-in).
- **Bloom**, lightly.
- **Eye adaptation / auto exposure:** widen the filtering to the full range,
  set min and max EV to the extremes, then set exposure compensation (about
  0.5 for daytime). Stepping from dark into bright then over-exposes and
  settles, as eyes do.
- Optional: vignette, film grain, lens distortion, chromatic aberration.
- **Local volumes** for rooms with different exposure; they blend as the
  camera enters.

## Fixes

| Symptom | Fix, in order |
|---|---|
| Looks flat, "gamey" | Linear colour space → HDRI sky → mark statics and bake with bounces → light and reflection probes → ACES, exposure and AO |
| Light leaks, seams, pixelated lightmaps | Clean lightmap UVs in channel 2; raise Scale in Lightmap for that object |
| Moving object looks unlit | Light probes around where it goes |
| Moving object casts no shadow | Make the key light mixed or real-time |
| Moving object leaves a baked shadow | Mark it dynamic, not Static |
| Reflections float or show the wrong room | More reflection probes with box projection and fitted bounds; add SSR |
| Decals flicker | Decal projector instead of a quad |
| Too dark after ACES or baking | Raise post-exposure or the light; check the sky intensity |
| Out of video memory, long bakes | Lower lightmap resolution, max size and AA samples; share materials; pack channels |
| Frame rate drops | LODs, fewer real-time lights and probes, bake more, lower SSR preset |
| Terrain looks uniform or small | Height variation, distant mountains, slope and height texture layers, varied tree heights, mixed grass |
| Grass colour pulses | Grass Tint to grey |

## Not covered

Shader Graph, HDRP volumetric and sky settings in depth, the mixed lighting
sub-modes, composition and profiling. The sources skip them; say so rather
than improvise.

## Scripting it

```csharp
using UnityEditor;
using UnityEngine;
// Editor: mark static and bake
GameObjectUtility.SetStaticEditorFlags(go,
    StaticEditorFlags.ContributeGI | StaticEditorFlags.ReflectionProbeStatic);
go.GetComponent<MeshRenderer>().scaleInLightmap = 5f;
Lightmapping.BakeAsync();

// Runtime: refresh a Via Scripting reflection probe every few seconds
InvokeRepeating(nameof(Refresh), 0f, 2f);
void Refresh() => probe.RenderProbe();
```

Script the repetitive setup (static flags, lightmap scales, probes, bake).
Leave art choices such as trims, decals and plant placement to the user.
