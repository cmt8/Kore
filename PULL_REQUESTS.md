# Splitting xbmc/Kore#1076 into 10 pull requests

Each branch builds on the one before it, so open and merge them in this order. Fill in the `TODO` parts before posting: the number of the previous PR, and screenshots where there are any.

| # | Branch | Title | Files | Lines |
|---|---|---|---|---|
| 1 | `md3/01-toolchain` | build: update to AGP 8.10.1, Gradle 8.11.1 and compileSdk 36 | 6 | +21 / −12 |
| 2 | `md3/02-instrumented-tests` | test: make the instrumented UI suite compile and run, add screenshot capture | 31 | +700 / −77 |
| 3 | `md3/03-md3-foundation` | feat: Material 3 theme foundation and edge-to-edge | 20 | +969 / −304 |
| 4 | `md3/04-navigation-drawer` | feat: Material 3 navigation drawer | 21 | +512 / −139 |
| 5 | `md3/05-media-lists` | feat: Material 3 media lists | 28 | +779 / −333 |
| 6 | `md3/06-media-details` | feat: Material 3 media details | 23 | +822 / −436 |
| 7 | `md3/07-hosts` | feat: Material 3 host manager and host wizard | 30 | +943 / −324 |
| 8 | `md3/08-settings` | feat: Material 3 settings, about and send text dialogs | 28 | +678 / −55 |
| 9 | `md3/09-now-playing` | feat: Material 3 now playing, queue and remote screens | 60 | +1485 / −1173 |
| 10 | `md3/10-swipe-remote` | feat: add an optional swipe remote | 25 | +1074 / −17 |

## PR 1: `md3/01-toolchain`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/01-toolchain?expand=1)

**Title**

```
build: update to AGP 8.10.1, Gradle 8.11.1 and compileSdk 36
```

**Description**

````markdown
Part 1 of 10, split from #1076 as suggested there.

Material Components 1.14.0, which the Material 3 work needs, requires a newer compileSdk, and compileSdk 36 needs a newer Android Gradle plugin.

- AGP 8.1.3 -> 8.10.1, Gradle 8.4 -> 8.11.1 with a pinned checksum
- compileSdk 34 -> 36; targetSdk and minSdk are unchanged
- Set Java 17 source and target compatibility explicitly
- Move the BuildConfig flag from gradle.properties, where it is deprecated, to app/build.gradle
- Update the Dockerfile and the building section of the README to match

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The androidTest sources do not compile on master, before or after this PR. The next PR fixes that.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 2: `md3/02-instrumented-tests`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/02-instrumented-tests?expand=1)

**Title**

```
test: make the instrumented UI suite compile and run, add screenshot capture
```

**Description**

````markdown
Part 2 of 10, split from #1076. It builds on part 1 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last two commits.

**Test fixes.** The androidTest sources did not compile, and once they did, the tests that open a media screen crashed before reaching their assertions.

- Fix the compile errors in SlideUpPanelTests and EspressoTestUtils.
- Use hamcrest-library 1.3, the version of the hamcrest-core that JUnit brings in. hamcrest-library 2.2 is an empty artifact, so Matchers was missing from the test classpath.
- AbstractTestClass launches the activity only after the test host, preferences and database are set up. Previously the rule launched each activity before setUp() had added a host, so media activities crashed with an NPE on the missing HostConnectionObserver.
- Collapse the notification shade before each test: an expanded shade takes window focus, so Espresso ignores input.
- Bound the busy loops in Utils.openDrawer and ViewActions.slideSeekBar so a failure fails the test instead of hanging the run.
- Wait for the ViewPager2 to settle after selecting a tab, and match only the displayed view when clicking a menu item.
- Make the mock player report Kodi-style player ids and playlist positions, and handle library items and relative seeks.
- Give debug builds the applicationId org.xbmc.kore.debug and the name Kore Debug, so the tests, which replace the saved hosts and preferences, never touch a regular Kore installation. The provider authority now follows the applicationId; it is unchanged for release builds.

**Screenshot capture.** ScreenshotTest opens each main screen, populated by the mock server and database fixtures, and saves a PNG per screen for the dark and light theme variants to the app's external files dir. It gives reviewers before and after images for UI changes.

It is excluded from the default connectedDebugAndroidTest run, selected with -PscreenshotTests, and skipped unless the runner argument screenshots=true is given. A minimal Files.GetSources handler is added to the mock server so the file browser is populated.

App code is untouched apart from two changes the debug `applicationId` needs: the provider authority follows it, and `activity_generic_media.xml` names `HideOnVerticalScrollBehavior` with its full package, because a relative name is resolved against the applicationId.

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

