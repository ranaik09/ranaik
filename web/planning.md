# Creative Portfolio Website — Planning

## Creative direction: The Signal Coast

Build a distinctive portfolio that blends the coastal landscape of Kumta with the precision of test-and-measurement engineering. Use a deep ocean-blue canvas, warm sand accents, and a bright signal-lime highlight. Pair a clean, highly readable sans serif with a restrained monospace for technical labels.

## Page concept

- **Opening / hero:** A bold introduction with the weekday engineer / weekend educator tagline. A small animated signal trace travels from a stylized Kumta coastline toward a Bengaluru city marker, connecting the two places without competing with the introduction.
- **What I do:** Four editorial cards for systems and driver engineering, teaching, Christ IoT Explorer, and small-business digital support. Use simple line illustrations and short summaries rather than generic stock imagery.
- **Hardware-driver journey:** A visual 15 → 78+ progression presented as a responsive constellation of driver nodes. Keep the numbers and explanation readable without requiring animation.
- **Teaching and projects:** A hands-on “lab notebook” section with project entries, wiring or pinout previews, and clear links to learning resources.
- **Toolbox:** Organize skills into hardware, web, and AI/automation groups as compact labeled chips, not proficiency bars.
- **Philosophy / contact:** Close with the practical-engineering quote and prominent portfolio, LinkedIn, and email actions.

## Interaction ideas

- Let the signal trace subtly respond to scroll position, while keeping all key information visible when motion is disabled.
- Give project cards a small “schematic reveal” on hover or keyboard focus; the same details should remain available on touch screens.
- Offer a compact light/dark theme switch, with the coastal palette adapted for contrast in both themes.

## UX and implementation principles

- Design mobile-first and keep the page fast, semantic, and accessible.
- Respect `prefers-reduced-motion`, provide visible keyboard focus, and maintain strong text contrast.
- Use lightweight SVG illustrations and CSS effects rather than a heavy 3D scene.
- Keep each section scannable, with clear calls to action and no interaction required to read the content.
