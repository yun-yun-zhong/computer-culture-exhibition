# AGENTS.md
## Project Overview
This is an offline large-screen exhibition project for Computer Culture Museum. It introduces the history of computer development, designed for long-distance viewing in exhibition halls. The style should be steady and clear.

## Directory Structure
- `assets/`: Images, static resources, photos of old devices, icons
- `docs/`: Reference documents, copy materials, historical records
- `src/`: Page source code, styles and interaction logic
- `README.md`: Project introduction
- `AGENTS.md`: Work rules for AI agents (this file)

## Technical Rules
- No `package.json` or git repository. This is a static display project.
- Prefer static pages for new content. Keep it lightweight; avoid heavy frameworks.
- Follow the existing code structure to maintain consistency before making changes.
- Preview directly in a browser after saving. No complex build commands required.

## Visual Guidelines (Exhibition Priority)
- Overall style: Retro computer aesthetic, academic and restrained. No cartoonish, flashy or cyberpunk neon effects.
- Color palette: Primary dark blue `#102035`, accent amber `#c89b50`, body text light gray `#e2e2e2`.
- Animation: Only use gentle fade-in and smooth transitions. No flashing, bouncing, shaking or aggressive motion effects.
- Typography: Use larger font sizes for readability on large screens from far away. Keep loose line spacing and avoid dense text blocks.
- Images: Prioritize real photos of vintage computers. Do not generate anime-style illustrations or exaggerated special-effect images.
- Layout: Clean and well-organized with clear sections. Avoid messy overlapping elements.

## Scope & Boundaries
✅ Allowed:
- Add or modify display pages and styles inside `src`
- Adjust text content, layout and image references
- Implement simple, gentle interactions

⚠️ Ask for confirmation first:
- Add external resources or import new JS / CSS libraries
- Replace original images in `assets` or change the main exhibition visual

🚫 Forbidden:
- Add high-saturation glowing, flashing or pop-up effects
- Change the overall color scheme and exhibition style arbitrarily
- Delete existing historical images and materials in `docs` and `assets`
- Write complex backend or server-side code

## Delivery Standard
After modifications, briefly explain what was changed and whether the preview meets the large-screen exhibition requirements.