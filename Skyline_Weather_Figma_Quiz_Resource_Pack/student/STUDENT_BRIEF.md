# Figma Practical: Skyline Weather

## Challenge
Design a **medium-fidelity, clickable mobile weather prototype** for a traveler checking city weather in New York. Use the supplied weather data and asset folder. Your screen layouts must be your own; the teacher reference is not part of the student folder.

## User goal
A traveler wants to check today’s conditions and decide what the weather will be like later in the day. They should be able to open the hourly forecast and return to today’s overview.

## Build these screens/states
1. **Today** — show New York’s current weather, high/low, and a concise weather summary. Include a clear route to the hourly forecast.
2. **Hourly Forecast** — show all four forecast entries with time, condition, temperature, and precipitation chance. Provide a clear way back to Today.
3. **Navigation menu overlay** — open it from the menu icon and provide a visible close action. At minimum, Today and Hourly Forecast must be identifiable options.

## Interactions
- Today → Hourly Forecast using the “View hourly forecast” action or equivalent.
- Hourly Forecast → Today using a back or Today action.
- Menu icon opens the menu overlay; close control returns to the underlying screen.
- Add one simple, purposeful animation: use a brief **Move in** or **Dissolve** transition for the forecast screen (about 250–350 ms). The menu may use a short slide-in.

## Visual requirements
- Mobile frame: **390 × 844 px**.
- Typeface: **Inter**. If unavailable, use Arial. Apply the type scale in `DESIGN_SPEC.md`.
- Use the palette’s exact HEX values. Use the provided weather illustrations/backgrounds where they fit.
- Keep spacing, corner radii, buttons, and navigation consistent across screens.
- Make text readable over photos; use a dark translucent overlay behind white text when needed.
- This is medium fidelity: use real labels, weather data, iconography, and a consistent visual system. Don’t spend time on decorative polish or detailed animation.

## Submit
Submit a shareable Figma prototype link. Name the page and frames clearly. Start the prototype on Today. Test all three interactions before submitting.
