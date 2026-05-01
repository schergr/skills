---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, artifacts, posters, or applications (examples include websites, landing pages, dashboards, React components, HTML/CSS layouts, or when styling/beautifying any web UI). Generates creative, polished code and UI design that avoids generic AI aesthetics.
license: Complete terms in LICENSE.txt
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.

The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. There are so many flavors to choose from. Use these for inspiration but design one that is true to the aesthetic direction.
- **Constraints**: Technical requirements (framework, performance, accessibility).
- **Differentiation**: What makes this UNFORGETTABLE? What's the one thing someone will remember?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work - the key is intentionality, not intensity.

Then implement working code (HTML/CSS/JS, React, Vue, etc.) that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail

## UX Best Practices

Use the Laws of UX as practical checks while designing, especially when the interface supports real workflows rather than a purely expressive landing page.

- **Reduce decision effort**: Keep primary choices few, obvious, and ordered by importance. Apply Hick's Law and Choice Overload by collapsing advanced or rare options into menus, drawers, filters, or progressive disclosure instead of exposing every control at once.
- **Group related information**: Use proximity, common region, similarity, and uniform connectedness to make relationships obvious without explanatory text. Controls that affect the same object should sit near it; unrelated controls need visible separation.
- **Respect working memory**: Chunk dense information into meaningful sections and keep step-by-step tasks externally visible with labels, state, breadcrumbs, or progress indicators. Do not require users to remember prior values, hidden settings, or offscreen context.
- **Use familiar interaction models**: Jakob's Law and mental models matter more than novelty for core tasks. Navigation, search, forms, tables, filters, destructive actions, and settings should behave like experienced users expect unless there is a strong product-specific reason.
- **Optimize target size and placement**: Apply Fitts's Law by making frequent and important actions large enough, close to the user's focus, and easy to hit on touch screens. Avoid tiny icon-only controls for primary actions unless the icon is universally recognizable and has a tooltip or accessible label.
- **Keep feedback fast and continuous**: Respect the Doherty Threshold by making interactions feel immediate. Show pressed, loading, success, empty, error, and disabled states; use optimistic feedback where appropriate; use skeletons or progress affordances for slower work.
- **Guide attention deliberately**: Use selective attention and the Von Restorff Effect sparingly to make the next best action, current status, or critical exception stand out. If everything is visually loud, nothing is.
- **Prioritize beginnings, endings, and progress**: Use the Serial Position Effect, Goal-Gradient Effect, Zeigarnik Effect, and Peak-End Rule by making first-run states clear, progress visible, completion satisfying, and unfinished work recoverable.
- **Handle complexity honestly**: Apply Occam's Razor and Tesler's Law together. Remove accidental complexity, but do not hide necessary complexity so deeply that expert users lose control; graduate advanced workflows into well-labeled secondary surfaces.
- **Be forgiving at boundaries**: Follow Postel's Law in forms and inputs. Accept common variants, preserve user-entered data across errors, make validation specific and actionable, and avoid punishing harmless formatting differences.
- **Design for active users**: The Paradox of the Active User means people try the interface before reading instructions. Make the first useful action discoverable, offer contextual help at the moment of need, and avoid relying on visible explanatory copy as the primary usability mechanism.
- **Use aesthetics to support usability**: The Aesthetic-Usability Effect can increase confidence, but polish must reinforce clarity. Visual flourishes cannot compensate for unclear hierarchy, missing states, inaccessible controls, or broken workflows.

## Frontend Aesthetics Guidelines

Focus on:
- **Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics; unexpected, characterful font choices. Pair a distinctive display font with a refined body font.
- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- **Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise.
- **Spatial Composition**: Unexpected layouts. Asymmetry. Overlap. Diagonal flow. Grid-breaking elements. Generous negative space OR controlled density.
- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to solid colors. Add contextual effects and textures that match the overall aesthetic. Apply creative forms like gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, and grain overlays.

NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices (Space Grotesk, for example) across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well.

Remember: Claude is capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision.
