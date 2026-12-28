# Flowlines

Flowlines is a Blender add-on that paints directions onto a mesh. You set them with a brush, or with lines you can change later. Use them for scales, brush strokes, wood grain, brushed metal, fabric, or anything else that runs one way along a surface.

- Paint directions with brushes, or draw vector lines that stay editable
- Work out directions from the shape with one button
- Show the model in painted brush strokes, and bake them into a texture
- Use the directions in your own Blender materials with a ready node
- Use them in Geometry Nodes to scatter or turn things along the surface
- Take them to Unreal Engine

Made by Christopher Ionescu. Needs Blender 5.0 or later.

<img src="images/brush.jpg" alt="A barrel in Blender covered in short lines. In the middle they have been combed diagonally." width="800">

*Short lines show the directions. Here the brush has combed the middle of the barrel.*

## Contents

[Install](#install) · [First steps](#first-steps) · [Mouse and keys](#mouse-and-keys) · [Brushes](#brushes) · [Vector lines](#vector-lines) · [Pieces and layers](#pieces-and-layers) · [Symmetry](#symmetry) · [Large triangles](#large-triangles) · [Painted look](#painted-look) · [Your own materials](#your-own-materials) · [Geometry Nodes](#geometry-nodes) · [Bake and export](#bake-and-export) · [Unreal Engine](#unreal-engine) · [If something looks wrong](#if-something-looks-wrong) · [License](#license)

## Install

1. In Blender, open **Edit > Preferences > Add-ons**.
2. Open the small arrow menu at the top right and choose **Install from Disk**.
3. Pick the Flowlines zip file. Do not unpack it.

To update, install the newer version the same way.

## First steps

1. Select a mesh in Object Mode and press **Flowlines** beside the menus of the 3D view.
2. Press N and open the **Flowlines** tab to see the settings.
3. Press **Auto Calculate** for a first result. It replaces what is there, so use it before you paint.
4. Drag over the model. The short lines turn the way you drag.
5. Press Esc to leave.

**Whole Model** gives everything one simple direction instead, such as **Up and Down** or **Level**.

> [!NOTE]
> Flowlines uses the alpha of the vertex colors. If yours already holds something, keep a copy of the model. The colors themselves do not change.

## Mouse and keys

The question mark at the top of the panel shows these too.

| Brush | |
|---|---|
| Drag | Paint |
| Shift + drag | Smooth |
| Ctrl + click | Take the angle from the surface |
| F, Shift F | Size, strength |
| [ and ] | Smaller, larger |

| Vector lines | |
|---|---|
| Drag | Draw a line. End at the start to close it to a loop |
| Click a line | Select it |
| Drag a point or the line | Change its shape |
| G | Move the line |
| F, Shift F | Size, strength |
| X | Delete the point under the pointer, or else the line |

| Both | |
|---|---|
| Right-click | Work only on this piece |
| Shift + right-click | Add a piece, or take it out |
| A, Alt A, Ctrl I | All pieces, none, the others |
| Esc | Leave Flowlines |

## Brushes

Click the picture in the panel to choose a brush.

| Brush | What it does |
|---|---|
| Comb, Fine Comb, Soft Comb | Turn the lines the way you drag |
| Flat Brush, Bristles, Dry Brush, Splatter | Comb with a shaped tip |
| Smooth | Evens out the lines |
| Angle | Sets one angle. 0 is level, 90 is upright |
| Swirl, Fan | Circles round the place you click, or straight out from it |
| Ruffle | Makes the lines waver |
| Detail | Changes the triangles. See [Large triangles](#large-triangles) |

The settings that help most:

- **Strength** is how far one stroke turns the lines. At 0.5 they stop halfway. **Build Up** lets them go further with every pass.
- **Max Angle** stops the brush at edges.
- **Depth** spares what lies in front or behind, such as other leaves.

The folder button loads a picture as a brush tip. The plus saves the current settings as a brush of your own. The arrow menu opens the folder with your brushes. Copy them before you uninstall Flowlines, because Blender may delete that folder.

## Vector lines

A vector line is a stroke you can still change. Switch from **Brush** to **Vector Lines** and draw on the model.

<img src="images/line.jpg" alt="A closed orange loop with white points on the barrel. The short lines around it follow the loop." width="800">

*A closed loop. The thin lines beside it show how far it reaches.*

- Lines lie over what you paint. Hide or delete a line, and your painting is there again.
- Where lines cross, the one further down the list wins.
- **Turn into Painted Strokes**, in the arrow menu, makes a line permanent.

Edges of the model can guide the directions too:

1. In **Vector Lines**, press **Select Edges**.
2. Select the edges. Alt + click takes a whole loop.
3. Press **Turn On Vector Influence**.

## Pieces and layers

Right-click a loose piece, such as one ring of a barrel, and only that piece can change. Shift + right-click adds more. Press A to go back to everything.

<img src="images/piece.jpg" alt="The barrel in plain grey. Only one ring shows its lines." width="800">

*Only one ring is selected. Everything else is safe.*

- A line drawn on selected pieces stays on them for good.
- **Connected Only** keeps a line on the pieces it runs over, without a selection.
- A layer is a selection with a name. Click it to select its pieces again.

## Symmetry

- **Mirror** does the same on the other side.
- **Repeat** does it several times around an axis, such as 12 times around a barrel.
- **+X to −X** and the other buttons copy one half onto the other, once.

With a vector line selected, Mirror and Repeat belong to that line.

## Large triangles

Small strokes need small triangles. The brush circle turns orange where the triangles are too large. Press **Use Detail Brush**, go over the place once, then pick your brush again.

## Painted look

**Show Painted Look** covers the model in brush strokes that follow your directions. **Show Old Materials** brings your own materials back. They are never changed.

<img src="images/look.jpg" alt="The barrel with painted wood and iron." width="800">

*The painted look on the barrel.*

- **Presets** has six ready looks. The plus saves your own.
- The picture under **Stroke** chooses the shape of a stroke. The folder button loads your own.
- Each material takes its base color **From Material**, from the **Vertex Colors**, or as your **Own Color**.
- **Stroke Colors** adds up to eight colors over the base.

<img src="images/colors.jpg" alt="The barrel in bright strokes of orange, yellow, green and blue." width="450">

*Own stroke colors.*

The look adds a sun lamp if there is none, and sets the view transform to Standard. It works best in the 3D view and EEVEE.

## Your own materials

The node **Flowlines Direction** gives the painted directions to any Blender material. It follows while you paint.

<img src="images/metal.jpg" alt="A metal disc with highlights that run out from the center like rays." width="450">

*Brushed metal in Cycles, with directions in circles.*

1. Open **Your Materials** in the panel and press **Add Direction Node**, or choose a material from the list. In the Shader Editor you find the node at the end of the **Add** menu.
2. Connect it. Nothing is connected for you.

**Direction** is the direction in the scene. **Object Direction** is the same in the model's own space.

For brushed metal, connect **Direction** to **Tangent** of the Principled BSDF. Set **Metallic** to 1, raise **Anisotropic**, and render with Cycles.

## Geometry Nodes

The node **Flowlines** gives the painted directions to Geometry Nodes. Use it to scatter, turn or bend things along them: scales, shingles, feathers, grass, planks. They follow while you paint.

<img src="images/scales.jpg" alt="A ball covered in teal scales. In the middle a band of scales has been combed to the side." width="800">

*Scales on a ball. The brush has combed a band to the side, and the scales turn with it.*

To scatter an object along the directions:

1. Paint your model with Flowlines. Give it a **Geometry Nodes** modifier and press **New**.
2. Add **Distribute Points on Faces**, **Instance on Points**, and **Flowlines** from the end of the **Add** menu.
3. Connect them:

   | From | To |
   |---|---|
   | Group Input, **Geometry** | Distribute Points on Faces, **Mesh** |
   | Distribute Points on Faces, **Points** | Instance on Points, **Points** |
   | Distribute Points on Faces, **Normal** | Flowlines, **Normal** |
   | Flowlines, **Rotation** | Instance on Points, **Rotation** |
   | Instance on Points, **Instances** | Group Output, **Geometry** |

4. Drag your object from the Outliner into the editor and connect its **Geometry** to **Instance**.

Model the object flat, seen from above: its Y axis follows the direction, and its Z axis stands out of the surface. To see the model under it as well, add **Join Geometry** before the output.

| Output | |
|---|---|
| **Direction** | The direction as a vector, length 1, in the model's own space |
| **Rotation** | Ready for **Instance on Points** |

On scattered points, always connect **Normal**. Everywhere else you can leave it empty.

### Which way it points

A direction points the way you drag the brush, or the way you draw a line. Swirl runs round, Fan runs outward. What you have not combed points down the slope.

- **Display > Arrows** shows it.
- **Whole Model > Flip Direction** turns everything round, or only the selected pieces.
- **Flip** turns a single vector line.

If you comb against what is already there, a seam shows where the two meet. Comb across it to close it. This matters most for Unreal, see [Strokes that turn sideways](#strokes-that-turn-sideways).

## Bake and export

The painted look and the nodes exist only in Blender. To take the look elsewhere, bake it:

1. Turn the sun lamp the way you want it. Light and shadow become part of the texture.
2. Press **Bake Texture** and choose a size. 2048 suits most models. It can take many minutes without a graphics card.
3. A copy named `NAME_baked` appears beside your model, with the texture on it.
4. Press **Save Texture** to write a PNG file.

**Export FBX** and **Export glb** save your model with its directions. The files keep every direction, and which way it points. A glb is the most exact. If your model has several levels of detail, choose FBX: Unreal then makes one mesh of them. If the panel says that the object is turned or stretched, press **Apply and Keep Strokes** first.

## Unreal Engine

There are two ways. The baked texture is the quickest. The material draws the strokes live, so they stay sharp up close and you can change their size and color.

### With the baked texture

1. Bake the look and press **Save Texture**, as above.
2. Select the copy `NAME_baked` and export it with **File > Export > FBX**. Turn on **Selected Objects**.
3. Import the FBX and the PNG into Unreal.
4. Make a material, set its **Shading Model** to **Unlit**, and connect the texture to **Emissive Color**. The light is already in the texture.

### With a material

1. Press **Export FBX** in the Flowlines panel.
2. Import the file into Unreal with **Vertex Color Import Option** set to **Replace**.
3. Make a new material and add these nodes:

   | Node | Settings |
   |---|---|
   | **Vertex Color** | |
   | **Pre-Skinned Local Normal** | |
   | **Local Position** | |
   | **Custom**, named Read | Output type Float 3. Inputs `N` and `Alpha`. One additional output `B`, Float 3 |
   | **Custom**, named Strokes | Output type Float 3. Inputs `P`, `N`, `A`, `B`, `Color`, `Size`, `Length`, `Strength` |
   | **Vertex Interpolator**, three times | |

4. Paste the two pieces of code below into the **Code** field of the Custom nodes.
5. Connect them:

   | From | To |
   |---|---|
   | Pre-Skinned Local Normal | Read `N` |
   | Vertex Color, alpha | Read `Alpha` |
   | Read, first output | Vertex Interpolator, then Strokes `A` |
   | Read `B` | Vertex Interpolator, then Strokes `B` |
   | Pre-Skinned Local Normal | Vertex Interpolator, then Strokes `N` |
   | Local Position | Strokes `P` |
   | Your color or texture | Strokes `Color` |
   | Three Scalar Parameters, value 1 | Strokes `Size`, `Length` and `Strength` |
   | Strokes | **Base Color** |

6. Set **Roughness** to 1, press **Apply**, and put the material on your model.

Size 1 suits a model of about one meter. Use larger values for larger models.

<details>
<summary><b>Code for Read</b></summary>

```hlsl
float3 n = normalize(N * float3(1, -1, 1));
float3 u = abs(n.z) > 0.95 ? float3(1, 0, 0) - n * n.x : float3(-n.y, n.x, 0);
u = normalize(u);
float angle = radians(Alpha * 360 - 45);
float3 d = cos(angle) * u + sin(angle) * cross(n, u);
d *= float3(1, -1, 1);
B = d.xxy * d.yzz;
return d * d;
```

</details>

<details>
<summary><b>Code for Strokes</b></summary>

```hlsl
struct FStrokes
{
    float hash2(float2 p) { return frac(sin(dot(p, float2(41.3, 289.1))) * 43758.5); }
    float3 hash3(float3 p) { p = frac(p * float3(.1031, .1030, .0973)); p += dot(p, p.yxz + 33.33); return frac((p.xxy + p.yxx) * p.zyx); }
    float noise2(float2 p)
    {
        float2 i = floor(p), f = p - i; f = f * f * (3 - 2 * f);
        return lerp(lerp(hash2(i), hash2(i + float2(1, 0)), f.x), lerp(hash2(i + float2(0, 1)), hash2(i + float2(1, 1)), f.x), f.y);
    }
    float3 sums(float3 d, float3 o, float3 a) { return float3(d.x * a.x + o.x * a.y + o.y * a.z, o.x * a.x + d.y * a.y + o.z * a.z, o.y * a.x + o.z * a.y + d.z * a.z); }

    void way(float3 p, float3 n, float3 A, float3 B, out float3 a, out float3 bend)
    {
        float3 u = normalize(cross(abs(n.z) < .9 ? float3(0, 0, 1) : float3(1, 0, 0), n)), v = cross(n, u), t = sums(A, B, u);
        float2 q = float2(dot(u, t) - dot(v, sums(A, B, v)), 2 * dot(v, t));
        float k = .5 * atan2(q.y, q.x + 1e-9);
        a = cos(k) * u + sin(k) * v;
        float3 X = ddx(p), Y = ddy(p), M = cross(X, Y);
        float2 g = float2(dot(cross(Y, M), a), dot(cross(M, X), a)) / max(dot(M, M), 1e-30);
        bend = sums(ddx(A) * g.x + ddy(A) * g.y, ddx(B) * g.x + ddy(B) * g.y, a) / max(length(q), .3);
        bend -= a * dot(a, bend);
        bend -= n * dot(n, bend);
    }

    float3 marks(float3 p, float3 n, float3 a, float3 bend, float2 s, float wide, float seed)
    {
        float thin = wide / s.y * 2, cell = sqrt(s.x * s.y / 3.2), turn = dot(bend, cross(n, a)) * cell;
        s /= cell;
        float l = s.x * .5, tight = max(abs(turn) * l / .7, 1), m = min(ceil(s.x * 2) + 1, 48), top = -1;
        turn = clamp(turn, -6 / l, 6 / l);
        float3x3 askew = float3x3(.7239, -.4461, .5262, .6330, .7318, -.2525, -.2724, .5159, .8122);
        n = mul(askew, n); a = mul(askew, a); p = mul(askew, p) / cell + seed * float3(7.31, 3.17, 5.71);
        float3 e = cross(n, a), best = 0;
        float2 on = 0;
        int count = int(m) * 2;
        [loop] for (int i = 0; i < count; i++)
        {
            float f = float(i), side = f < m ? -1 : 1, u = ((f < m ? f : f - m) + .5) / m * s.x - l;
            float3 c = floor(p + a * u + e * (turn * u * u * .5 + side * (abs(u) * .03 + .15))), h = hash3(c);
            float z = frac(h.x * 7.13 + h.y * 3.71 + h.z * 5.37);
            if (z <= top) continue;
            float3 d = p - c - .5 - (h - .5) * .7, o = abs((h - .5) * .7 + n * dot(d, n)), r = frac(h * float3(17.3, 23.9, 31.7));
            float room = (.36 - max(o.x, max(o.y, o.z))) * 16 - 1;
            if (room < -1) continue;
            u = dot(d, a);
            float v = abs((dot(d, e) + turn * u * u * .5 + u * (r.x - .5) * .1) / s.y * 2), x = abs(u) / s.x * 2 / (r.y * .45 + .55) * tight;
            float3 f3 = h * float3(3, 9, 20) + float3(4, 11, 28);
            float hair = dot(cos(v * f3) * (1 - smoothstep(1, 2.8, f3 * thin)), float3(.35, .35, .3));
            if (x < .74 + hair * .26 && v < 1 + sin(x * 7 + h.z * 50) * .07 - x * x * x * .35 && room > hair) { top = z; best = h; on = float2(x, v); }
        }
        if (top < 0 || frac(top * 5.3 + best.x) < .45) return 0;
        return float3((best.x > .45 ? 1 : -1) * (frac(best.x * 9) * .45 + .55), frac(best.y * 7) * 2 - 1, noise2(on * float2(1.6, 7) + float2(best.x * 9, best.y * 31)) - .5);
    }
};
FStrokes S;

float3 p = P * .01, n = normalize(N), a, bend;
S.way(p, n, A, B, a, bend);

float wide = max(length(fwidth(p)), 1e-6);
float2 q = float2(Length, 1) * Size;
float3 large = S.marks(p, n, a, bend, float2(.76, .088) * q, wide, 1) * (1 - smoothstep(.02, .07, wide / Size));
float3 fine = S.marks(p, n, a, bend, float2(.41, .027) * q, wide, 5) * (1 - smoothstep(.006, .022, wide / Size));
float tone = 1 + (large.x * .30 + large.z * .18 + fine.x * .15 + fine.z * .12) * Strength;
return saturate(Color * tone * (1 + float3(.05, .01, -.05) * (large.y + .5 * fine.y) * Strength));
```

</details>

### Flowing materials

Brush strokes look the same from both ends. Things that move, such as flowing water, also need to know which way a direction points. These nodes give you an arrow:

1. Add **Vertex Color**, **Pre-Skinned Local Normal**, and a **Custom** node named Flow with output type Float 3 and the inputs `N` and `Alpha`. Paste the code below.
2. Connect the normal to `N` and the alpha of the vertex color to `Alpha`.
3. Lead the output through a **Vertex Interpolator**, then through **TransformVector**, from Local Space to World Space, and **Normalize**.

<details>
<summary><b>Code for Flow</b></summary>

```hlsl
float3 n = normalize(N * float3(1, -1, 1));
float3 u = abs(n.z) > 0.95 ? float3(1, 0, 0) - n * n.x : float3(-n.y, n.x, 0);
u = normalize(u);
float angle = radians(Alpha * 360 - 45);
float3 d = cos(angle) * u + sin(angle) * cross(n, u);
return d * float3(1, -1, 1);
```

</details>

Use the arrow to move a texture along the surface, for example.

### Large strokes: the Flowlines plugin for Unreal

You do not need this plugin. Everything above works without it. But Unreal rounds vertex colors, so each direction can be off by up to .7 degrees. At normal sizes you never see it. Very large strokes can look slightly kinked. The plugin moves the directions into a UV channel, where they stay exact.

It comes with Flowlines as a second zip file, and is made for Unreal Engine 5.9 on Windows.

1. Close Unreal. Unzip the Unreal plugin into the folder `Plugins` of your project. Make that folder if it is not there.
2. In Blender, press **Export glb** in the Flowlines panel. A glb holds the exact directions.
3. Import the glb into Unreal with **Vertex Color Import Option** set to **Replace**. The plugin moves the directions by itself. The Output Log says which UV channel it used, most often 1.
4. In the material, add a **Texture Coordinate** node and set its **Coordinate Index** to that channel. Connect it to Read in place of the alpha of **Vertex Color**.
5. In the Custom node Read, rename the input `Alpha` to `Arrow` and use the code below.

Good to know:

- The directions leave the alpha of the vertex colors. The color of your model and the UVs it already has stay. When you import the model again, the plugin does the same again.
- Materials that read the alpha no longer work on such a model. Use the code below.
- For an FBX, right-click the mesh in the Content Browser and choose **Move Flowlines Directions to UVs**. An FBX holds rounded directions, and the plugin smooths them.
- To keep the directions in the alpha, turn off **Project Settings > Plugins > Flowlines > Write On Import**. Other files are never changed on import.

<details>
<summary><b>Code for Read with the plugin</b></summary>

```hlsl
float3 n = normalize(N * float3(1, -1, 1));
float3 u = abs(n.z) > 0.95 ? float3(1, 0, 0) - n * n.x : float3(-n.y, n.x, 0);
u = normalize(u);
float3 d = Arrow.x * u + Arrow.y * cross(n, u);
d *= float3(1, -1, 1);
B = d.xxy * d.yzz;
return d * d;
```

</details>

For the Flow node, leave out the line that starts with `B =` and end with `return d;`.

### Strokes that turn sideways

Up close all is well, but from further away patches of strokes lie across? Then neighboring directions point opposite ways there. Unreal simplifies models by itself, with Nanite or levels of detail, and mixes them up.

1. In Blender, switch on **Display > Arrows** and look for places where the arrows point against each other.
2. Comb over them in one direction.
3. Export and import the model again.

If it must be exact, turn Nanite off for that model.

### Brushed metal

Here the front does not matter. In the material with the strokes, replace everything after the line `S.way(p, n, A, B, a, bend);` with `return a;`. Then lead the result through **TransformVector**, from Local Space to World Space. For the **Tangent** input of an anisotropic metal, choose Tangent Space instead.

## If something looks wrong

| What you see | What to do |
|---|---|
| More lines turn than lie in the circle | The triangles are too large. See [Large triangles](#large-triangles) |
| The brush does nothing | Press A, in case other pieces are selected. If a vector line lies there, hide it with the eye |
| The brush runs over an edge | Lower **Max Angle**, or right-click the piece first |
| The lines do not fit the shape | Apply the modifiers of the model first |
| Right-click does not open Blender's menu | It selects pieces here. Leave with Esc and the menu is back |
| The painted colors are too pale | With **Vertex Colors** as base, switch on **Colors Look Pale** |
| An imported model has directions, but they all run wrong | It was exported with Flowlines 1.11 or older. Select it, leave Flowlines, and choose **Object > Convert > Older Flowlines Directions** |
| In Unreal patches of strokes lie across | See [Strokes that turn sideways](#strokes-that-turn-sideways) |
| In Unreal very large strokes look kinked | See [Large strokes](#large-strokes-the-flowlines-plugin-for-unreal) |
| In Unreal all strokes run the same way | The vertex colors were not imported. Import again with **Replace** |

## License

Copyright © 2026 Christopher Ionescu.

Flowlines for Blender is under the GNU General Public License, version 3 or later. The plugin for Unreal is under the MIT License. The texts are in the zips. Models, textures and exports you make with it are yours, also to sell. You may use the code on this page in any project, also in closed ones.

Flowlines does not use the internet. The button in its settings only opens this page in your browser.
