# Foodie

Welcome to my website! This is a place to store a bunch of different foods I like, and maybe perhaps a recipe!

It's hard to choose my favorite food, so **all** of these here are my *top three!*

<table>
  <tr>
    <td align="center"><img src="./foods/kimchi-jigae/kimchi-jigae.png" width="280" alt="kimchi-jigae"></a><br><a href="./foods/kimchi-jigae/kimchi-jigae.md">Kimchi Jigae</a></td>
    <td align="center"><img src="./foods/jjajangmyeon/jjajangmyeon.png" width="280" alt="jjajangmyeon"></a><br><a href="./foods/jjajangmyeon/jjajangmyeon.md">Jjajangmyeon</a></td>
    <td align="center"><img src="./foods/bibimbap/bibimbap.png" width="280" alt="bibimbap"></a><br><a href="./foods/bibimbap/bibimbap.md">Bibimbap</a></td>
  </tr>
</table>

## Spongebob!

Here is an entire scene from an episode of `spongebob`

This was done using `ffmpeg`

```bash
sudo apt update && sudo apt install ffmpeg
```

```bash
# You can use .mp4 too!
ffmpeg -i input.mov -filter_complex "[0:v]fps=12,scale=640:-1,split[a][b];[a]palettegen[p];[b][p]paletteuse" output.gif
```

To start the GIF at a specific time and have specific duration

- `-ss <hh:mm:ss>`: The start time
- `-t <seconds>`: The duration in seconds

> **NOTE** Make sure to put the flags BEFORE `-i`

```bash
ffmpeg -ss 00:00:05 -t 4 -i input.mp4 -filter_complex "[0:v]fps=12,scale=640:-1,split[a][b];[a]palettegen[p];[b][p]paletteuse" output.gif
```

![spongebob](./assets/spongebob.gif)