<div align="center">

<img src="https://dasik-mc-studio.pages.dev/vo-camera-culling/icon.png" alt="Camera Culling Mod Icon" width="180">

</div>
<p align="center">
    <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
    <img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&amp;logo=openjdk" alt="Java">
    <img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License">
    <img src="https://img.shields.io/badge/Minecraft-1.20.1--26.x-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1-26.x">
</p>
<h2>📷 Camera Culling</h2>
<p><strong>Active Version Policy:</strong> I build <strong>1 JAR for 1 Version</strong>. I support active Minecraft version anchors: <strong>1.20.1</strong>, <strong>1.21.1</strong>, <strong>1.21.11</strong>, and Modern Sovereign <strong>26.1.2</strong>, <strong>26.2</strong>, and <strong>26.3+</strong>. Each version is compiled natively with zero compromises.</p>
<p><strong>The Vanilla Problem:</strong> In vanilla Minecraft, the game's renderer extracts render states and draws thousands of entities, block entities, particle quads, and sign text glyphs even when they are hidden behind solid walls, underground in caves, or obscured from your field of view. Furthermore, rendering fully-resolved secondary model layers on distant mobs consumes precious GPU fillrate and memory bandwidth.</p>
<p><strong>Camera Culling</strong> solves this at the rendering root. It performs lightning-fast client-side raycasting and frustum occlusion checks against block collisions to dynamically unrender occluded entities, block entities, particles, and sign text faces. Combined with a smart crowd overdraw defense, distance-based entity detail &amp; shadow LOD, dynamic boss/mini-boss protections, zero per-frame heap allocations, and an anti-flicker temporal hysteresis buffer, Camera Culling drastically increases frame rates without altering world simulation or network packets.</p>
<p>Part of the <strong>Vanilla Outsider Collection</strong> — mods that refine the vanilla experience with modern standards.</p>
<p>🔗 <strong>Official Documentation Portal</strong>: <a href="https://dasik-mc-studio.pages.dev/vo-camera-culling/">https://dasik-mc-studio.pages.dev/vo-camera-culling/</a></p>
<hr>
<h2>✨ Key Features</h2>
<h3>🧱 Entity Occlusion Culling (Zero-Allocation Raycast Engine)</h3>
<p>Never waste GPU cycles rendering mobs you cannot see. Fast multi-point raytracing against solid block collision geometry unrenders entities hidden behind walls, cave ceilings, and terrain.</p>
<ul>
  <li><strong>Zero-Allocation Hot-Path Engine</strong>: Passing primitive coordinates directly eliminates intermediate <code>Vec3</code> heap allocations during continuous frame rendering, removing JVM Young-Gen garbage collection stutter spikes when panning across dense herds.</li>
  <li><strong>Multi-Point Precision</strong>: Evaluates key entity sightlines (head top, anatomical eye height, upper torso, center of mass, and elevated flanks) to guarantee mobs are never culled prematurely when partially visible around corners.</li>
  <li><strong>Directional Floor Filtering</strong>: Ignores upward block normal collisions (<code>Direction.UP</code>) at entity base level, preventing ground-grazing false culling on slopes and hills.</li>
  <li><strong>Proximity Safety Margin</strong>: Mobs within your close proximity safety bubble are always rendered smoothly without delay.</li>
</ul>
<blockquote><p><strong>Zero Simulation Impact</strong>: Culling operates strictly on client-side render submission. Entity ticks, server synchronization, sound events, and physics remain 100% active.</p></blockquote>
<h3>🛡️ Anti-Flicker Temporal Hysteresis</h3>
<ul>
  <li><strong>Distance-Scaled Grace Buffer</strong>: Implements an adaptive frame debounce decay (4 frames near $\le 32\text{m}$, 8 frames medium $32-64\text{m}$, 12 frames far $> 64\text{m}$) that absorbs camera rotation and walking view-bobbing jitter without sudden pop-in.</li>
  <li><strong>Instant Unculling</strong>: Mobs becoming visible are rendered immediately with 0-frame latency as soon as a single sightline sample connects.</li>
</ul>
<h3>🪧 2-Sided Sign &amp; Hanging Sign Back-Face Text Culling</h3>
<p>Signs with text on both sides render font glyphs, kerning tables, and glow outlines on both faces simultaneously—even when looking at only one side.</p>
<ul>
  <li><strong>Normal Vector Dot-Product Math</strong>: Calculates the sign face normal vector across Wall Signs, Standing Signs, Ceiling Hanging Signs, and Wall Hanging Signs to automatically skip font rendering passes for whichever side faces away from the camera.</li>
  <li><strong>Empty-Side Fast-Pass</strong>: Automatically detects blank/unwritten sign faces and skips text layout immediately with zero math overhead.</li>
  <li><strong>50% to 100% Draw Call Reduction</strong> on signs in storage warehouses and multiplayer towns.</li>
