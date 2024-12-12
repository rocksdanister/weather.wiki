Lively Weather effects can be configured as follows.

## Graphics Renderer
#### DX12
Uses HLSL compute shaders for rendering, require DirectX 12 compatible GPU.

#### D2D1
Uses Direct2D Pixel Shaders, optimized and **recommended** setting.

## Quality settings
#### Potato 🥔
Weather effects are turned off and static image is used.
#### Quality
Weather effects are run at full window resolution (if possible.)
#### Performance
Weather effects are run at lower resolution than the window size based on a scaling factor and frame-rate cap selected by the developer.
#### Dynamic
Weather effects resolution is changed realtime to maintain 60fps.

**Note:** On detecting older hardware quality is set to performance by default, this can be changed in settings by the user.

## FPS
By default V-Sync is enabled, set the desired frame-rate, lower frame-rate uses less resources but reduces weather effect smoothness.
This setting only affects the weather effect, user interface animation speed is independent and runs at display refresh rate.