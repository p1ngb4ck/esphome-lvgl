# esphome-lvgl

## Purpose
ESPHome's `lvgl` component on LVGL 9.6.0 with this project's changes, plus the widgets of
[youkorr/lvgl_9.5](https://github.com/youkorr/lvgl_9.5) ported to LVGL 9.6: `chart`, `calendar`, `arclabel`,
`spangroup`, `win`, `imgbtn`, and `svg` / `lottie` drawn by ThorVG on one shared render task.

## How it works
- The component is ESPHome's `lvgl` as in `github://p1ngb4ck/esphome@dev`: LVGL 9.6.0, `color_depth: 32` (RGB888),
  drawing straight into the MIPI-DSI frame buffers, `video_output:`, HID keyboards / pointers, key bindings,
  `remote_input`, the keyboard text and menu back-button fixes, the color picker's 9.6 setters.
- The ported widgets keep youkorr's YAML names and actions, rewritten for the LVGL 9.6 API.
- `svg` / `lottie`: each widget is an LVGL canvas with its own ARGB8888 picture in PSRAM, held only while its page
  is shown. One render task (64 KB stack in PSRAM, lowest priority, on the core LVGL draws on) parses and renders
  with LVGL's internal ThorVG; LVGL's refresh waits while a picture is written. A `src:` file on a storage is read
  through the storage worker, never on the main loop. A Lottie animation advances only while it is visible.
- Not ported: youkorr's `list` and `scale` (ESPHome has both), `tex3d` (needs OpenGL; LVGL 9.6 has no
  `lv_tex3d_set_src`).

## Quick start
Chips: every chip ESPHome's `lvgl` runs on; `svg` / `lottie`: ESP32 family with PSRAM.
Needs: [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display) (`display`, on ESP32);
for `svg` / `lottie` [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`).

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-lvgl@main
    components: [lvgl]
  - source: github://p1ngb4ck/esphome-mipi-display@main
    components: [display]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

psram:

lvgl:
  widgets:
    - svg:
        file: icons/home.svg
        width: 64
        height: 64
    - lottie:
        id: loading
        file: anim/loading.json
        on_click:
          - lvgl.lottie.pause: loading
    - chart:
        type: line
        point_count: 20
        series:
          - id: temperature
            color: 0xFF0000
```

## Main options

| Widget / option | What it does |
|---|---|
| `svg`: `file` / `src`, `width`, `height` | an SVG picture; `file` built into the firmware, `src` an absolute path on a storage (needs [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)); size from the file's `viewBox` / `width` / `height` when left out (needed with `src`) |
| `lottie`: `file` / `src`, `width`, `height`, `loop`, `auto_start` | a Lottie animation (JSON); actions `lvgl.lottie.start`, `.pause`, `.stop`, `.restart` |
| `chart`: `type`, `point_count`, `series`, `cursors`, `axis_primary_y` / `axis_secondary_y` ... | line, bar and scatter charts; actions `lvgl.chart.set_next_value`, `.set_value_by_id`, `.set_value_by_id2`, `.set_series_color`, `.set_cursor_point`, `.refresh` |
| `calendar`: `header_mode`, `day_names`, `today_date`, `showed_date`, `highlighted_dates` | a month calendar, `on_value` with `year`, `month`, `day`; action `lvgl.calendar.update` |
| `arclabel`: `text`, `radius`, `start_angle`, `end_angle`, `rotation` | text along an arc; action `lvgl.arclabel.update` |
| `spangroup`: `mode`, `spans` (`text`, `text_color`, `text_font`, `text_decor`) | text with mixed styles |
| `win`: `title`, `header_height`, `header_buttons`, `widgets` | a window with a header; its `widgets` go into the content area |
| `imgbtn`: `src_released`, `src_pressed`, `src_disabled`, `src_checked_released`, `src_checked_pressed`, `src_checked_disabled` | an image button with one image per state |

Every other option is ESPHome's `lvgl` ([esphome.io/components/lvgl](https://esphome.io/components/lvgl/)).
The HID input (`hid_keyboards`, `hid_pointers`, `key_bindings`, `remote_input`) is described in
[esphome-hid](https://github.com/p1ngb4ck/esphome-hid); `video_output:` in
[esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video).

## Catalog
- Component `lvgl`: [folder](https://github.com/p1ngb4ck/esphome-lvgl/tree/main/components/lvgl).
- Needed repos: [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display) (`display`, on ESP32);
  for `svg` / `lottie` [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`);
  optional [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface) (`svg` / `lottie`
  `src:`, `key_bindings: file:`), [esphome-hid](https://github.com/p1ngb4ck/esphome-hid) (`hid` for the HID input).
- All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
  core of the build host stays as installed.

## Notes
- ThorVG allocates part of its parse and render data through LVGL's allocator (PSRAM) and part through C++
  `new` / `malloc`, where the ESP-IDF malloc threshold decides between internal RAM and PSRAM.
- `win`: header / body parts have no styling effect yet; `arclabel`'s `radius` is the widget option, not the
  style's corner radius.

## Branches

One branch per change; `main` contains every branch and the ported widgets.

| Branch | Change | Based on |
|---|---|---|
| `pr/lvgl-color-depth-32` | lvgl `color_depth: 32` as RGB888 | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` of esphome-mipi-display |
| `pr/mipi-dsi-scanout` | LVGL drawing straight into the MIPI-DSI frame buffers | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` of esphome-mipi-display |
| `pr/lvgl-color-picker-setters` | color picker: LVGL 9.6's flag setters | upstream only |
| `pr/lvgl-keyboard-text` | a keyboard trigger's text is its textarea's | upstream only |
| `pr/lvgl-menu-back-button` | the menu's root back-button check without the deprecated call | upstream only |
| `pr/lvgl-hid-input` | `hid_keyboards`, `hid_pointers`, `key_bindings` | `pr/hid` of esphome-hid |
| `pr/lvgl-remote-input` | `remote_input` | `pr/lvgl-hid-input` |
| `pr/display-video-output` | LVGL `video_output:` | `pr/lvgl-remote-input`, `pr/lvgl-color-depth-32`, `pr/mipi-dsi-scanout`, `pr/esp32-require-hw-jpeg` of esphome-esp-video |
| `pr/display-video-output-page-draw` | page draw calls | `pr/display-video-output` |
| `pr/display-video-output-rows` | rows for a writer of its own | `pr/display-video-output-page-draw` |

Every branch holds only this topic's component in `components/` (for `external_components`); the ESPHome core and
every other component come from the installed ESPHome or from the topic repos named above.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository: MIT, [LICENSE-MIT](LICENSE-MIT).
- LVGL and its ThorVG are MIT licensed and come from the LVGL library at build time.

## Thanks

Thank you, [youkorr](https://github.com/youkorr), for the LVGL 9.5 widget work in
[youkorr/lvgl_9.5](https://github.com/youkorr/lvgl_9.5) that this repository started from and whose widgets live on
here. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).
