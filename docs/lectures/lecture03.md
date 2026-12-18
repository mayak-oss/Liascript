
## <span style="color: blue">Light</span>

<a href="../index.html?contents.md" target="_self">← All lectures</a>

<div style="position:absolute; top:2px; right:10px; z-index:1000;">
<img src="../Images/Logo.uni.png" alt="Logo" style="display:block; margin-left:auto; width:clamp(60px,15vw,240px);">
</div>

<div style="background:linear-gradient(120deg,#2563eb,#7c3aed 55%,#dc2626); color:#fff; border-radius:16px; padding:16px 22px; margin:1em 0; box-shadow:0 4px 12px rgba(124,58,237,0.35);">
<div style="font-size:1.15em;"><b>Light</b> is the <b>visible part of the electromagnetic spectrum</b>. Most people can see wavelengths between about <b>400 nm</b> and <b>780 nm</b>.</div>
</div>

Light has two kinds of properties:

<div style="display:flex; flex-wrap:wrap; gap:16px; margin:1.2em 0;">
<div style="flex:1; min-width:260px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#2563eb,#0ea5e9); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">Wave properties</div>
<div style="padding:12px 16px; text-align:center;">
<div>Light has a wavelength and a frequency.</div>
<div style="font-size:1.6em; font-weight:bold; margin:8px 0;"><i style="color:#2563eb;">λ</i> = <i>c</i> / <i style="color:#ea580c;">ν</i></div>
<div style="font-size:0.92em;"><i>λ</i> = wavelength · <i>ν</i> = frequency<br><i>c</i> = speed of light in vacuum ≈ 3 · 10<sup>8</sup> m/s</div>
</div>
</div>
<div style="flex:1; min-width:260px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#7c3aed,#a855f7); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">Corpuscle (particle) properties</div>
<div style="padding:12px 16px; text-align:center;">
<div>Light consists of photons, each with a fixed energy.</div>
<div style="font-size:1.6em; font-weight:bold; margin:8px 0;"><i style="color:#7c3aed;">E</i> = <i>h</i> · <i style="color:#ea580c;">ν</i></div>
<div style="font-size:0.92em;"><i>E</i> = photon energy (Planck equation)<br><i>h</i> = Planck constant = 6.63 · 10<sup>−34</sup> J·s</div>
</div>
</div>
</div>

<div style="background:linear-gradient(90deg,#4f46e5,#2563eb); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.4em; font-weight:bold; box-shadow:0 3px 8px rgba(79,70,229,0.35);">The electromagnetic spectrum</div>

<div style="text-align:center; margin:1.2em 0;">
<img src="../Images2/see.png" alt="Electromagnetic spectrum from gamma rays to radio waves with the visible range enlarged" style="width:100%; max-width:900px; background:#fff; border-radius:12px;">
<div style="font-size:0.85em;">Source: <a href="https://kogalla.com/blogs/tech-trail/how-many-lumens-is-the-sun?srsltid=AY6E96270_gy1NI0JK7EwbWYjpMfCRknvanhX-VIae63gmEnAIwVWWRY">Electromagnetic spectrum from gamma rays to radio waves with the visible range enlarged</a></div>
</div>

<div style="display:flex; flex-wrap:wrap; gap:16px; margin:1.2em 0;">
<div style="flex:1; min-width:220px; border-left:8px solid #2563eb; background:#dbeafe; color:#1f2937; border-radius:12px; padding:8px 16px;">
<div style="font-weight:bold; color:#1d4ed8;">Short wavelengths</div>
<div>gamma rays, X-rays, ultraviolet</div>
</div>
<div style="flex:1; min-width:220px; border-left:8px solid #dc2626; background:#fee2e2; color:#1f2937; border-radius:12px; padding:8px 16px;">
<div style="font-weight:bold; color:#b91c1c;">Long wavelengths</div>
<div>infrared, microwaves, radio waves</div>
</div>
</div>

<div style="border-top:4px solid #4f46e5; margin-top:2em; padding-top:10px;">
<div style="font-size:1.5em; font-weight:bold; color:#4338ca;">Check yourself</div>
</div>

Which light has more energy per photon?

