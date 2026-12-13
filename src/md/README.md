# Satellite

The bridge maps X11 windows to Wayland surfaces. See [the upstream architecture](../../ARCHITECTURE.md).
The ShojiWM branch can also run inside the compositor, so environment access must use the shared lock.

Xft.dpi is shared by all clients. Changing it on focus affects unrelated windows.
For clients that draw at a known density, XWAYLAND_SATELLITE_CLIENT_SCALE=class:factor
sets the number of X pixels per logical unit. Match the WM_CLASS class exactly.
Use that density for both the viewport and input, including child popups.
Keep the compositor's preferred scale separate: it describes the output, not the client.
Let Wayland sample the buffer at each output's own density.

## File Index
