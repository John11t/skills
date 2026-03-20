---
name: surf-scuba-weather
description: "Get surf, scuba, and marine conditions for a given location. Provides surf conditions (wave height, period, direction), water temperature, and water visibility when available. Use when: user asks about surfing, scuba diving, or marine conditions for a specific spot. NOT for: general weather forecasts (use weather skill), historical ocean data, or detailed marine analytics. May require API keys for specialized services."
metadata: { "openclaw": { "emoji": "🌊", "requires": { "bins": ["curl"] } } }
---

# Surf Scuba Weather Skill

Get surf, scuba, and marine conditions for coastal locations.

## When to Use

✅ **USE this skill when:**

- "What's the surf like at [beach]?"
- "Is it good for scuba diving at [location] today?"
- "Water temperature and visibility for [spot]"
- "Surf forecast for the week at [beach]"
- "Marine conditions for diving or snorkeling"

## When NOT to Use

❌ **DON'T use this skill when:**

- General weather forecasts → use the weather skill
- Historical ocean data → use specialized marine archives
- Detailed wave modeling or tide charts → use dedicated tide/surf APIs
- Aviation weather → use METAR/TAF sources

## Location

Always include a beach name, coastal city, or specific surf spot in your query. For best results, use known surf spot names or coordinates.

## Data Sources

This skill can query multiple sources depending on availability and configuration:

- **wttr.in**: Provides basic marine information for some coastal areas (water temperature, wind, waves) via the familiar wttr.in interface.
- **Open-Meteo Marine API**: Offers wave height, wave period, wave direction, sea surface temperature, and more for global locations.
- **Magicseaweed / Surfline APIs**: Require API keys for detailed surf reports (if configured).
- **NOAA / Buoy data**: Provides real-time buoy measurements for water temperature, wave height, etc. (US coastal waters).

## Commands

### Current Marine Conditions (via wttr.in)

```bash
# One-line summary with marine info
curl "wttr.in/[location]?format=3"

# Detailed current conditions
curl "wttr.in/[location]?0"

# Specific spot
curl "wttr.in/[beach+name]?format=3"
```

### Marine Forecast (via Open-Meteo)

```bash
# Get marine forecast for latitude/longitude
# Example: https://api.open-meteo.com/v1/forecast?latitude=35.0&longitude=-120.0&hourly=wave_height,wave_direction,wave_period,sea_surface_temperature&timezone=auto
```

### Format Options (wttr.in)

```bash
# Custom format for marine data
curl "wttr.in/[location]?format=%l:+%t+%c+%w+%m"
```

## Quick Responses

**"What's the surf like at [beach]?"**

```bash
curl -s "wttr.in/[beach]?format=%l:+%c+%t+(feels+like+%f),+%w+wind,+%h+humidity"
```

**"Water temperature and visibility?"**

```bash
# Note: Visibility may not be available from all sources; wttr.in does not provide visibility.
# For visibility, consider specialized services or local reports.
curl -s "wttr.in/[location]?format=%l:+%t+%m"
```

**"Surf forecast for the next 3 days"**

```bash
curl "wttr.in/[location]"
```

## Notes

- No API key needed for basic wttr.in and Open-Meteo marine endpoints.
- Rate limited; don't spam requests.
- Works for most global coastal locations.
- For advanced surf reports (wave quality, wind swell, etc.), consider configuring API keys for Magicseaweed or Surfline.
- Water visibility is often not available from public APIs; may require local knowledge or paid services.

## Example Use Cases

1. Check if it's good for scuba diving in Cozumel: Query water temperature and visibility (if available).
2. Decide where to surf today: Compare wave height and period at nearby beaches.
3. Plan a snorkeling trip: Look for calm seas and good water clarity.

---

**Next Steps for Enhancement:**

- Add scripts to query Open-Meteo marine API directly.
- Include references for API documentation and example responses.
- Add assets like icons or templates for reports.
- Configure API keys for premium surf services if desired.