</ul>
<h3>✨ Particle &amp; Animation Occlusion Culling</h3>
<ul>
  <li><strong>Particle Occlusion</strong>: Raycasts QuadParticle sightlines against visual collision shapes with a 4.0-meter proximity safety bubble around the player's camera.</li>
  <li><strong>TextureAtlas Animation Freezing</strong>: Freezes 3D block animations and skips off-screen texture atlas frame cycling when the game is paused or modal menus are open.</li>
</ul>
<h3>👥 Entity-Behind-Entity Culling (Crowd Overdraw Defense)</h3>
<p>Dense mob farms and crowded pens are major FPS killers. Camera Culling detects when mobs are completely obscured behind closer, opaque mobs in front of them.</p>
<ul>
  <li><strong>Cluster Density Cap</strong>: Automatically caps rendered entities in tight 1.5-block clusters (default: 8 mobs per cluster), preventing rendering lag in cramming farms.</li>
  <li><strong>16-Meter Distance Fast-Fail</strong>: Completely bypasses crowd queries beyond 16 meters, ensuring zero CPU overhead in large open-field herds.</li>
  <li><strong>Decorative &amp; Small Mob Bypass</strong>: Transparent or small entities (Slimes, Magma Cubes, Vexes, Armor Stands, Item Frames) never block sightlines or occlude other mobs.</li>
</ul>
<h3>🎨 Entity Detail &amp; Shadow LOD</h3>
<p>Distant mobs don't need fully articulated outer model layers or heavy drop-shadows. Camera Culling features a decoupled distance detail engine:</p>
<ul>
  <li><strong>Secondary Render Layer Culling</strong>: Automatically skips secondary model layers (armor overlays, accessories, micro-attachments) on living entities beyond the configured LOD distance (default: 32.0m).</li>
  <li><strong>Distance-Scaled Shadow Fade</strong>: Smoothly scales and fades entity shadow radii between start distance (32m) and far distance (48m), completely culling shadows on distant entities to reduce shadow quad draw overhead.</li>
  <li><strong>Exemptions</strong>: Players, glowing entities, bosses, mini-bosses, and blacklisted mobs are completely exempt from detail LOD downscaling.</li>
</ul>
<h3>🛡️ Two-Tier Entity Immunity Blacklist</h3>
<p>Want specific entities to never be culled under any circumstances? Camera Culling provides a robust two-tier blacklist system:</p>
<ul>
  <li><strong>Client Personal Blacklist</strong>: Stored locally in <code>config/camera-culling.json</code>. You can blacklist your favorite companions (e.g. <code>minecraft:wolf</code>, <code>minecraft:allay</code>, <code>minecraft:cat</code>).</li>
  <li><strong>Server Admin Blacklist</strong>: Configured in <code>config/camera-culling-server.json</code>. Server operators can enforce server-wide entity immunity across all connected clients.</li>
</ul>
<h3>👑 Dynamic Boss &amp; Mini-Boss Immunity</h3>
<p>Never lose sight of dangerous foes. Camera Culling automatically identifies both vanilla and modded bosses &amp; mini-bosses:</p>
<ul>
  <li><strong>Automatic Recognition</strong>: Protects Ender Dragons, Withers, Wardens, Elder Guardians, Ravagers, Iron Golems, Piglin Brutes, Evokers, Breezes, and modded champions/titans.</li>
  <li><strong>Configurable Health Thresholds</strong>:</li>
  <li><strong>Major Boss Threshold</strong>: <code>bossHealthThreshold</code> (Default: <code>150.0 HP</code> / 75 hearts).</li>
  <li><strong>Mini-Boss Threshold</strong>: <code>miniBossHealthThreshold</code> (Default: <code>50.0 HP</code> / 25 hearts).</li>
  <li><strong>Absolute Sightline Protection</strong>: Bosses and mini-bosses are never culled behind solid blocks, never culled by crowd caps, and never downscaled by detail LOD.</li>
</ul>
<h3>📦 Block Entity Occlusion Culling</h3>
<p>Skips render extraction for block entities that are completely encased or occluded:</p>
<ul>
  <li><strong>Enclosure Check</strong>: Automatically unrenders chests, signs, banners, skulls, and decorated pots that are fully surrounded on all 6 faces by solid opaque blocks.</li>
  <li><strong>Line-of-Sight Check</strong>: Skips rendering when blocked from camera view on aggressive culling profiles.</li>
</ul>
<h3>⚙️ 4 Culling Intensity Profiles</h3>
<ul>
  <li><strong>LOW (Conservative)</strong>: 5.0m buffer, 7-point sampling, padded hitboxes.</li>
  <li><strong>MEDIUM (Balanced)</strong>: 3.5m buffer, 5-point sampling, culls all block entities.</li>
  <li><strong>HIGH (Aggressive)</strong>: 3.0m buffer, 3-point sampling, aggressive block entity culling, decorative entity culling.</li>
  <li><strong>SUPER (Extreme - Default)</strong>: 2.0m buffer, ultra-fast 2-point check for maximum FPS on modern systems.</li>