To run them: `./gradlew connectedDebugAndroidTest`. The capture is described in `app/src/androidTest/README.md`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 3: `md3/03-md3-foundation`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/03-md3-foundation?expand=1)

**Title**

```
feat: Material 3 theme foundation and edge-to-edge
```

**Description**

````markdown
Part 3 of 10, split from #1076. It builds on part 2 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Groundwork for restyling the app screen by screen. It changes colours, shapes and system bars everywhere, but no screen layout yet.

- Material Components 1.10.0 -> 1.14.0
- Define the full Material 3 colour role set, including the surface container roles, for all eight colour themes. The missing roles fell back to the library's purple-ish defaults.
- Add shape, type and spacing scales and shared Widget.Kore component styles, which the following changes use
- Draw every activity edge-to-edge from BaseActivity, with transparent system bars. The shared layouts get their insets in one place, UIUtils.applyDefaultWindowInsets; lists and detail screens scroll behind the navigation bar. RemoteActivity keeps handling its own insets.
- Hide the expanded content of the now playing panel while it is collapsed, as it would show behind the navigation bar

Until the following PRs are in, screens keep their old layouts with the new colours.

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: list and detail screens with gesture and with 3-button navigation, light and dark, and the now playing panel.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 4: `md3/04-navigation-drawer`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/04-navigation-drawer?expand=1)

**Title**

```
feat: Material 3 navigation drawer
```

**Description**

````markdown
Part 4 of 10, split from #1076. It builds on part 3 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Restyle the navigation drawer with the shared Material 3 shapes, colours and type.

- Draw the drawer as a rounded sheet that covers the full height of the screen, behind the system bars
- Show the current host in a tonal header card with its connection status
- Mark the current section with a pill, and use a proper divider row
- Mirror the sheet's rounded corners for right-to-left layouts
- Remove the old drawer shadow images and the styles only the drawer used

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: switching hosts from the header, and a right-to-left language.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 5: `md3/05-media-lists`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/05-media-lists?expand=1)

**Title**

```
feat: Material 3 media lists
```

**Description**

````markdown
Part 5 of 10, split from #1076. It builds on part 4 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Restyle the movie, TV show, music, PVR, file, favourite and add-on lists.

- Rows become rounded tonal containers with the shared list type and spacing
- Lists scroll behind the navigation bar, and the app bar and tabs tint together when the visible list is scrolled
- Empty, loading and error states get an icon, a title and a message, with a refresh button when pulling to refresh is possible
- PVR guide days are section headers that span all columns, and no longer open a details dialog
- Columns are computed from the width inside the list's padding
- RatingBar takes its colours from Widget.Kore.RatingBar

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: scrolling and fast scrolling, empty lists, pull to refresh, the PVR guide, tablet and landscape column counts.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 6: `md3/06-media-details`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/06-media-details?expand=1)

**Title**

```
feat: Material 3 media details
```

**Description**

````markdown
Part 6 of 10, split from #1076. It builds on part 5 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Restyle the movie, TV show, episode, album, artist, music video and add-on detail screens, and the cast list.

- Show the fanart as a hero that fades as the page scrolls, with the poster overlapping it. Without artwork the hero collapses.
- Add a Play button to the action row, in place of the floating button, with the other actions as icon buttons that have tooltips. The row stacks when the Play label does not fit beside them.
- Put the description, cast, seasons and albums under section headers instead of dividers, and add a header to the songs of an album
- Size cast cards from their column, so incomplete rows keep their proportions
- Remove unused styles, drawables and FadeOutOnVerticalScrollBehavior

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: items with and without fanart, long titles, the download and "watched" actions, and the shared element transition from the lists.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 7: `md3/07-hosts`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/07-hosts?expand=1)

**Title**

```
feat: Material 3 host manager and host wizard
```

**Description**

````markdown
Part 7 of 10, split from #1076. It builds on part 6 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Restyle the host list, the add host wizard and the edit host screen.

- Host rows become tonal cards, with the current host highlighted
- Split the wizard's messages into a lead paragraph and step cards, so the instructions are easier to follow. The strings are unchanged.
- Use Material text fields in the manual configuration, and show validation errors on the field as well as in the snackbar
- Replace the deprecated ProgressDialog with a Material dialog
- Wizard pages and the host list draw behind the system bars, and keep the buttons and the focused field above the keyboard
- Remove the wizard's own title colours and the styles only these screens used

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: adding a host through discovery and by hand, validation errors, and typing with the keyboard open.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 8: `md3/08-settings`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/08-settings?expand=1)

