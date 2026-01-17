# FluxCodexVertex Editor API Docs

## Creating project

1) Clone engine from `https://github.com/zlatnaspirala/matrix-engine-wgpu` (Must be from source no support for npm i matrix-engine-wgpu).
2) Run `npm i` intro root folder also in `src/tools/editor/backend/`
3) Run `npm run editorx`
4) Run local any web server (like xampp) Go to `https://localhost/PATH_TO_ENGINE./public/`
   or if you wanna web server from engine with `npm run hosts` and navigate to `http://127.0.0.1:3000/matrix-engine.html`
5) Editor is visible on startup if you hide editor after that Pressing F4 to make editor visible again.

## Nodes list:

## onLoad

- Multiply usage

<img width="942" height="586" alt="onLoad" src="https://github.com/user-attachments/assets/6daf37a2-e747-406e-9fff-e5ebee7f4ca8" />

## onDraw
- Called every frame if skip is 0.

<img width="961" height="448" alt="onDraw" src="https://github.com/user-attachments/assets/9d36849d-7da8-4a62-8fe0-02387bcf5408" />

## onKey
 - Keyboard event hook

<img width="891" height="920" alt="onKey" src="https://github.com/user-attachments/assets/2a626264-3421-48f7-8894-331fb02d9481" />


## Oscillator

<pre>
Regime string        |     Behavior
      --             |       --
"pingpong" (default) | min → max → min
"onlyFromMinToMax"   | min → max → jump to min
"fromMaxToMin"       | max → min → jump to max
"springCenter"       | damped spring toward center
"oneShot"            | min → max → stop
</pre>

<img width="1072" height="623" alt="osc" src="https://github.com/user-attachments/assets/8ca95031-0edc-4ab8-a810-dc4b8bbf7080" />


## How to use node "getSubObject"
Most usefull node for operationg with objects also with arrays.
In path enter object path keys. Use backspace key to clear if any string is present and automatic output
pins will be generated. If final point is array then node will generate all items like seprated pins.

<img  alt="getSubObject" src="https://github.com/user-attachments/assets/cdaf221b-e8ba-4fac-94b5-d4ff7ae33a20" />


## How to use fetch, getArray and forEach nodes

<img  alt="visual-scripting-fetch" src="https://github.com/user-attachments/assets/f83d74cc-3cf2-465a-be5c-7c3bab1b6727" />