[[ (blue light, 450 nm) | red light, 700 nm | both the same ]]
[[?]] Combine the two formulas: E = h · c / λ
*****************************************************************

**Blue light.** A shorter wavelength means a higher frequency, and *E* = *h* · *ν* grows with the frequency.

*****************************************************************

---
## <span style="color: blue">Light Conduction and Snell's Law</span>

<div style="position:absolute; top:clamp(-4px, calc(1.6vw - 10px), 10px); right:10px; z-index:1000;">
<img src="../Images/Logo.uni.png" alt="Logo" style="width:clamp(80px, 13vw, 200px);">
</div>

<div style="background:linear-gradient(120deg,#2563eb,#4f46e5 50%,#7c3aed); color:#fff; border-radius:16px; padding:16px 22px; margin:1em 0; box-shadow:0 4px 12px rgba(79,70,229,0.35);">
<div style="font-size:1.15em;">Light <b>changes its direction</b> when it passes into a medium with a different <b>refractive index <i>n</i></b>. Here we use the <b>corpuscular approach</b>: light travels as straight rays.</div>
</div>

<div style="border-left:8px solid #0284c7; background:linear-gradient(90deg,#e0f2fe,#f0f9ff); color:#1f2937; border-radius:12px; padding:12px 18px; margin:1.2em 0; box-shadow:0 2px 8px rgba(0,0,0,0.12);">
<b style="color:#0369a1;">In simple words:</b> the refractive index tells us how much a medium slows light down: <b><i>n</i> = <i>c</i> / <i>v</i></b>, where <i>c</i> is the speed of light in vacuum and <i>v</i> is the speed in the medium. Air has <i>n</i> ≈ 1.00 and water has <i>n</i> ≈ 1.33.
</div>

<div style="background:linear-gradient(90deg,#2563eb,#0ea5e9); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">1 · Snell's law of refraction</div>

<div style="text-align:center; margin:1em 0;"><img src="../Images2/ray.png" alt="A ray goes from water into air. One part is reflected, the other part is refracted away from the normal." style="max-width:620px; width:100%;"></div>

<div style="background:linear-gradient(135deg,#ede9fe,#f5f3ff); border:2px solid #c4b5fd; color:#1f2937; border-radius:14px; padding:14px 18px; margin:1.2em 0; text-align:center; box-shadow:0 3px 10px rgba(124,58,237,0.2);">
<div style="font-size:1.8em; font-weight:bold; margin:4px 0 10px 0;"><i>n</i><sub>1</sub> · sin <i>θ</i><sub>1</sub> = <i>n</i><sub>2</sub> · sin <i>θ</i><sub>2</sub></div>
<span style="display:inline-block; background:#fff; border:2px solid #a78bfa; border-radius:20px; padding:3px 12px; margin:4px;"><b><i>n</i><sub>1</sub>, <i>n</i><sub>2</sub></b> = refractive indices</span>
<span style="display:inline-block; background:#fff; border:2px solid #fdba74; border-radius:20px; padding:3px 12px; margin:4px;"><b><i>θ</i><sub>1</sub></b> = angle of incidence</span>
<span style="display:inline-block; background:#fff; border:2px solid #86efac; border-radius:20px; padding:3px 12px; margin:4px;"><b><i>θ</i><sub>2</sub></b> = angle of refraction</span>
</div>

<div style="border-left:8px solid #ea580c; background:linear-gradient(90deg,#ffedd5,#fff7ed); color:#1f2937; border-radius:12px; padding:12px 18px; margin:1.2em 0; box-shadow:0 2px 8px rgba(0,0,0,0.12);">
⚠️ Both angles are measured from the <b>normal</b> (the dashed line), not from the boundary.
</div>

<div style="background:linear-gradient(90deg,#ea580c,#f97316); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">2 · What happens when the angle grows?</div>

Light goes from water (*n*<sub>1</sub>) into air (*n*<sub>2</sub>), so *n*<sub>1</sub> > *n*<sub>2</sub>. We make the angle of incidence larger step by step.

