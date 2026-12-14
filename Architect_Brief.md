# Architect Brief: Early-Stage Design Recommendations for Energy Efficiency
**To:** Architecture & Design Team  
**From:** Data Science & Building Performance Modeling  
**Subject:** Actionable Guidelines to Minimize Heating & Cooling Loads Before Detailed Simulation

---

## 1. Prioritize Building Compactness (`Relative_Compactness` & `Surface_Area`)
- **Recommendation:** Maximize **Relative Compactness** (favoring compact, cubic, or low-aspect-ratio massing over sprawling, fragmented footprints).
- **Why:** Envelope geometry (`Relative_Compactness`, `Overall_Height`, `Surface_Area`, `Roof_Area`) is the #1 driver of both heating and cooling energy demand. A compact form minimizes the exterior surface area exposed to ambient temperature swings, cutting conductive heat loss in winter and heat gain in summer.

## 2. Optimize Glazing Area (`Glazing_Area`) for Climate Balance
- **Recommendation:** Keep **Glazing Area** moderate (10%–25% of floor area) rather than 40% unless high-performance triple glazing or external shading is specified.
- **Why:** While windows provide daylighting, increasing glazing from 10% to 40% sharply increases **Cooling Load** due to solar heat gain, and increases **Heating Load** due to lower thermal resistance compared to insulated walls.

## 3. Control Glazing Distribution (`Glazing_Area_Distribution`) & Orientation
- **Recommendation:** Avoid concentrating large glazed areas on **West** and **South-West** facades in cooling-dominated climates; use **uniform** or **North/South** balanced distributions with horizontal overhangs on South facades.
- **Why:** `Orientation` alone has minimal impact on heating, but `Glazing_Area_Distribution` measurably affects cooling peaks when afternoon sun hits unshaded West-facing glass.

## 4. Manage Roof Area & Building Height Trade-offs
- **Recommendation:** When increasing building height (`Overall_Height`), pair it with a smaller roof footprint (`Roof_Area`) and high roof insulation (R-value).
- **Why:** Taller, two-story massing increases total conditioned volume and wall exposure, which must be offset by compact footprints and high-performance envelope assemblies.

---

## Summary Checklist for Schematic Design
| Design Lever | Target Action | Primary Benefit |
|---|---|---|
| **Massing / Form** | Increase Relative Compactness | Reduces both Heating & Cooling |
| **Window-to-Wall Ratio** | Cap Glazing Area at 10%–25% | Prevents Cooling spikes |
| **Facade Shading** | Shade West/South glazing | Lowers peak Cooling Load |
| **Roof Design** | Minimize Roof Area; insulate well | Cuts conductive losses |
