# Cat Cursor, rounder and quicker

**English** · [简体中文](README.zh-Hans.md)

Your mouse pointer, replaced by a little cat that runs after your mouse. This is a fork of [brocketdesign/cat-cursor](https://github.com/brocketdesign/cat-cursor) in which the cat has a new body and new moves, and answers clicks faster.

![Walk, run, stretch, fall, wake up and purr, before and after](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-5-moves.gif)

In every picture here, "Before" is the original and "After" is this fork.

> [!NOTE]
> The new version is in the [`livelier`](https://github.com/XSGZLS711/cat-cursor/tree/livelier) branch. `main` has the original's code, and only this page is different.

## What's different

- **Body:** the head is rounder, the ears are smooth, the legs are in one piece with the body and the tail is thinner.
- **Moves:** the cat curls up to sleep, stretches low, lands on its back when it falls and rolls up into a ball.
- **Following:** a small move of the pointer turns the cat only a little, and it looks where the pointer is going.
- **Clicks:** the paw goes up and comes down hard, whichever way the cat is facing. On the Mac the cat also hears a click at once. With macOS 27 the original can take up to half a second to notice one.

| On an M4 MacBook Air | Original | This fork |
|---|---|---|
| From when it notices a click to the paw on the pointer | 117 ms | 83 ms |
| How late it notices a click, with macOS 27 | up to 500 ms, mostly about 190 ms | about 2 ms |
| Graphics chip, for each picture | 1.7 to 2.5 ms | 0.7 to 1.1 ms |
| Processor, for each picture | 0.2 ms | 0.8 to 1.5 ms |

The processor has more to do because it works out the thin lines on the cat.

All the characters have the new body and keep their colours, markings and costumes:

![17 characters, before and after](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-4-characters.png)

<details>
<summary>More pictures: eight sides, eight moves, a roll, a click</summary>

![The cat from eight sides, before and after](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-1-angles.png)

![Eight moves, before and after](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-2-moves.png)

![Eight moments of a roll, before and after](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-3-roll.png)

![The frames after a click, before and after](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-6-tap.png)

</details>

## Try it

This fork has no release of its own. The downloads on the [original's page](https://github.com/brocketdesign/cat-cursor#readme) work too, but without the changes above.

### Mac

You need macOS 14 or later and Xcode's command line tools.

```sh
git clone -b livelier https://github.com/XSGZLS711/cat-cursor.git
cd cat-cursor
./build.sh
```

This puts **Cat Cursor** in `~/Applications` and replaces the copy that is there. With `./build.sh --no-install` you only get `build/Cat-Cursor.zip`.

With Swift 6.4.2 the build stops at line 140 of `Sources/Studio.swift`, which takes the compiler too long. The original has the same problem.

### Windows

You need Windows 10 or 11 and the .NET SDK.

```sh
git clone -b livelier https://github.com/XSGZLS711/cat-cursor.git
cd cat-cursor
dotnet build windows
```

Or sign in to GitHub and download `windows` at the bottom of [this test run](https://github.com/XSGZLS711/cat-cursor/actions/runs/52452136014). It has a finished `Cat Cursor.exe`, and GitHub keeps it until 29 March 2027.

## Using it

- **Turn the cat on or off:** Control-Option-Command-C on a Mac, Control-Alt-Shift-C on Windows, or the app's icon in the menu bar or next to the clock. Quitting brings your normal arrow back.
- **Pick a character:** 12 to start with, and 6 superheroes on the Mac.
- **Make your own:** change the colours, pattern, eyes, ears, tail and accessories, or use an emoji or a picture.
- **Toys:** leave the mouse alone for a few seconds and the cat starts to play.
- **Sound:** turn it on or off in the icon's menu, or set the volume in the **Cursor** tab.
- **Languages:** English, 简体中文, Français, 日本語 and Español. You can [add yours](Languages/README.md).

The app asks for no permissions and never goes online. The [original's page](https://github.com/brocketdesign/cat-cursor#readme) shows all of this in pictures.

## Branches

| Branch | What's in it | Pull request to the original |
|---|---|---|
| [`main`](https://github.com/XSGZLS711/cat-cursor/tree/main) | the original's code and this page | |
| [`quicker`](https://github.com/XSGZLS711/cat-cursor/tree/quicker) | a paw that lands 50 ms after a click without being lifted, and less work for the graphics chip, with the old look | [#81](https://github.com/brocketdesign/cat-cursor/pull/81) |
| [`livelier`](https://github.com/XSGZLS711/cat-cursor/tree/livelier) | `quicker`, plus the new body and moves, the new tap, and clicks that are heard at once | [#87](https://github.com/brocketdesign/cat-cursor/pull/87) |
| [`windows`](https://github.com/XSGZLS711/cat-cursor/tree/windows) | a copy that starts the Windows tests | |
| [`pr-images`](https://github.com/XSGZLS711/cat-cursor/tree/pr-images) | the pictures on this page and in the pull requests | |

## Where things are

The Mac app is in `Sources/` (Swift) and the Windows app in `windows/` (C#). Most files have the same name in both. These are the main ones in `livelier`:

| File | What's in it |
|---|---|
| `Moves` | the moves, as tables of poses |
| `Pose` | the joints, and how they go from one move to the next |
| `Rig` | the bones and the thin lines |
| `Renderer` | the GPU drawing |
| `Follower` | how the cat follows the mouse |
| `Style` | the built-in characters |
| `Toys` | the toys |
| `SelfTest` | the checks |

To run the checks on a Mac without moving your pointer:

```sh
CATCURSOR_DIR=$(mktemp -d) "build/Cat Cursor.app/Contents/MacOS/CatCursor" --logictest
```

The checks of `livelier` pass on an M4 MacBook Air (210) and on GitHub's Windows machines (228). It has not been tried yet on a real Windows PC, an Intel Mac, a Mac with a separate graphics card or a 120 Hz screen.

## Credits

- The app is by [brocketdesign](https://github.com/brocketdesign/cat-cursor) and the people who helped there.
- The idea comes from the "Cat cursor" concept by [bitan paul (@bitan_builds)](https://x.com/bitan_builds/status/2136065279038029899). For the new body and moves in this fork, shapes, poses and timings were measured frame by frame in its public demo. No code or artwork from it is used. Its author has not agreed to this fork or been part of it.
