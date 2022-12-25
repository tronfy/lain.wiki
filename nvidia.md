## Usage

[Read here.](https://github.com/lcpz/lain/wiki/Widgets#usage)

### Description

Shows the current GPU usage and temperature.

**Requires `nvidia-smi` to be installed.**

```lua
local mygpu = lain.widget.contrib.nvidia()
```

## Input table

Variable | Meaning | Type | Default
--- | --- | --- | ---
`timeout` | Refresh timeout (in seconds) | integer | 5
`exec` | Command to get comma-separated usage and temperature | string | `nvidia-smi --query-gpu=utilization.gpu,temperature.gpu --format=csv,noheader,nounits`
`format` | String format for output | string | "%.1f"
`settings` | User settings | function | empty function
`widget` | Widget to render | function | `wibox.widget.textbox`

`settings` can use these strings:

* `gpu.usage`, the GPU usage percentage;
* `gpu.temperature`, the GPU temperature in °C.

## Output table

Variable | Meaning | Type
--- | --- | ---
`widget` | The widget | `wibox.widget.textbox`
`update` | Update `widget` | function