<div style="display:flex; flex-wrap:wrap; gap:16px; margin:1.2em 0;">
<div style="flex:1; min-width:230px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#15803d,#22c55e); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">① It passes</div>
<div style="padding:12px 14px; text-align:center;"><img src="../Images2/raypass.png" alt="Small angle: the ray passes into the air" style="width:100%;"><div style="font-size:1.2em; font-weight:bold; color:#15803d;"><i>θ</i><sub>c</sub> > <i>θ</i><sub>1</sub></div>The ray leaves the water and bends <b>away from the normal</b>. A small part is reflected.</div>
</div>
<div style="flex:1; min-width:230px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#c2410c,#f97316); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">② Critical angle</div>
<div style="padding:12px 14px; text-align:center;"><img src="../Images2/raycrit.png" alt="Critical angle: the ray travels along the boundary" style="width:100%;"><div style="font-size:1.2em; font-weight:bold; color:#c2410c;"><i>θ</i><sub>1</sub> = <i>θ</i><sub>c</sub></div>The refracted ray travels <b>along the boundary</b>, so <i>θ</i><sub>2</sub> = 90°.</div>
</div>
<div style="flex:1; min-width:230px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#b91c1c,#ef4444); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">③ Total internal reflection</div>
<div style="padding:12px 14px; text-align:center;"><img src="../Images2/raytotal.png" alt="Large angle: the ray is completely reflected" style="width:100%;"><div style="font-size:1.2em; font-weight:bold; color:#b91c1c;"><i>θ</i><sub>3</sub> > <i>θ</i><sub>c</sub></div>The ray <b>cannot pass</b>. It is entirely reflected back into the water.</div>
</div>
</div>

<div style="background:linear-gradient(90deg,#c2410c,#dc2626); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">3 · The critical angle</div>

At the critical angle, *θ*<sub>2</sub> = 90° and sin 90° = 1. Snell's law then becomes:

<div style="background:linear-gradient(135deg,#ffedd5,#fff7ed); border:2px solid #fdba74; color:#1f2937; border-radius:14px; padding:14px 18px; margin:1.2em 0; text-align:center; box-shadow:0 3px 10px rgba(234,88,12,0.2);">
<div style="font-size:1.8em; font-weight:bold;">sin <i>θ</i><sub>c</sub> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:2px solid #1f2937; padding:0 8px;"><i>n</i><sub>2</sub></span><span style="display:block; padding:0 8px;"><i>n</i><sub>1</sub></span></span></div>
<div style="margin-top:8px;">only if <b style="color:#b91c1c;"><i>n</i><sub>1</sub> > <i>n</i><sub>2</sub></b></div>
</div>

**Example: from glass (*n*<sub>1</sub> = 1.517) into air (*n*<sub>2</sub> = 1)**

$$
\frac{\sin\theta_1}{\sin\theta_2} = \frac{n_2}{n_1}
\;\rightarrow\;
\frac{\sin\theta_1}{\sin 90^\circ} = \frac{n_2}{n_1}
$$

$$
\sin\theta_1 = \frac{n_2}{n_1} \cdot 1 = \frac{1}{1.517}
$$

$$
\theta_1 = \arcsin\frac{1}{1.517} = 41.24^\circ
$$

<div style="background:linear-gradient(90deg,#b91c1c,#7c3aed); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">4 · Total internal reflection</div>

<div style="display:flex; flex-wrap:wrap; gap:16px; margin:1.2em 0;">
<div style="flex:1; min-width:240px; border-radius:14px; background:#fef2f2; border:2px solid #fca5a5; color:#1f2937; padding:14px 18px; text-align:center;">
<div style="font-weight:bold; color:#b91c1c;">Condition 1</div>
<div>The angle of incidence is <b>larger than the critical angle</b>.</div>
</div>
<div style="flex:1; min-width:240px; border-radius:14px; background:#f5f3ff; border:2px solid #c4b5fd; color:#1f2937; padding:14px 18px; text-align:center;">
<div style="font-weight:bold; color:#6d28d9;">AND condition 2</div>
<div>Light goes from material A to material B, where <b><i>n</i><sub>A</sub> > <i>n</i><sub>B</sub></b>.</div>
</div>
</div>

**Where is it used?** In **optical fibers**. The axial part of the fiber (the **core**) is made of glass with a higher refractive index than the surrounding **cladding**. The light is reflected again and again and stays in the core.

