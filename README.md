# Guitar Fretboard

A standalone, interactive guitar scale explorer built with HTML, CSS, JavaScript and SVG. No dependencies, installation or internet connection required.

## Use it

[Open the live fretboard](https://steady-focus.github.io/guitar-fretboard/).

Download `guitar-fretboard.html` and open it in your browser.

- Choose a root note and one of 13 scales or modes.
- See every root in gold and the other scale notes in teal across all octaves in the displayed fret range.
- Switch between note names and scale degrees, and between 12 and 24 frets.
- View degree formulas, step patterns and semitone offsets.
- Click a fretboard position to inspect its note, sounding octave and scale degree.
- Use Tab to enter the fretboard, arrow keys to move, and Enter or Space to select.

Standard tuning: E A D G B E, with the high E string at the top. Melodic minor uses the jazz form in both directions.

## Included scales

Major (Ionian), Natural Minor (Aeolian), Minor Pentatonic, Major Pentatonic, Blues, Dorian, Phrygian, Lydian, Mixolydian, Locrian, Harmonic Minor, Melodic Minor and Phrygian Dominant.

## Code

All styling and commented JavaScript are embedded in the HTML file. The SVG fretboard is generated from semitone intervals and scale-degree formulas, with key-aware note spelling and keyboard navigation.
