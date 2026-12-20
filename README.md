# Life Timer

I know what time it is. What I'm more interested in is how much of it has already passed.

Life Timer is a visual representation of the passage of time. It shows you how far you are through the current hour, day, week, month, year and, for a little perspective, your life.

[Try Life Timer in your browser](https://ayaksic.github.io/lifetimer/)

## How it works

Each page shows the percentage of a particular period that has elapsed. As time passes, the screen fills in.

There are two ways to look at each period. One fills the screen continuously. The other divides it into individual units of time.

| Period | Grid |
|---|---|
| Hour | 60 minutes |
| Day | 24 hours |
| Week | 168 hours |
| Month | 28–31 days |
| Year | 12 months |
| Lifetime | 80 years |

The lifetime view is probably the most interesting one. Each square represents a year. You can see all 80 of them at once, including the ones you've already lived.

I chose 80 years as a convenient frame of reference. Obviously, Life Timer has no idea how long you're going to live.

## Using Life Timer

Swipe left or right to move between pages. In a browser, you can also use the left and right arrow keys.

The first six pages show continuous progress. The next six show the corresponding grids.

To personalize the lifetime view, press and hold either lifetime page and enter your date and time of birth.

## iPhone and iPad

The native app includes two optional overlays that let you see how you've spent some of that time.

- **Sleep** uses Apple Health data to show time in bed in light blue and time asleep in dark blue.
- **Screen** uses Screen Time data to show how much time you've spent using the current device. Green shading indicates screen use, with denser shading representing more time.

You can turn either overlay on or off independently.

Screen Time provides totals for intervals of time. The green shading shows how much screen use occurred within an interval, without identifying the exact moments you were using your device.

An iPhone Live Activity also lets you follow the progress of the current hour on the Lock Screen and Dynamic Island.

## Apple Watch

The Watch app includes the same six time periods and both display styles. Watch face complications let you follow the progress of the current hour and day without opening the app.

## Privacy and synchronization

Life Timer can synchronize your lifetime starting date and time and your preference for displaying unit positions through your private iCloud account.

The page you're viewing stays local to each device.

Sleep and Screen Time data remain on the device. Life Timer doesn't upload either to iCloud or share them with the web or Watch apps.

The web app also works without signing in, using settings stored in your browser.

## Development

Life Timer is built with Swift and SwiftUI for Apple devices and HTML, CSS and JavaScript for the web.

| Directory | Contents |
|---|---|
| [`Web/`](https://github.com/ayaksic/lifetimer/tree/main/Web) | Browser application |
| [`Apps/iOS/`](https://github.com/ayaksic/lifetimer/tree/main/Apps/iOS) | iPhone and iPad application, Live Activity and Screen Time extension |
| [`Apps/watchOS/`](https://github.com/ayaksic/lifetimer/tree/main/Apps/watchOS) | Apple Watch application and complications |
| [`Sources/LifeTimerCore/`](https://github.com/ayaksic/lifetimer/tree/main/Sources/LifeTimerCore) | Shared time calculations, settings and synchronization |
| [`Tests/`](https://github.com/ayaksic/lifetimer/tree/main/Tests) | Swift and JavaScript tests |

Run the complete verification suite on macOS with Xcode installed:

```sh
./scripts/verify-all.sh
```

To run just the shared package and web tests:

```sh
./test.sh
```

See [Operations](https://github.com/ayaksic/lifetimer/blob/main/OPERATIONS.md) for build, deployment, synchronization and recovery details.
