# Minecraft 1.21 Optimization Guide for GT 730

This guide provides a complete set of optimizations for running Minecraft 1.21 on a GT 730 graphics card with the Fabric mod loader.

## 1. `sodium-options.json` Profile

Place this file in the `.minecraft/config` folder of your Minecraft installation. This profile provides the most aggressive performance settings for the Sodium mod.

```json
{
  "quality": {
    "cloud_quality": "FASTEST",
    "weather_quality": "FASTEST",
    "leaves_quality": "FASTEST",
    "graphics_mode": "FASTEST",
    "particle_quality": "MINIMAL"
  },
  "advanced": {
    "use_entity_culling": true,
    "use_particle_culling": true,
    "animate_only_visible_textures": true,
    "allow_direct_memory_access": true,
    "chunk_renderer_multithreading_mode": "PARALLEL"
  },
  "notifications": {
    "has_seen_donation_button": true
  }
}
```

## 2. Recommended JVM Arguments

Add these arguments to your Minecraft launcher's settings for your Fabric installation. This configuration assumes you have at least 8GB of total system RAM. If you have less, adjust the `-Xmx` and `-Xms` values accordingly (e.g., `-Xmx2G -Xms2G` for a 4GB system).

```
-Xmx4G -Xms4G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1
```

## 3. Culling Mod Alternatives to Nvidium

Nvidium relies on mesh shaders, a feature your GT 730 does not support. However, you can achieve similar aggressive culling with the following Fabric mods, which are compatible with legacy hardware:

*   **More Culling:** This mod enhances the culling of various in-game elements, such as block faces, and is highly configurable.
*   **Entity Culling:** This is a crucial performance mod that stops rendering entities (like monsters, animals, and items) that are hidden behind other blocks. This replicates one of Nvidium's most significant features using the CPU instead of the GPU.

By combining the `sodium-options.json` profile, the optimized JVM arguments, and these culling mods, you will have the most aggressive optimization configuration possible for your GT 730.
