# Venkat Dixit Kallepalli

**Full-stack engineer with 5 years of experience.** I build and run complete products: the interface, the API, the database and the server they live on. Mostly TypeScript, React, Node and Python.

[drible.co](https://drible.co) · [LinkedIn](https://www.linkedin.com/in/venkat-dixit-kallepalli-334214146) · [deekshit989@gmail.com](mailto:deekshit989@gmail.com)

## Selected work

### [Drible](https://drible.co): 55 free file tools, live
PDF, image, text and developer tools with no signup. 50 of the 55 run entirely in the browser, so those files never leave your device.

- Next.js and TypeScript frontend, with a small FastAPI service for the conversions a browser can't do
- Runs on a Linux server I set up myself, with Nginx and systemd
- Unit tests in Vitest and a Playwright end-to-end suite that runs nightly

### [File tool privacy studies](https://github.com/deekshit989/file-tool-privacy-studies): open source
Do free file tools do what they promise with your files? I automated a real browser to find out, and published the code and raw data.

- 9 of the 23 image tools tested returned photos that still carried their GPS location
- Results: [which tools upload your file](https://drible.co/research/file-upload-test) and [which keep your photo's location](https://drible.co/research/photo-location-test)

### HR platform: private, in development
A multi-tenant web app covering employee records, approvals, leave and support.

- NestJS API, Next.js frontend and PostgreSQL, in one TypeScript monorepo
- Each company's data is isolated in the database itself with row-level security
- Sensitive fields are encrypted, and the audit log is append-only and hash-chained, so tampering shows
- More than 200 test files

### In-store camera analytics: private
Counts visitors, queue length and busy areas from live store cameras, on a small computer inside the store. It saves numbers only: no video, no faces.

- Python, GStreamer and OpenCV, with TensorRT models running on an NVIDIA Jetson Orin Nano

### Fuse 2048: private
A puzzle game for Android in Kotlin and Jetpack Compose, with a Swift version for iOS in progress.

## Open source

- [ezdxf](https://github.com/mozman/ezdxf), a Python library for CAD drawings: fixed springs and other spirals missing from drawings and R12 exports ([merged](https://github.com/mozman/ezdxf/pull/1610))
- [pdf-lib](https://github.com/cantoo-scribe/pdf-lib), a TypeScript library for PDFs: fixed drop-downs and lists that saved the wrong value ([commit](https://github.com/cantoo-scribe/pdf-lib/commit/1c38248f))
- [svg.js](https://github.com/svgdotjs/svg.js), a JavaScript library for drawing and animating graphics: fixed shapes turning upside down during animations, and flips around zero ([merged](https://github.com/svgdotjs/svg.js/pull/1360), [merged](https://github.com/svgdotjs/svg.js/pull/1361))
- [node-cron](https://github.com/node-cron/node-cron), a job scheduler for Node.js: schedules that can never run are now rejected ([merged](https://github.com/node-cron/node-cron/pull/683))
- [cron-parser](https://github.com/harrisiirak/cron-parser), a library that reads job schedules: fixed Sunday being picked twice as often as other days ([merged](https://github.com/harrisiirak/cron-parser/pull/530))

## What I work with

| | |
|---|---|
| **Frontend** | TypeScript, React, Next.js, Tailwind CSS |
| **Backend** | Node.js, NestJS, Python, FastAPI, PostgreSQL |
| **Infrastructure** | AWS, Docker, Linux, Nginx, GitHub Actions |
| **Testing** | Playwright, Vitest |

Most of my work is in private repositories. I'm happy to walk through the code and the decisions behind it on a call.