<div style="text-align:center; margin:1em 0;"><img src="../Images2/fib.png" alt="Light ray in an optical fiber, reflected between core and cladding" style="max-width:700px; width:100%;"></div>

<div style="background:linear-gradient(90deg,#0f766e,#2563eb); color:#fff; border-radius:12px; padding:10px 18px; margin:2.5em 0 1em 0; font-size:1.4em; font-weight:bold; box-shadow:0 3px 8px rgba(13,148,136,0.35);">📝 Mini exam: Snell's law · 12 points</div>

<div style="background:linear-gradient(135deg,#ede9fe,#f5f3ff); border:2px solid #c4b5fd; color:#1f2937; border-radius:14px; padding:14px 18px; margin:1.2em 0; text-align:center;">
<div style="font-weight:bold; color:#6d28d9;">Formula sheet</div>
<div style="font-size:1.3em; font-weight:bold; margin:6px 0;"><i>n</i><sub>1</sub> · sin <i>θ</i><sub>1</sub> = <i>n</i><sub>2</sub> · sin <i>θ</i><sub>2</sub><br>sin <i>θ</i><sub>c</sub> = <i>n</i><sub>2</sub> / <i>n</i><sub>1</sub></div>
<div>air: <i>n</i> = 1.00 · water: <i>n</i> = 1.33</div>
</div>

Set your calculator to **degrees (DEG)**. Answer with **numbers only**, no units. Give angles with one decimal.

<div style="border-left:8px solid #2563eb; background:linear-gradient(90deg,#dbeafe,#f0f9ff); color:#1f2937; border-radius:12px; padding:8px 16px; margin:1.4em 0 0 0;"><b style="color:#1d4ed8;">Task 1</b> · 2 points</div>

A ray goes from **water into air**. The angle of incidence is ***θ*<sub>1</sub> = 30°**. Calculate the angle of refraction ***θ*<sub>2</sub> in degrees**.

[[41.7]]
[[?]] Rearrange Snell's law: sin θ₂ = n₁ · sin θ₁ / n₂.
<script>
Math.abs(parseFloat("@input".replace(",", ".")) - 41.7) < 0.15
</script>
*****************************************************************

sin *θ*<sub>2</sub> = 1.33 · sin 30° / 1.00 = 0.665, so *θ*<sub>2</sub> = arcsin 0.665 = **41.7°**

*****************************************************************

<div style="border-left:8px solid #2563eb; background:linear-gradient(90deg,#dbeafe,#f0f9ff); color:#1f2937; border-radius:12px; padding:8px 16px; margin:1.4em 0 0 0;"><b style="color:#1d4ed8;">Task 2</b> · 2 points</div>

Calculate the **critical angle *θ*<sub>c</sub> in degrees** for light that goes from **water into air**.

[[48.8]]
[[?]] Use sin θc = n₂ / n₁. The water is medium 1.
<script>
Math.abs(parseFloat("@input".replace(",", ".")) - 48.8) < 0.15
</script>
*****************************************************************

sin *θ*<sub>c</sub> = 1.00 / 1.33 = 0.752, so *θ*<sub>c</sub> = arcsin 0.752 = **48.8°**

*****************************************************************

<div style="border-left:8px solid #2563eb; background:linear-gradient(90deg,#dbeafe,#f0f9ff); color:#1f2937; border-radius:12px; padding:8px 16px; margin:1.4em 0 0 0;"><b style="color:#1d4ed8;">Task 3</b> · 1 point</div>

A diver points a lamp from the **water** to the surface. The angle of incidence is **60°**. What happens to the light?

[[ it passes into the air | it travels along the boundary | (it is totally reflected) ]]
[[?]] Compare 60° with your result from Task 2.
*****************************************************************

60° is larger than the critical angle of 48.8°, and *n*<sub>water</sub> > *n*<sub>air</sub>. Both conditions are met, so we get **total internal reflection**.

*****************************************************************

<div style="border-left:8px solid #2563eb; background:linear-gradient(90deg,#dbeafe,#f0f9ff); color:#1f2937; border-radius:12px; padding:8px 16px; margin:1.4em 0 0 0;"><b style="color:#1d4ed8;">Task 4</b> · 1 point</div>

