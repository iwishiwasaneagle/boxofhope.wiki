# `webapp`

As `webapp` was written using [React][react], it allowed us to use [Promises][promises]. These allow fully asynchronous functionality when developing the web app. These can be chained together to ensure that no aspect of the GUI ever blocks the main thread. 

Of course pressing a button and having the request take minutes is no good even if that request is threaded. Testing using the Firefox debug console showed a mean of `88.4118 ±35.209 ms` when using the standard `fetch` function.
![Webapp performance](https://github.com/iwishiwasaneagle/boxofhope/blob/aadcf39285f8cd45d0dd9e24f53fbe111bfc285f/img/boh_webapp_sub.png)

Loading times are very important for user QOL. Particularly for mobile. Using [Load Time][loadtime], it was found that the whole website loads within `712ms` to `1000ms` when in the npm `development` environment.

![Load performance (dev)](https://github.com/iwishiwasaneagle/boxofhope/blob/cc13ccb67c5d3554469577dfc034bb2218682827/img/boh_webapp_load.png)

This was improved by around `200ms` to `500ms` when "compiled" via the react engine.

![Load performance (prod)](https://github.com/iwishiwasaneagle/boxofhope/blob/bde4caaceaf94c271065376acfc1a2292b30e972/img/boh_webapp_load_prod.png)

Finally, the webapp uses [chatrt.js][chartjs] to display data, as well as [react-bootstrap][reactbootstrap] for styling. Therefore FPS performance is key for a smooth UX. Below is a timeline of the frames per second (FPS) during heavy usage. As can be seen, a maximum FPS of `60` is achieved and a minimum of `8.54` with an average of `56.78`. Achieving the highest FPS possible is [imperative for a smooth feel][sixty] when interacting a website.   

![FPS performance](https://github.com/iwishiwasaneagle/boxofhope/blob/1a09a6ef31b7df54f62a2562c89d0ff08144da5d/img/boh_webapp_fps.png)

[reactbootstrap]: https://react-bootstrap.github.io/
[chartjs]: https://www.chartjs.org/
[loadtime]: https://addons.mozilla.org/en-GB/firefox/addon/load-time/
[react]: https://reactjs.org/
[promises]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[sixty]: https://www.technologyx.com/featured/understanding-frame-rate-look-truth-behind-30v60-fps/

# `io_server`

`io_server` had a core issue when it came to event-driven programming. Namely, the "user home" functionality could not be implemented in a event-driven manner. However, after consultation with Dr Bailey and Dr Porr, it was discussed that if it was ensured that these functions were run asynchronously then this would pass the requirements.  

As can be seen from the [`io::IO_Server` code](https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/io_server/src/io_server.cpp#L36-L71), the [`io::IsUserHome_Runnable`](https://boxofhope.co.uk/docs/classio_1_1IsUserHome__Runnable.html) is started along with the [`io::Door_Runnable`](https://boxofhope.co.uk/docs/classio_1_1Door__Runnable.html) whilst a heart beat while-loop keeps the system running and listens for `SIGINT` and `SIGTERM` interrupts. Through this, all functionality of the system can be run simultaneously without blocking ANY threads. Furthermore, through the use of `boost::asio::steady_timer`, the threads are put to sleep until the next poll is required further increasing system performance.

It was identified early on that the low-level aspects of this project were not particularly event-driven, therefore it was of utmost importance to ensure that any event-driven functionality was used instead of polling. Lead programmer [Jan-Hendrik Ewers](https://github.com/iwishiwasaneagle/) extended functionality of the popular RPI package [wiringPi](https://github.com/iwishiwasaneagle/WiringPi/) to add this functionality via the deprecated function `waitForInterrupt`. In short, this is a light-weight wrapper for the `poll` function and its implementation can be found [here][WP_waitForInterrupt]. Through this, the door `close->open->close` state checking that the sanitation relies on could be easily implemented without required polling. This can be seen [here][BOH_uvcrunnable]. The name of [`io::Door_Helper::blocking_wait_for_door`][BOH_blockingwaitfordoor] should not be interpreted as truly blocking, as it itself is a wrapper of [`wiringPi waitForInterrupt`][WP_waitForInterrupt] and as previously mentioned is a wrapper of `poll`.

Next, we turn to the NFC detection functionality. Since the NFC device (PN532) requires a significant amount of time to detect a device, it was again decided to call the functionality as required. Through `libnfc` this was easily done via `nfc_initiator_poll_target`. However, as the name suggests, this is again a polling based function this is because by nature NFC is not even-driven and requires active scanning. Therefore, at the end of the aforementioned door `close->open->close` state check, the NFC reader is triggered from within the `io::Door_Runnable` thread. Furthermore, a one-shot functionality was added for more data gathering over time for `webapp`. This started the poll in a new thread. 

Finally, the sanitation would be done via UVC. By nature, this is a highly dangerous feature and needs to be implemented with utmost care. Therefore, 2 kill-switches are to be used; one hardware the other software. That is
```
if DOOR == OPEN
    turn off UVC LED at all costs
end
```
The software aspect of this is implemented [here][BOH_uvckillswitch] and is a low-level interrupt for any form of edge on the door-switch PIN will trigger a check if the door is open, if so the UVC LEDs are turned off.

Our test for real-time development can be seen below and satisfies the team's expectations for `io_server`
| Problem | Solution | Fixed |
|-|-|:-:|
| `IsUserHome` has to be polled  | - Fully managed within seperate thread<br>- Low polling times | ✅ |
| Low amount of event-driven features | - Expanded `wiringPi`s `waitForInterrupt` functionality at https://github.com/iwishiwasaneagle/wiringPi<br>- Ensured any event-driven features are truly event-driven and not a wrapper for polling<br>  | ✅ |
| NFC via RPI standard `libnfc` library is achieved using polling | - Only run from threads<br>- Single thread one-shot functionality for `api` state updating | ✅ |
| UVC LEDs are harmful | - Interrupt registered with kill-switch for UVC LEDs during the duration of the sanitation process |  |
| API calls via `libcurl` could slow the system down | - `libcurl` - a industry standard  - was used due to it's high reliability and solid performance. [@josephscott][josephscott] shows that a simple `GET` request to a **full webpage** takes around `0.164s`. `0.092s` was due to data transfer, and therefore accounted for 52% of the request time. `api` requests are raw JSON and with minimal data and are at a maximum a few kilobytes.  | ✅ |

[BOH_blockingwaitfordoor]: https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/io_server/src/io_door.cpp#L3-L14
[BOH_uvcrunnable]: https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/io_server/src/io_uvc.cpp#L21-L81
[WP_waitForInterrupt]: https://github.com/iwishiwasaneagle/WiringPi/blob/f16e757ba44783d587360d76ade71824ae3f94db/wiringPi/wiringPi.c#L1914-L2021
[BOH_uvckillswitch]: https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/io_server/src/io_uvc.cpp#L51-L62
[josephscott]: https://blog.josephscott.org/2011/10/14/timing-details-with-curl/

# `api`

A RESTful API was designed and implemented following the Representational State Transfer (REST) architectural pattern. REST APIs are seen as fast, lightweight, and scalable - well suited to real-time applications.

Express was used when building the API. Express is a minimal, open-source and flexible Node.js web app framework designed to make developing websites, web apps, & API’s much easier. It’s a web framework that lets you structure a web application to handle multiple different HTTP requests at a specific URL. Express allows asynchronous operations using various techniques: [Callbacks][callbacks], [Promises][promises], and [async/await][async/await].

When evaluating the realtime responsiveness of an API, it is important to note that a realtime API is often defined as being a communication channel between endpoints at a speed of less than 100ms. The API created within this project was designed and tested with this definition in mind. 

The following table outlines the response times for each API request. This data was gathered during API testing, as laid out in the `api` [README.md](../blob/main/api/README.md). Each request meets the realtime response time requirement of 100ms. 

| Request Type  |  Request  | Response Time (ms) |   
|---|---|:-:|
|POST   |/state/register-new        | 73 |   
|GET    |/state/uvc/latest          | 11 |   
|GET    |/state/uvc/all             | 6  |   
|GET    |/state/uvc/since/:days     | 6  |   
|GET    |/state/door/latest         | 5  |   
|GET    |/state/door/all            | 6  |   
|GET    |/state/door/since/:days    | 6  |   
|GET    |/state/mask/latest         | 11 |   
|GET    |/state/mask/all            | 6  |   
|GET    |/state/mask/since/:days    | 5  |  
|DELETE |/state/:id                 | 5  |   
|POST   |/userHome/user-status      | 7  |   
|GET    |/userHome/user-status/:id  | 6  |
|GET    |/userHome/latest           | 5  |   
|GET    |/userHome/all              | 6  |
|GET    |/userHome/since/:days      | 6  |   
|PUT    |/userHome/user-status/:id  | 8  |
|DELETE |/userHome/user-status/:id  | 5  |   
|POST   |/settings/register-new     | 6  |
|GET    |/settings/sterilisation    | 6  |   
|GET    |/settings/max-wears        | 5  |
|GET    |/settings/max-days         | 6  |   
|DELETE |/settings/:id              | 6  |  
|POST   |/mask/register-new         | 7  |
|GET    |/mask/:id                  | 6  |   
|PUT    |/mask/:id                  | 5  |
|GET    |/mask/mask-count           | 6  |   
|DELETE |/mask/:id                  | 5  |
|POST   |/notification/register-new | 10 |
|GET    |/notification/id/:id       | 6  |   
|POST   |notification/send/:id      | 7  |
|GET    |/notification/latest       | 12 |   
|DELETE |/notification/id/:id       | 5  |

[callbacks]: https://developer.mozilla.org/en-US/docs/Glossary/Callback_function
[async/await]: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await