**Title**

```
feat: Material 3 settings, about and send text dialogs
```

**Description**

````markdown
Part 8 of 10, split from #1076. It builds on part 7 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Restyle the settings screen and the dialogs.

- Group each category's preferences in one rounded container, and give them icons
- Use Material dialogs for list and multi-select preferences
- Let the settings scroll behind the navigation bar, with an app bar that tints on scroll
- Restyle the about and send text dialogs

No preference is added, and no default changes.

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: each list and multi-select dialog, and that settings kept their values.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 9: `md3/09-now-playing`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/09-now-playing?expand=1)

**Title**

```
feat: Material 3 now playing, queue and remote screens
```

**Description**

````markdown
Part 9 of 10, split from #1076. It builds on part 8 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Restyle the now playing screen, the queue, the mini player, the volume dialog and the frame around the remote's button pad.

- Replace the page indicator dots of the remote with Now playing, Remote and Queue tabs. Swiping between the pages still works.
- Show the host name and connection status in the remote's toolbar
- Restyle the queue rows and the highlight of the playing item, and allow dragging items by a handle
- Fix the queue sometimes showing as empty after a rotation while playing
- Draw the three pages behind the navigation bar
- The button pad and its behaviour are unchanged, but it now shrinks on screens that are too short for it instead of overlapping the panel above
- Remove CirclePageIndicator and resources that are no longer used
- Open the remote's pages through the tabs in PlaylistTests and ScreenshotTest

This is the largest of the restyle PRs. Nearly half of the deleted lines are `CirclePageIndicator` and its styles.

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch.

Worth a look on a device: dragging queue items by the handle and by long press, rotating on each tab, and the button pad on a small phone and in landscape.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## PR 10: `md3/10-swipe-remote`

[Open this PR](https://github.com/xbmc/Kore/compare/master...cmt8:Kore:md3/10-swipe-remote?expand=1)

**Title**

```
feat: add an optional swipe remote
```

**Description**

````markdown
Part 10 of 10, split from #1076. It builds on part 9 (#TODO), so until that is merged this also shows its commits. The changes to review here are the last commit.

Add a touchpad that can replace the remote's button pad. It is off by default: the button pad stays as it is unless Swipe remote is turned on in Settings.

- Tap selects, hold opens the context menu, and dragging moves through items. Faster drags cross more items, and holding at an edge repeats.
- A two finger horizontal swipe seeks one small step if the item playing can seek. This needs the canseek player property, now requested from Kodi.
- Back, Menu and Info are buttons below the pad
- Left, right, up and down are available as accessibility actions
- While the touchpad is on, swiping no longer changes between the remote's pages, since a horizontal drag navigates Kodi. The tabs still do.
- Send each direction with a new JSON-RPC id, as several can be in flight

The touchpad is written in Kotlin with Compose, so this adds the Kotlin and Compose plugins and libraries. The gesture recognition is plain Kotlin with unit tests, and the instrumented tests cover the touchpad next to the existing button pad tests.

With the setting off, the button pad is shown exactly as before and the touchpad stays empty and hidden. The Compose libraries add about 1.5 MB to the release APK (5.9 to 7.4 MB), so I understand if you would rather discuss this one separately. None of the other PRs depend on it.

### Screenshots

TODO

### Testing

`assembleRelease`, `lintRelease` and `testDebugUnitTest` pass. The instrumented tests compile, but I have not run them on a device for this branch. The gesture recognition has local unit tests (`RemoteGestureTest`).

Worth a look on a device: turning the setting on and off while the remote is open, swiping, holding at an edge, two finger seeking during playback, and TalkBack.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_019twRmVSrij9TfwhHeydA6P
````

## Draft reply on #1076

````markdown
Thanks for taking a look, and yes, I'd still like to get this in. I've split it into 10 smaller PRs following your order:

1. Build toolchain update
2. Instrumented UI test fixes and screenshot capture
3. Material 3 foundation: theme, colours, shapes and edge-to-edge, before any screen is redesigned
4. Navigation drawer
5. Media lists
6. Media details
7. Host manager and wizard
8. Settings and dialogs
9. Now playing, queue and the frame around the remote
10. Swipe remote, now an optional setting that is off by default. The existing button pad stays.

The later fixes are folded into the PR they belong to. Two changes to defaults are no longer part of this: new installs keep following the system theme, and vibration stays off.

Each one builds on the previous, so I'll open them in order as the earlier ones are merged. I'll close this PR once the first ones are up.
````
