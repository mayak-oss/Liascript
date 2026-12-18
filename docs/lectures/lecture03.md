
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

<div style="text-align:center; margin:1em 0;"><img src="../Images/snell.main.svg" alt="A ray goes from water into air. One part is reflected, the other part is refracted away from the normal." style="max-width:620px; width:100%;"></div>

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
<div style="padding:12px 14px; text-align:center;"><img src="../Images/snell.pass.svg" alt="Small angle: the ray passes into the air" style="width:100%;"><div style="font-size:1.2em; font-weight:bold; color:#15803d;"><i>θ</i><sub>c</sub> > <i>θ</i><sub>1</sub></div>The ray leaves the water and bends <b>away from the normal</b>. A small part is reflected.</div>
</div>
<div style="flex:1; min-width:230px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#c2410c,#f97316); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">② Critical angle</div>
<div style="padding:12px 14px; text-align:center;"><img src="../Images/snell.critical.svg" alt="Critical angle: the ray travels along the boundary" style="width:100%;"><div style="font-size:1.2em; font-weight:bold; color:#c2410c;"><i>θ</i><sub>1</sub> = <i>θ</i><sub>c</sub></div>The refracted ray travels <b>along the boundary</b>, so <i>θ</i><sub>2</sub> = 90°.</div>
</div>
<div style="flex:1; min-width:230px; border-radius:14px; overflow:hidden; box-shadow:0 3px 10px rgba(0,0,0,0.18); background:#fff; color:#1f2937;">
<div style="background:linear-gradient(90deg,#b91c1c,#ef4444); color:#fff; padding:8px 16px; font-weight:bold; font-size:1.1em;">③ Total internal reflection</div>
<div style="padding:12px 14px; text-align:center;"><img src="../Images/snell.total.svg" alt="Large angle: the ray is completely reflected" style="width:100%;"><div style="font-size:1.2em; font-weight:bold; color:#b91c1c;"><i>θ</i><sub>3</sub> > <i>θ</i><sub>c</sub></div>The ray <b>cannot pass</b>. It is entirely reflected back into the water.</div>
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

<div style="text-align:center; margin:1em 0;"><img src="../Images/fiber.reflection.svg" alt="Light ray in an optical fiber, reflected between core and cladding" style="max-width:700px; width:100%;"></div>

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