Can total internal reflection happen when light goes from **air into glass**?

[[ yes, if the angle is large enough | (no, never) ]]
[[?]] Look at condition 2.
*****************************************************************

**No.** Air has a lower refractive index than glass, so condition 2 (*n*<sub>A</sub> > *n*<sub>B</sub>) is not met.

*****************************************************************

<div style="border-left:8px solid #ea580c; background:linear-gradient(90deg,#ffedd5,#fff7ed); color:#1f2937; border-radius:12px; padding:8px 16px; margin:1.4em 0 0 0;"><b style="color:#c2410c;">Task 5</b> · 3 points</div>

A ray goes from **air** into an **unknown material**. You measure ***θ*<sub>1</sub> = 45°** and ***θ*<sub>2</sub> = 28°**. Calculate the **refractive index *n*<sub>2</sub>** of the material with two decimals.

[[1.51]]
[[?]] Rearrange Snell's law: n₂ = n₁ · sin θ₁ / sin θ₂.
<script>
Math.abs(parseFloat("@input".replace(",", ".")) - 1.51) < 0.015
</script>
*****************************************************************

*n*<sub>2</sub> = 1.00 · sin 45° / sin 28° = 0.7071 / 0.4695 = **1.51**. This is a typical value for glass.

*****************************************************************

<div style="border-left:8px solid #ea580c; background:linear-gradient(90deg,#ffedd5,#fff7ed); color:#1f2937; border-radius:12px; padding:8px 16px; margin:1.4em 0 0 0;"><b style="color:#c2410c;">Task 6</b> · 3 points</div>

An optical fiber has a core with ***n* = 1.48** and a cladding with ***n* = 1.46**. Calculate the **critical angle in degrees** at the boundary between core and cladding.

[[80.6]]
[[?]] The light is in the core, so the core is medium 1.
<script>
Math.abs(parseFloat("@input".replace(",", ".")) - 80.6) < 0.15
</script>
*****************************************************************

sin *θ*<sub>c</sub> = 1.46 / 1.48 = 0.9865, so *θ*<sub>c</sub> = arcsin 0.9865 = **80.6°**. Only rays that travel almost parallel to the fiber axis are totally reflected.

*****************************************************************

---

## <span style="color: blue">Optical Fibres</span>

<div style="position:absolute; top:clamp(-4px, calc(1.6vw - 10px), 10px); right:10px; z-index:1000;">
<img src="../Images/Logo.uni.png" alt="Logo" style="width:clamp(80px, 13vw, 200px);">
</div>

<div style="background:linear-gradient(120deg,#0f766e,#0891b2 50%,#2563eb); color:#fff; border-radius:16px; padding:16px 22px; margin:1em 0; box-shadow:0 4px 12px rgba(8,145,178,0.35);">
<div style="font-size:1.15em;">We focus on the <b>light conduction phenomenon</b>: the incident light is <b>"enclosed"</b> in an optically dense medium and travels forward by <b>multiple total reflections</b>.</div>
<div style="margin-top:10px; font-size:1.2em;">➜ The most common sensors of this kind are <b>optical fibres</b>.</div>
</div>

<div style="display:flex; flex-wrap:wrap; justify-content:center; align-items:flex-start; gap:16px; margin:1.2em 0;">
<div style="text-align:center;">
<img src="../Images2/fib.gif" alt="Animation of light travelling through optical fibres" style="height:280px; max-width:100%; object-fit:cover; border-radius:12px; box-shadow:0 3px 10px rgba(0,0,0,0.25);">
<div style="font-size:0.85em; margin-top:6px; color:#475569;"><a href="https://www.pexels.com/video/a-photo-of-a-fiber-optic-cable-with-lights-20523328/" target="_blank"><i>Optical fibres</i></a></div>
</div>
<div style="text-align:center;">
<img src="../Images2/fib2.png" alt="A bundle of glowing optical fibres" style="height:280px; max-width:100%; object-fit:cover; border-radius:12px; box-shadow:0 3px 10px rgba(0,0,0,0.25);">
<div style="font-size:0.85em; margin-top:6px; color:#475569;"><i>A bundle of optical fibres</i></div>
</div>
</div>

