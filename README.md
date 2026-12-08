# rayfield-bannermod

This Rayfield Gen2 build adds optional startup-banner settings to `CreateWindow` and adds multiple (1) things that are useful.

The original documentation can be found in [https://docs.sirius.menu/rayfield-gen2.](https://docs.sirius.menu/rayfield-gen2)

These are the new implementations:
```lua
local Window = Rayfield:CreateWindow({
    name = "My Window",
    bannerImage = 1234567890, -- Roblox asset ID, or an image URL
    bannerSize = UDim2.fromOffset(320, 80),
    showBanner = true,
    preventMultipleExecutions = true,
})
```

- `bannerImage` accepts a Roblox asset ID (`number`) or image URL (`string`). It defaults to Rayfield's banner.
- `bannerSize` accepts a `UDim2` value and defaults to `UDim2.fromOffset(262, 60)`.
- `showBanner` controls whether the startup banner appears. It defaults to `true`; set it to `false` to disable it.
- `preventMultipleExecutions` enables the duplicate-execution safeguard and defaults to `true`. Set it to `false` to disable the safeguard in code. An explicit value overrides the saved **Prevent multiple executions** toggle in Rayfield Settings; when omitted, the saved toggle is used.
- The **Prevent multiple executions** toggle in Rayfield Settings can also enable or disable the safeguard.
- When enabled, another `CreateWindow` call is rejected while a Rayfield window is active.
- Rayfield Settings includes an **Unload Rayfield** button to close and unload the window.
