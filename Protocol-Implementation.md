JSON/WebDriver Wire Protocol Implementation
===========================================

The table below list all commands defined in [JSON/WebDriver Wire Protocol](https://code.google.com/p/selenium/wiki/JsonWireProtocol) and their implementation status. Where N/A means the corresponding command is _not applicable_ to Windows Store apps or traditional desktop apps.

| Endpoint | Summary | Supported? |
| -------- | ------- |:------:|
| `GET /status` | Query the server's current status. | Yes (TODO) |
| `POST /session` | Create a new session. | Yes |
| `GET /sessions` | Returns a list of the currently active sessions. | Yes (TODO) |
| `GET /session/:sessionId` | Retrieve the capabilities of the specified session. | Yes (TODO) |
| `DELETE /session/:sessionId` | Delete the session. | Yes |
| `POST /session/:sessionId/timeouts` | Configure the amount of time that a particular type of operation can execute for before they are aborted and a Timeout error is returned to the client. | No |
| `POST /session/:sessionId/timeouts/async_script` | Set the amount of time, in milliseconds, that asynchronous scripts executed by `/session/:sessionId/execute_async` are permitted to run before they are aborted and a Timeout error is returned to the client. | N/A |
| `POST /session/:sessionId/timeouts/implicit_wait` | Set the amount of time the driver should wait when searching for elements. | Yes (TODO) |
| `GET /session/:sessionId/window_handle` | Retrieve the current window handle. | Yes? |
| `GET /session/:sessionId/window_handles` | Retrieve the list of all window handles available to the session. | Yes? |
| `GET /session/:sessionId/url` | Retrieve the URL of the current page. | N/A |
| `POST /session/:sessionId/url` | Navigate to a new URL. | N/A |
| `POST /session/:sessionId/forward` | Navigate forwards in the browser history, if possible. | N/A |
| `POST /session/:sessionId/back` | Navigate backwards in the browser history, if possible. | N/A |
| `POST /session/:sessionId/refresh` | Refresh the current page. | N/A |
| `POST /session/:sessionId/execute` | Inject a snippet of JavaScript into the page for execution in the context of the currently selected frame. | N/A |
| `POST /session/:sessionId/execute_async` | Inject a snippet of JavaScript into the page for execution in the context of the currently selected frame. | N/A |
| `GET /session/:sessionId/screenshot` | Take a screenshot of the current page. | Yes |
| `GET /session/:sessionId/ime/available_engines` | List all available engines on the machine. | No |
| `GET /session/:sessionId/ime/active_engine` | Get the name of the active IME engine. | No |
| `GET /session/:sessionId/ime/activated` | Indicates whether IME input is active at the moment (not if it's available). | Yes? |
| `POST /session/:sessionId/ime/deactivate` | De-activates the currently-active IME engine. | Yes? |
| `POST /session/:sessionId/ime/activate` | Make an engines that is available (appears on the list returned by getAvailableEngines) active. | No |
| `POST /session/:sessionId/frame` | Change focus to another frame on the page. | N/A |
| `POST /session/:sessionId/frame/parent` | Change focus to the parent context. | N/A |
| `POST /session/:sessionId/window` | Change focus to another window. | Yes (TODO) |
| `DELETE /session/:sessionId/window` | Close the current window. | Yes (TODO) |
| `POST /session/:sessionId/window/:windowHandle/size` | Change the size of the specified window. | No |
| `GET /session/:sessionId/window/:windowHandle/size` | Get the size of the specified window. | Yes? |
| `POST /session/:sessionId/window/:windowHandle/position` | Change the position of the specified window. | No |
| `GET /session/:sessionId/window/:windowHandle/position` | Get the position of the specified window. | Yes? |
| `POST /session/:sessionId/window/:windowHandle/maximize` | Maximize the specified window if not already maximized. | Yes (TODO) |
| `GET /session/:sessionId/cookie` | Retrieve all cookies visible to the current page. | N/A |
| `POST /session/:sessionId/cookie` | Set a cookie. | N/A |
| `DELETE /session/:sessionId/cookie` | Delete all cookies visible to the current page. | N/A |
| `DELETE /session/:sessionId/cookie/:name` | Delete the cookie with the given name. | N/A |
| `GET /session/:sessionId/source` | Get the current page source. | Yes (TODO) |
| `GET /session/:sessionId/title` | Get the current page title. | Yes (TODO) |
| `POST /session/:sessionId/element` | Search for an element on the page, starting from the document root. | Yes (TODO+) |
| `POST /session/:sessionId/elements` | Search for multiple elements on the page, starting from the document root. | Yes (TODO+) |
| `POST /session/:sessionId/element/active` | Get the element on the page that currently has focus. | Yes (TODO) |
| `GET /session/:sessionId/element/:id` | Describe the identified element. | No? |
| `POST /session/:sessionId/element/:id/element` | Search for an element on the page, starting from the identified element.| Yes (TODO+) |
| `POST /session/:sessionId/element/:id/elements` | Search for multiple elements on the page, starting from the identified element. | Yes (TODO+) |
| `POST /session/:sessionId/element/:id/click` | Click on an element. | Yes (TODO+) |
| `POST /session/:sessionId/element/:id/submit` | Submit a FORM element. | N/A |
| `GET /session/:sessionId/element/:id/text` | Returns the visible text for the element. | Yes |
| `POST /session/:sessionId/element/:id/value` | Send a sequence of key strokes to an element. | Yes |
| `POST /session/:sessionId/keys` | Send a sequence of key strokes to the active element. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/name` | Query for an element's tag name. | Yes (TODO) |
| `POST /session/:sessionId/element/:id/clear` | Clear a TEXTAREA or text INPUT element's value. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/selected` | Determine if an OPTION element, or an INPUT element of type checkbox or radiobutton is currently selected. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/enabled` | Determine if an element is currently enabled. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/attribute/:name` | Get the value of an element's attribute. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/equals/:other` | Test if two element IDs refer to the same DOM element. | No? |
| `GET /session/:sessionId/element/:id/displayed` | Determine if an element is currently displayed. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/location` | Determine an element's location on the page. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/location_in_view` | Determine an element's location on the screen once it has been scrolled into view. | Yes? |
| `GET /session/:sessionId/element/:id/size` | Determine an element's size in pixels. | Yes (TODO) |
| `GET /session/:sessionId/element/:id/css/:propertyName` | Query the value of an element's computed CSS property. | N/A |
| `GET /session/:sessionId/orientation` | Get the current browser orientation. | Yes? |
| `POST /session/:sessionId/orientation` | Set the browser orientation. | Yes? |
| `GET /session/:sessionId/alert_text` | Gets the text of the currently displayed JavaScript alert(), confirm(), or prompt() dialog. | N/A |
| `POST /session/:sessionId/alert_text` | Sends keystrokes to a JavaScript prompt() dialog. | N/A |
| `POST /session/:sessionId/accept_alert` | Accepts the currently displayed alert dialog. | N/A |
| `POST /session/:sessionId/dismiss_alert` | Dismisses the currently displayed alert dialog. | N/A |
| `POST /session/:sessionId/moveto` | Move the mouse by an offset of the specificed element. | Yes (TODO) |
| `POST /session/:sessionId/click` | Click any mouse button (at the coordinates set by the last moveto command). | Yes (TODO) |
| `POST /session/:sessionId/buttondown` | Click and hold the left mouse button (at the coordinates set by the last moveto command). | Yes (TODO) |
| `POST /session/:sessionId/buttonup` | Releases the mouse button previously held (where the mouse is currently at). | Yes (TODO) |
| `POST /session/:sessionId/doubleclick` | Double-clicks at the current mouse coordinates (set by moveto). | Yes (TODO) |
| `POST /session/:sessionId/touch/click` | Single tap on the touch enabled device. | Yes (TODO) |
| `POST /session/:sessionId/touch/down` | Finger down on the screen. | Yes (TODO) |
| `POST /session/:sessionId/touch/up` | Finger up on the screen. | Yes (TODO) |
| `POST session/:sessionId/touch/move` | Finger move on the screen. | Yes (TODO) |
| `POST session/:sessionId/touch/scroll` | Scroll on the touch screen using finger based motion events. | Yes (TODO) |
| `POST session/:sessionId/touch/doubleclick` | Double tap on the touch screen using finger motion events. | Yes (TODO) |
| `POST session/:sessionId/touch/longclick` | Long press on the touch screen using finger motion events. | Yes (TODO) |
| `POST session/:sessionId/touch/flick` | Flick on the touch screen using finger motion events. | Yes (TODO) |
| `GET /session/:sessionId/location` | Get the current geo location. | No |
| `POST /session/:sessionId/location` | Set the current geo location. | No |
| `GET /session/:sessionId/local_storage` | Get all keys of the storage. | No |
| `POST /session/:sessionId/local_storage` | Set the storage item for the given key. | No |
| `DELETE /session/:sessionId/local_storage` | Clear the storage. | No |
| `GET /session/:sessionId/local_storage/key/:key` | Get the storage item for the given key. | No |
| `DELETE /session/:sessionId/local_storage/key/:key` | Remove the storage item for the given key. | No |
| `GET /session/:sessionId/local_storage/size` | Get the number of items in the storage. | No |
| `GET /session/:sessionId/session_storage` | Get all keys of the storage. | N/A |
| `POST /session/:sessionId/session_storage` | Set the storage item for the given key. | N/A |
| `DELETE /session/:sessionId/session_storage` | Clear the storage. | N/A |
| `GET /session/:sessionId/session_storage/key/:key` | Get the storage item for the given key. | N/A |
| `DELETE /session/:sessionId/session_storage/key/:key` | Remove the storage item for the given key. | N/A |
| `GET /session/:sessionId/session_storage/size` | Get the number of items in the storage. | N/A |
| `POST /session/:sessionId/log` | Get the log for a given log type. | Yes? |
| `GET /session/:sessionId/log/types` | Get available log types. | Yes? |
| `GET /session/:sessionId/application_cache/status` | Get the status of the html5 application cache. | N/A |

