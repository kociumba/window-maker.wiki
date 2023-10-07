# Usage

we will need to install and import the package so:

`npm i window-maker` and `import { WindowConstructor } form 'window-maker'`

---

then we need to use the component properly (this only allows the content within it to become interactive, on it's own this is nothing)

the component needs an element that will be moved and one element that will serve as the draggable zone of the window 

typically the "drag zone" should be inside the moved zone but feel free to experiment

---
# Examples

```html
<WindowConstructor>
    <div id="window-body">
        <div id="window-head" />
    </div>
</WindowConstructor>
```
^ this is the bear minimum to get a draggable window element up and running

the way `WindowConstructor` knows what should be moved and when is through the class names 

so `window-body` and `window-head` are very important 

it's good to remember that when there are more than one `WindowConstructor`'s you still only need to use the `window-body` and `window-head` id's because the component will number them accordingly and handle them separately

this is also why it's important to not use these id's for custom scripting because they will be exchanged for custom numbered ones at runtime

also a pretty importan thing is that the `window-body` get styles applied to it for the movement to be possible 

the styles applied are  basically this:

```css
.window-body {
    position: absolute;
    top: 0;
    left: 0;
}
```