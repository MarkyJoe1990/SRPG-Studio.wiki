### Which plugins of yours do you consider absolutely essential?

The following plugins _strictly_ improve your game with no downsides and should be in every SRPG Studio project. Any individual features you don't like can be disabled in their respective config files.

- [Animation Easing](https://github.com/MarkyJoe1990/SRPG-Studio/tree/master/Plugin/Components/Animation%20Easing)
  - Required for some of my other essential plugins if you want clean animation easing effects. On its own, it adds a swipe-in effect for various menus and UI elements.

- [Camera Pan](https://github.com/MarkyJoe1990/SRPG-Studio/tree/master/Plugin/Components/Camera%20Pan)
  - Adds nice, smooth scrolling to your game. Works for reinforcements, phase transitions, cursor movement, and much more.

- [Enemy Range Collector](https://github.com/MarkyJoe1990/SRPG-Studio/tree/master/Plugin/Components/Enemy-Range-Collector)
  - Completely revamps the way the game collects data about enemy ranges to take up as little processing power as possible, and distributes the resulting lag in such a way that is as close to unnoticable as possible. Also adds several additional features such as the ability to individually mark enemy ranges, targeting lines, and more.

- [Better Cursor Movement](https://github.com/MarkyJoe1990/SRPG-Studio/tree/master/Plugin/Controls/Better%20Cursor%20Movement)
  - Improves the cursor movement controls when using a keyboard or gamepad. Also allows for smooth cursor sliding when moving around (Animation Easing plugin required).

### What about ones that are simply nice to have?

These plugins are useful for _most_ projects, but may be undesirable in certain situations.

- [Movement Interpolation](https://github.com/MarkyJoe1990/SRPG-Studio/blob/master/Plugin/Presentation/movement-interpolation.js)
  - Battle animations will look much smoother, specifically movement and indirect attacks.
  - The algorithm that makes this possible takes the position current frame of animation and the next to determine where the character's position should be when in between these frames to create the animation smoothing effect.
  - That said, be warned. Some animations will look janky or worse depending on how they are arranged.