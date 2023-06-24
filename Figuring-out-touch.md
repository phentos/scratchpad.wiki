### Events
- `touchstart`
- `touchmove`
- `touchend`

#### `TouchEvent.changedTouches`
Touch events have a [`changedTouches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/changedTouches) property. For `start`, this is all new touches. For `move` it's all touches updated "since the last event" (only TouchEvents? dunno). For `end` it's all touches that ended.    

#### `Touch` interface
Each [`Touch`](https://developer.mozilla.org/en-US/docs/Web/API/Touch) has a unique `Touch.identifier` that persists until  `touchend`. Has coordinates for: screen, client, and page. Also has `target`, associated with the element the touch started on. Depending on hardware, also may have radius/rotation/force values.

<br>

### References
[Touch events walkthrough (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events)  
[`TouchEvent` (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent)
