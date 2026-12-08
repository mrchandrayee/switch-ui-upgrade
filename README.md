# Switch UI Upgrade

A responsive, runnable recreation of the uploaded video showing Basic Switch and Premium Switch toggle controls.

## Run
No build tools or dependencies required.

```bash
python3 -m http.server 8000
```
Open http://localhost:8000

## Included
- Basic 70×36px switch with grey/green track and sliding thumb
- Premium 90×44px switch with gradient track, ON/OFF labels and animated thumb
- Both controls are functional using native HTML checkbox inputs
- Keyboard focus styles, responsive layout and reduced-motion support
- HTML and CSS only; no JavaScript or backend required

## Source extraction note
The video shows these visible CSS declarations clearly:
- `.basic-switch`: width 70px, height 36px, background `#d1d5db`, border-radius 50px, relative positioning, block display, pointer cursor and `.3s` transition
- `.premium-switch`: width 90px, height 44px, pointer cursor and 60px border radius
- Premium track gradient: `linear-gradient(135deg, #374151, #4b5563)`
- Premium shadow: `0 10px 25px rgba(0,0,0,.15), inset 0 2px 8px rgba(255,255,255,.12)`

Some source-panel text is too small to read precisely. The project is a complete runnable reconstruction of the visible UI, not a byte-for-byte transcription of every original source line.
