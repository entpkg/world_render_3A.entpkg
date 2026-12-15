# `world_render_3A.entpkg` (`world_render_3A@1`)

Unified Flagship **3A Photoreal Rendering Package** for Entelechy.
One single package import (`use "world_render_3A.entpkg";`) delivers the complete UE5 / BlackSpace-class photoreal pipeline — composing `rt_cinema.entpkg` (TAA / SSGI / SSSSS / RCAS) and `froxel_fog.entpkg` (3D Frustum Froxel Fog) under one cohesive interface while leaving those base packages untouched for stylized or lightweight scenes.

## Core Modules (`kernels/`)

| Module | Contracts, Functions & Kernels | Role |
| --- | --- | --- |
| `sky.ent` | `WrSkyClock`, `WrSkyState`, `WrPointLight`, `wr_eval_sky`, `wr_eval_clear_sky`, `wr_weather_front`, `wr_cloud_density`, `wr_sample_cloud_beam`, `world_render_3a.clouds@1`, `world_render_3a.cloud_columns@1` | 24h alpine solar/lunar ephemeris, Rayleigh/Mie clear sky, pinpoint stars, fast quarter-res 3D billowing cumulus clouds (~0.45 ms, zero 3D voxel RAM) & 128×128 cloud shadow columns. (Optional plug-in upgrade to heavy planetary clouds via `nimbus_clouds.entpkg`.) |
| `pbr.ent` | `wr_fresnel`, `wr_d_ggx`, `wr_g_smith`, `wr_world_direct`, `wr_direct_light`, `wr_env_ibl`, `wr_point_light`, `wr_foliage_shade`, `wr_grass_shade`, `wr_hair_kk_lobe`, `wr_hair_shade` | Unified energy-conserving linear PBR core: terrain/wet rock, skin wrap-SSS, velvet sheen, pinpoint cornea/wet clearcoat, dual-scatter canopy foliage, meadow grass, silky Marschner/Kajiya-Kay hair, and soft-sphere-occluded point lights. |
| `shadows.ent` | `WrShadowView`, `wr_safe_dist`, `wr_sun_disk_dir`, `wr_make_ortho_view`, `wr_make_hero_view`, `wr_hero_shadow_pcf`, `wr_shadow_map_beam`, `world_render_3a.rt_mesh_desc@1`, `world_render_3a.hero_shadow_project@1`, `world_render_3a.shadow_project@1` | Far-plane-safe depth reconstruction, zero-stall CPU/JIT RT descriptors, texel-snapped ortho cascade views, 8-tap rotated Vogel PCF hero shadows, and 4-tap alpha-cutout cascades. |
| `rt_probe.ent` | `wr_sample_local_bounce`, `world_render_3a.probe_rays@1`, `world_render_3a.probe_integrate@1` | 48-ray hardware RT global ground bounce probe (~0.14 ms reusing a cached static world BLAS) + local floor bounce lookup. |
| `water.ent` | `wr_snell_dir`, `wr_water_wave_grad`, `wr_water_caustic`, `wr_water_ssr`, `wr_trace_submerged_actor`, `wr_shade_water` | Physical river/lake optics: domain-warped capillary + concentric wading ripples, exact 3D Snell refraction (`n = 1.333`), 14-step submerged actor ray-marching over negative `hero_hdr.w`, animated caustics, glacial Beer-Lambert extinction, and hybrid Planar Mirror + 16-step near-waterline SSR. |
| `post.ent` | `WrFocus`, `wr_signed_coc_px`, `wr_tonemap_blackspace`, `world_render_3a.dof_blur@1`, `world_render_3a.filmic_grade@1`, `world_render_3a.cinema_finish_sr@1` | 36-tap foreground-safe golden-angle Bokeh DOF, BlackSpace/Crimson-Desert luma-preserving filmic grade with scotopic nocturnal Purkinje shift, RCAS, bloom, vignette, sRGB output, and single-pass fused `f16 -> unorm8` TSR cinema finish (`super_res.entpkg`-ready). |

## Unified Subgraphs (`graphs/`)

- **`graphs/atmosphere.esn`**: Resize-safe quarter-res volumetric cumulus clouds (`<= 384×216`) + 128×128 cloud shadow columns.
- **`graphs/fog_volume.esn`**: 3D frustum froxel temporal fog integration (`froxel_fog.entpkg`).
- **`graphs/gi_bounce.esn`**: 48-ray hardware RT global ground bounce probe (`probe_rays` → `native.trace@2` → `probe_integrate`).
- **`graphs/ssgi.esn`**: Quarter-res dynamic multi-bounce SSGI (`rt_cinema.entpkg`).
- **`graphs/sssss.esn`**: 2-pass Jimenez separable skin SSS (`rt_cinema.entpkg`).
- **`graphs/cinema_finish.esn`**: Complete one-node post pipeline (`SSSSS → Dynamic-Motion Halton TAA → 36-Tap Bokeh DOF → Wide Bloom → RCAS → BlackSpace Filmic Grade`).
- **`graphs/cinema_grade.esn`**: Post-TAA finishing only (`DOF → Wide Bloom → RCAS → BlackSpace Filmic Grade`).

## Verification

With `ENTELECHY_PACKAGES` including Entelechy's core atom packages and the directory containing `world_render_3A.entpkg`, `rt_cinema.entpkg`, and `froxel_fog.entpkg`:

```sh
entelechy package .
entelechy replay tests/core_laws.replay --backend jit
entelechy replay tests/core_laws.replay --backend gpu
```