</ul>
<hr>
<h2>📋 Quick Command Reference</h2>
<p>All settings can be inspected and adjusted in-game via the <code>/cameraculling</code> command suite:</p>
<pre><code>/cameraculling status                               → View live statistics, active level, and thresholds
/cameraculling toggle                               → Toggle culling on or off
/cameraculling set &lt;low|medium|high|super&gt;          → Change culling intensity preset
/cameraculling particles [true|false]               → Toggle particle occlusion culling
/cameraculling animations [true|false]              → Toggle block &amp; texture atlas animation culling
/cameraculling crowdculling &lt;true|false&gt;            → Toggle crowd overdraw / entity-behind-entity culling
/cameraculling cluster &lt;1-128&gt;                      → Set cluster density cap for packed mob pens (default: 8)
/cameraculling entitylod [true|false]               → Toggle entity detail &amp; secondary layer LOD
/cameraculling bossimmunity &lt;true|false&gt;            → Toggle boss &amp; mini-boss immunity
/cameraculling bosshealth &lt;boss_hp&gt; [miniboss_hp]   → Set major boss health threshold (default: 150.0 HP)
/cameraculling minibosshealth &lt;miniboss_hp&gt;         → Set mini-boss health threshold (default: 50.0 HP)
/cameraculling blacklist add &lt;entity_id&gt;            → Add mob to personal client immunity list (e.g. minecraft:wolf)
/cameraculling blacklist remove &lt;entity_id&gt;         → Remove mob from personal immunity list
/cameraculling blacklist list                       → List all personal blacklisted entities
/cameraculling blacklist clear                      → Clear personal immunity blacklist
/cameraculling serverblacklist add &lt;entity_id&gt;      → Add mob to server admin immunity list
/cameraculling serverblacklist remove &lt;entity_id&gt;   → Remove mob from server admin immunity list
/cameraculling serverblacklist list                 → List all server blacklisted entities
/cameraculling serverblacklist clear                → Clear server admin blacklist
/cameraculling debug [true|false]                   → Toggle real-time diagnostic tracing in chat &amp; logs
/cameraculling reload                               → Reload configuration from disk</code></pre>
<hr>
<h2>⚙️ Configuration File</h2>
<p>Settings are saved directly to <code>config/camera-culling.json</code>:</p>
<pre><code>{
  &quot;enabled&quot;: true,
  &quot;level&quot;: &quot;SUPER&quot;,
  &quot;cullEntitiesBehindEntities&quot;: false,
  &quot;maxEntitiesPerCluster&quot;: 8,
  &quot;entityDetailLod&quot;: true,
  &quot;entityLodDistance&quot;: 32.0,
  &quot;bossImmunity&quot;: true,
  &quot;bossHealthThreshold&quot;: 150.0,
  &quot;miniBossHealthThreshold&quot;: 50.0,
  &quot;cullParticles&quot;: true,
  &quot;cullAnimations&quot;: true,
  &quot;cullSignText&quot;: true,
  &quot;clientBlacklist&quot;: [],
  &quot;debugMode&quot;: false
}</code></pre>
<hr>
<h2>📦 Installation &amp; Environment</h2>
<h3>⚛️ Environment Support</h3>
<ul>
  <li>[x] <strong>Client-side only</strong>: All functionality is done client-side and is compatible with vanilla servers.</li>
  <li>[x] Works in singleplayer too</li>
  <li>[x] Compatible with any multiplayer server</li>
  <li>[ ] <strong>Server-side only</strong>: Server-only installation.</li>
  <li>[ ] <strong>Client and server</strong>: Requires installation on both sides.</li>
</ul>
<h3>📥 Install Instructions</h3>
<ol>
  <li>Install <strong><a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api">Fabric API</a></strong>.</li>
  <li>Download the latest <strong>Camera Culling</strong> JAR for your Minecraft version and place it in your <code>.minecraft/mods</code> folder.</li>
  <li>Launch Minecraft and enjoy smooth, optimized frame rates!</li>
</ol>
<hr>
<h2>☕ Support</h2>
<p>If you enjoy <strong>Camera Culling</strong> and the <strong>Vanilla Outsider</strong> philosophy, consider fueling the next update!</p>
<p><a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a> <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a> <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a></p>
<hr>
<h2>📜 Credits</h2>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Vanilla Outsider</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
  </tbody>
</table>
<hr>
<blockquote><p><strong>📦 Modpack Permissions &amp; Distribution:</strong><br> You are fully welcome to include this mod in any modpack on any platform! However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is strictly prohibited. <br><br> <strong>⚖️ License &amp; Fork Guidelines (No Zero-Change Re-uploads):</strong><br> This project is open-source under <a href="https://rifaditya.github.io/DSRL/"><strong>DSRL v1.0</strong></a>. You are fully encouraged to inspect the code, learn from it, and fork the repository to create genuine modifications, substantial feature expansions, or community ports—provided your project remains open-source under <strong>DSRL v1.0</strong> with proper attribution.<br> <strong>However, straight 1:1 re-uploads, clone forks with no meaningful functional changes, or re-publishing identical builds under different project names (e.g. to farm downloads or rewards) are strictly forbidden.</strong></p></blockquote>
<hr>
<div align="center">

<strong>Made with ❤️ for the Minecraft community</strong>

*Part of the Vanilla Outsider Collection*

</div>