# Christmas Tree ASCII

A rotating 3D Christmas scene drawn entirely with ASCII characters. Plain HTML, CSS and JavaScript in a single file.

The scene has a decorated tree, presents, falling snow and a girl in a reindeer sweater walking her apricot poodle, who wears a leopard print sweater. Two dog bones lie in the snow. The title says "Srećna Nova godina", which is Serbian for "Happy New Year".

## Run it

Download `christmas-tree-ascii.html` and open it in your browser. There is nothing to install or build.

## Controls

- Drag to rotate and tilt
- Scroll or pinch to zoom
- When zoomed in, drag to move around and Shift + drag to rotate
- Double-click to reset the zoom

The buttons below the scene pause the animation, change its speed, toggle snow and lights, and switch to a green terminal look.

## How it works

The scene is a small 3D renderer that draws characters instead of pixels.
When the page loads, every object (the tree, presents, star, girl and poodle) is built once from simple shapes such as cones, ellipsoids, tubes and boxes, and stored as a cloud of a few hundred thousand points, each with a position, a surface direction (normal) and a material.
On every frame those points are rotated around the vertical axis, tilted slightly toward the viewer and projected with perspective onto a 148 × 90 character grid, with the horizontal scale stretched because characters are taller than they are wide.
Points facing away from the camera are skipped, and a z-buffer keeps only the closest point in each cell, so objects correctly hide whatever is behind them. For each visible point, the dot product of its normal and a fixed light direction gives its brightness, which picks a character from a ramp running from `.` to `@` and a lighter or darker shade of the color, with extra highlights on shiny surfaces and separate character sets or patterns for fur, hair and knitwear.
Moving details such as snow, blinking lights, the leash and the star's rays are added on top, then the grid is written into a `<pre>` element with neighboring characters of the same color grouped together, and `requestAnimationFrame` repeats the whole process to animate it.

Inspired by Andy Sloane's [Donut math: how donut.c works](https://www.a1k0n.net/2011/07/20/donut-math.html).

## Image
<img width="823" height="735" alt="image" src="https://github.com/user-attachments/assets/99f07764-ce61-4026-8da5-5d80eb0ce355" />

## Video below
<p align="center">
https://github.com/user-attachments/assets/ded18057-0fc0-408b-9f54-07b8d3b3ca9c
</p>