<div style="background:linear-gradient(90deg,#0891b2,#06b6d4); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">1 · Why use light guides as sensors?</div>

<div style="display:flex; flex-wrap:wrap; gap:16px; margin:1.2em 0;">
<div style="flex:1; min-width:240px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#0f766e,#14b8a6); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">📏 Long and curved paths</div>
<div style="padding:12px 16px;">Large and curved distances between the <b>analyte</b> and the <b>sensor</b> can be covered.</div>
</div>
<div style="flex:1; min-width:240px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#2563eb,#0ea5e9); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">🔧 Two setups</div>
<div style="padding:12px 16px;"><b>Cylindrical</b> shape: the optical fibre<br><b>Planar</b> shape: a flat waveguide on a base</div>
</div>
</div>

<div style="text-align:center; margin:1em 0;"><img src="../Images2/fibcore.png" alt="Light guides in cylindrical shape (core, cladding, coating) and planar shape (waveguide with coupling prisms on a base)" style="max-width:720px; width:100%;"><div style="font-size:0.9em; margin-top:6px; color:#475569;"><i>Light guides in cylindrical and planar shape</i> · Peter Gründler: Chemical Sensors, p. 199</div></div>

<details>
<summary><span style="color:#0f766e;"><b>Analyte</b></span></summary>

The <span style="color:#0f766e;"><b>analyte</b></span> is the substance that we want to detect or measure, for example oxygen in a gas or a molecule in a solution.

</details>

<details>
<summary><span style="color:#0f766e;"><b>Coupling prisms</b></span></summary>

In the planar setup, the light cannot simply enter from the side. The <span style="color:#0f766e;"><b>coupling prisms</b></span> bring the light into the waveguide at the right angle, and take it out again at the other end.

</details>

<div style="background:linear-gradient(90deg,#c2410c,#f97316); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">2 · How is an optical fibre built?</div>

An optical fibre is a **cylindrical light guide**. It has three layers, from the inside to the outside:

<div style="display:flex; flex-wrap:wrap; gap:12px; margin:1.2em 0;">
<div style="flex:1; min-width:200px; border-radius:14px; background:linear-gradient(135deg,#fef3c7,#fde68a); border:2px solid #f59e0b; color:#1f2937; padding:12px 16px; text-align:center;">
<div style="font-size:1.6em;">🟡</div>
<div><b style="color:#b45309;">Core</b></div>
<div>carries the light</div>
</div>
<div style="flex:1; min-width:200px; border-radius:14px; background:linear-gradient(135deg,#dbeafe,#bfdbfe); border:2px solid #3b82f6; color:#1f2937; padding:12px 16px; text-align:center;">
<div style="font-size:1.6em;">🔵</div>
<div><b style="color:#1d4ed8;">Cladding</b></div>
<div>surrounds the core and reflects the light back</div>
</div>
<div style="flex:1; min-width:200px; border-radius:14px; background:linear-gradient(135deg,#e5e7eb,#d1d5db); border:2px solid #4b5563; color:#1f2937; padding:12px 16px; text-align:center;">
<div style="font-size:1.6em;">⚫</div>
<div><b style="color:#374151;">Coating (jacket)</b></div>
<div>light-impermeable protective layer</div>
</div>
</div>

<div style="background:linear-gradient(135deg,#ede9fe,#f5f3ff); border:2px solid #c4b5fd; color:#1f2937; border-radius:14px; padding:14px 18px; margin:1.2em 0; text-align:center; box-shadow:0 3px 10px rgba(124,58,237,0.2);">
<div style="font-size:1.8em; font-weight:bold;"><i>n</i><sub>core</sub> > <i>n</i><sub>cladding</sub></div>
<div style="margin-top:6px;">This is condition 2 for total internal reflection from the previous page.</div>
</div>

