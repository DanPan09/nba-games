# Sounds

Real audio files here replace the built-in synthesized effects. The game
fetches `sounds/<name>.mp3` and falls back to the synth if a file is missing.

| File | When it plays |
| --- | --- |
| `dribble.mp3` | Ball hits the ground / each dribble bounce (volume follows impact speed) |
| `brick.mp3` | Ball hits the rim (volume follows impact speed) |
| `swish.mp3` | Ball goes through the net |
| `whistle.mp3` | Out of bounds, shot clock violation, or after the 3-2-1 countdown |
| `menu1.mp3` .. `menu4.mp3` | Menu music, looped in order |

A `bounce` fallback also exists for the synth. Keep effects short and fairly
quiet - the volume sliders in Settings control the mix.
