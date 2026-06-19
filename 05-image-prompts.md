# 05 — Image Prompts
### Haldani Naturals · 20 AI image prompts for a premium solar website

> Photorealistic · corporate · premium. Uttarakhand-specific. Built for Midjourney / Flux / DALL·E. Each prompt is mapped to the page/section it fills.

**Reusable style suffix** — append to any prompt:
`photorealistic, shot on Sony A7R V, 35mm f/1.8, natural golden-hour light, high dynamic range, crisp detail, premium corporate photography, cinematic color grading, ultra-detailed, 8k --style raw`

**Negative prompt:**
`no text, no watermark, no logos, no distorted panels, no fake/oversaturated colors, no cartoon, no warped hands, no cluttered wires`

**Cohesion rule:** keep a consistent golden-hour / blue-hour mood across all images for a unified Tesla/Apple feel. Favor real Indian subjects and genuine Uttarakhand terrain so nothing reads as generic stock.

---

## 🏔️ Uttarakhand Locations & Drone Views

**1. Home — Hero** · `16:9` · *(index.html hero background)*
Aerial drone view of a premium hillside home in the Dehradun valley with sleek black rooftop solar panels gleaming in golden morning light, terraced green slopes and the misty Himalayan foothills behind, pine forest, clear sky, aspirational and serene.

**2. Location page — Hero** · `16:9` · *(solar-[city].html hero)*
Wide drone shot over a Mussoorie-road residential cluster, multiple modern rooftops fitted with solar arrays, layered blue Himalayan ridgelines fading into haze at sunrise, soft volumetric light.

**3. About — Story visual** · `3:2` · *(about.html story section)*
Cinematic landscape of the Uttarakhand hills at dawn, a single luxury villa with rooftop solar catching first light, Ganga river valley mist below, epic and premium.

**4. City SEO banner** · `21:9` · *(location page wide banner)*
Ultra-wide aerial of Haridwar/Rishikesh rooftops along the river, solar panels integrated on homes and a riverside hotel, warm corporate tone, pristine.

---

## 🏠 Residential Rooftops & Indian Homeowners

**5. Residential service — Hero** · `4:3` · *(services/residential-solar.html split hero art)*
A modern Indian rooftop with neatly aligned monocrystalline solar panels, a smiling middle-aged Indian homeowner in smart-casual clothing inspecting them, blue sky, clean and proud, premium lifestyle.

**6. Testimonials — Trust** · `1:1` · *(testimonial / social-proof block)*
Warm portrait of an elegant Indian family (parents and two kids) standing on the terrace of their contemporary home with solar panels behind, golden-hour backlight, genuine smiles, lifestyle photography.

**7. Benefits section** · `3:2` · *(home/service benefits visual)*
Close-up of a confident Indian woman homeowner in her 40s reviewing a solar energy app on her phone, rooftop panels softly blurred in background, bright airy mood, aspirational.

**8. Rooftop detail** · `4:3` · *(product/quality detail strip)*
Detail shot of premium black-framed solar panels on a tiled Indian residential roof, water droplets and sharp reflections, shallow depth of field, engineering precision, luxury product feel.

**9. Subsidy page** · `3:2` · *(subsidy / how-it-works section)*
A young Indian couple on their rooftop with a contractor pointing to newly installed solar panels, paperwork/tablet in hand, friendly and trustworthy, soft daylight.

---

## 🏛️ Luxury Villas

**10. Premium positioning** · `16:9` · *(home premium/brand-authority band)*
A sprawling modern luxury villa in the Dehradun foothills with floor-to-ceiling glass, infinity pool, and an extensive rooftop solar array, dusk with warm interior lights glowing, architectural-digest style.

**11. Hero alternate** · `3:2` · *(alt hero / about hero)*
Contemporary hillside villa with cantilevered roof covered in sleek solar panels, surrounded by manicured gardens and pine trees, blue-hour photography, ultra-premium real-estate look.

**12. Brand authority** · `4:5` · *(vertical feature / mobile hero)*
Low-angle exterior of an opulent villa, solar panels seamlessly integrated into the roofline, dramatic sky, polished and editorial, high-end lifestyle.

---

## 🏢 Commercial & Industrial Installations

**13. Commercial service — Hero** · `16:9` · *(commercial-solar page hero)*
Drone view of a large commercial rooftop solar installation atop a modern Uttarakhand hotel/resort, rows of panels in perfect grid, mountains in distance, corporate and impressive.

**14. Industrial page** · `3:2` · *(industrial-solar page hero / Rudrapur–Kashipur)*
Expansive industrial rooftop in the Rudrapur–Kashipur belt covered with hundreds of solar panels, clean modern factory, blue sky, wide establishing shot, scale and reliability.

**15. Commercial trust** · `4:3` · *(commercial benefits / proof)*
A modern glass office building in Dehradun with rooftop and façade solar integration, professionals walking in foreground, bright corporate daytime, premium business feel.

**16. EPC / B2B** · `16:9` · *(solar-epc page hero)*
Ground-mounted solar array on a commercial plot with the Himalayan backdrop, neat rows stretching to horizon, golden light, engineering-grade and aspirational.

---

## 👷 Solar Engineers & Service

**17. Process / EPC** · `3:2` · *(how-it-works / install step)*
Two professional Indian solar engineers in branded safety gear and helmets installing panels on a residential rooftop, focused and skilled, tools and mounting rails visible, bright clean daylight, trustworthy.

**18. In-house expertise** · `4:3` · *(differentiator: in-house engineers)*
Close-up of a male Indian solar technician in PPE connecting cabling on a rooftop panel, sharp focus on hands and equipment, sense of precision and quality, corporate documentary style.

**19. Customer Success / consultation** · `3:2` · *(about.html Customer Success Manager section)*
A friendly female Indian solar consultant in business-casual showing a homeowner a tablet with system design on the rooftop, collaborative and warm, soft natural light.

**20. AMC / maintenance** · `4:3` · *(solar-amc / cleaning / health-check pages)*
An engineer cleaning and inspecting rooftop solar panels with professional equipment, water glistening, Himalayan foothills behind, conveys care and long-term support, premium service vibe.

---

## Production notes
- **Aspect ratios:** generate heroes at the wide ratios (16:9 / 21:9) for full-bleed sections; use 1:1 / 4:5 for cards and mobile.
- **Format for web:** export as WebP/AVIF, compress, and lazy-load (protects mobile Core Web Vitals / SEO).
- **Consistency:** lock one lighting mood (golden-hour) and one color grade across the set.
- **Tool tweaks:** for **Midjourney v6** add `--ar 16:9 --style raw --v 6`; for **Flux**, drop the `--` flags and keep the descriptive prose; for **DALL·E 3**, write as a single flowing sentence and emphasize "photorealistic corporate photograph."
- **Replace placeholders:** these images replace the current emoji/gradient placeholders in the hero `.hero__art`, `.split__visual`, and card icons.