**Materials used:**
<span style="display:inline-block; background:#fff; border:2px solid #fdba74; border-radius:20px; padding:3px 12px; margin:4px;">fused silica</span>
<span style="display:inline-block; background:#fff; border:2px solid #93c5fd; border-radius:20px; padding:3px 12px; margin:4px;">glasses</span>
<span style="display:inline-block; background:#fff; border:2px solid #86efac; border-radius:20px; padding:3px 12px; margin:4px;">specific polymers</span>

<div style="border-left:8px solid #ea580c; background:linear-gradient(90deg,#ffedd5,#fff7ed); color:#1f2937; border-radius:12px; padding:12px 18px; margin:1.2em 0; box-shadow:0 2px 8px rgba(0,0,0,0.12);">
⚠️ The light beams are reflected back towards the inside of the guide by total internal reflection, but only if the fibre is <b>not bowed strongly</b>.
</div>

<details>
<summary><span style="color:#c2410c;"><b>Why does a strong bend let light escape?</b></span></summary>

When the fibre is bent strongly, the ray hits the cladding at a <b>steeper</b> angle. The angle of incidence becomes <b>smaller than the critical angle</b>, so condition 1 for total internal reflection is no longer met. Part of the light then <span style="color:#c2410c;"><b>passes into the cladding</b></span> and is lost.

</details>

<div style="background:linear-gradient(90deg,#7c3aed,#db2777); color:#fff; border-radius:12px; padding:10px 18px; margin:2em 0 1em 0; font-size:1.3em; font-weight:bold;">3 · The alternative theory: modes</div>

So far we described the light as **rays** (corpuscular approach). There is an alternative theory of light propagation in a fibre, based on **modes**.

<div style="border-left:8px solid #7c3aed; background:linear-gradient(90deg,#ede9fe,#f5f3ff); color:#1f2937; border-radius:12px; padding:12px 18px; margin:1.2em 0;">
<b style="color:#6d28d9;">Mode</b> = spatial wave distribution, that is, the way the light wave is spread out in the cross-section of the fibre.
</div>

This gives two types of optical fibres:

<div style="display:flex; flex-wrap:wrap; gap:16px; margin:1.2em 0;">
<div style="flex:1; min-width:240px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#7c3aed,#a855f7); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">Single-mode fibre</div>
<div style="padding:12px 16px;">very thin core, here <b>8 µm</b><br>carries only <b>one</b> mode</div>
</div>
<div style="flex:1; min-width:240px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#db2777,#f43f5e); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">Multimode fibre</div>
<div style="padding:12px 16px;">thicker core, here <b>65 µm</b><br>carries <b>many</b> modes</div>
</div>
</div>

<div style="text-align:center; margin:1em 0;"><img src="../Images2/fibtyp.png" alt="Top: single-mode optical fibre with 8 µm core, bottom: multimode fibre with 65 µm core, both 125 µm cladding" style="max-width:520px; width:100%;"><div style="font-size:0.9em; margin-top:6px; color:#475569;"><i>single-mode fibre,multimode fibre (cladding diameter 125 µm in both)</i> ·<a href="https://www.wolontek.com/single-mode-multi-mode-compatibility/" target="_blank">Wolontek</a></div></div>

We look at both types in detail on the **next page**.

<div style="border-top:4px solid #0f766e; margin-top:2em; padding-top:10px;">
<div style="font-size:1.5em; font-weight:bold; color:#0f766e;">Check yourself</div>
</div>

Which part of an optical fibre has the **highest** refractive index?

[[ the cladding | (the core) | the coating ]]
[[?]] The light must be totally reflected when it goes from this part into the next one.
*****************************************************************

**The core.** Total internal reflection only happens when light goes from a higher to a lower refractive index, so *n*<sub>core</sub> > *n*<sub>cladding</sub>.

*****************************************************************

What happens when an optical fibre is **bent very strongly**?

[[ the light becomes faster | (part of the light escapes from the core) | the core gets a higher refractive index ]]
[[?]] Think about the angle at which the ray hits the cladding.
*****************************************************************

The angle of incidence drops **below the critical angle**, so total internal reflection fails and part of the light escapes.

*****************************************************************

Which type of fibre has the **thinner** core?

[[ (single-mode fibre) | multimode fibre ]]
*****************************************************************

The **single-mode fibre** (8 µm here). The thin core allows only one mode.

*****************************************************************

---
