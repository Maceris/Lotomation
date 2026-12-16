---
status: implemented
---

# Weather

A simple weather system: clouds come and go, it rains for a while and clears again, snow falls instead of rain where it is cold, and storms bring strong wind, big waves and heavy snowfall. The wind turns slowly. Everything is a pure function of the world's seed and clock, so the server and every client work out the same weather without sending it every tick.

# The Model

The weather has one driving number, **storminess**, from 0 (clear) to 1 (a storm), which drifts with time. Everything else follows from it.

- **Storminess** is two layers of smooth value noise over the world's ticks: a slow one with a period of 18000 ticks (most of a day) and a quick one of 6000 ticks, mixed 70/30. The mix is stretched about its middle by 1.6 and clamped, so clear days and wet spells both stay a while.
- **Cloud cover** rises from 5% to full between storminess 0.2 and 0.8.
- **Precipitation** rises from none to full between 0.74 and 0.86. Rain therefore falls about a fifth of the time, in spells of about ten to fifteen thousand ticks (eight to twelve real minutes).
- **Storm** rises from 0 to 1 between 0.9 and 0.98, about 6% of the time.
- **Wind speed** is 2 m/s, plus 6 m/s times storminess, plus 12 m/s times storm: a breeze on a clear day, about 20 m/s in a storm.
- **Wind direction** is its own slow noise over 72000 ticks (three days), turning up to two full turns, so it backs and veers over days.

The weather has its own seed, hashed from the world's seed, so the weather never repeats a noise the terrain uses.

## Where It Rains or Snows

The weather is the same over the whole world; what falls from it depends on the climate where you are, read from the biome:

- **Snowy biomes** are those whose temperature range lies wholly at or below -0.3 (alpine meadow, taiga, tundra, snowy peaks). Precipitation falls as snow.
- **Dry biomes** are those whose precipitation range lies wholly at or below -0.35 (desert, salt flat). Nothing falls, though the clouds still pass over.
- **Everywhere else** it rains.

The server works these sets out from the world type's biomes and sends them to each client with the weather. A client uses the biome at the camera's position.

# Forcing It

`/weather [clear | cloudy | rain | storm] [length]` holds the weather at a storminess (0.1, 0.6, 0.82 or 1) for a length of world time: ticks, hours (`6h`) or days (`2d`), a day by default. It blends in from the natural weather and back out over 600 ticks (30 seconds); forcing new weather over forced weather replaces it at once, without a blend. `/weather natural` ends it, and `/weather` alone reports the weather now: its kind, cloud cover, and the wind's speed and the compass point it comes from (north is -z, east is +x). It needs the `lotomation.command.weather` permission, which operators have.

The forced weather is the only weather state that is saved, in the world's `world.kvt` under `weather` (see [Save File Format](../User%20Data/Save%20File%20Format.md#worldkvt)). The rest comes back from the seed and the clock.

# Networking

A client gets the weather's seed, any forced weather and the climate sets when it joins, and again whenever a command changes them (the `WeatherUpdate` request). It works out the conditions itself every frame from the world clock it already keeps in step with the server.

# What It Drives

- **Clouds:** the renderer's volumetric clouds take their cover, their drift (twice the wind near the ground, as winds aloft are stronger), and in rain and storms a lower base, taller tops and denser cloud. Light needs nothing extra: the clouds shade the sun and the sky, so overcast days are dimmer and storms darker, at every graphics quality.
- **Rain and snow** fall from a particle emitter that follows the camera, as hard as the precipitation says. Rain slants with the wind; snow drifts with it.
- **Waves:** the wind's speed and direction set every water body's waves, each keeping its own fetch, and a storm raises a swell of up to 4 m on the open sea (see [Water](../Rendering/Water.md#sea-state)).
- **Snow on the ground** builds up while snow falls (see [Snow](Snow.md#snowfall)), and footprints in it fill in faster while it snows.

# Not Built Yet

- **Regional weather:** fronts that move across the world, so it can rain in one valley and be clear over the next. Today the weather is one state for the whole world; only what falls differs by biome.
- **Temperature and seasons:** a day and year cycle that moves snowlines, and snow that melts in the warm.
- **Gameplay:** lightning, rain putting out fires, crops and machines that care about the weather, and wind that pushes players or items.
- **Sound:** rain, wind and thunder.
- **Puddles and wet surfaces:** the renderer would need wetness on materials.
