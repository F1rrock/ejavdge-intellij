# Changelog

## [1.2.1] - 2026-12-25

### Fixed

- Local Probe and Probed Submit accept Windows CRLF line endings in program output when comparing against contest examples.

### Changed

- Update the EJavdge dependency to `v1.0.4`.
- Add a [Russian student guide](https://github.com/F1rrock/ejavdge-intellij/blob/v1.2.1/docs/student-guide-ru.md) for installing the plugin and working with contests.

## [1.2.0] - 2026-12-17

### Added

- Open contest actions from the **EJavdge** dropdown next to the project selector in the new UI.
- **Local Probe** and **Probed Submit** show the given input, expected output, and actual output on the first sample mismatch.

### Changed

- The toolbar menu uses the ejudge logo at standard and Retina resolutions. The **EJavdge** console has a terminal icon for light and dark themes.
- Updated the EJavdge dependency to `v1.0.3`, which includes experimental HTTPS support on port `443`.

## [1.1.0] - 2026-11-21

### Added
- **Probed Submit** runs the local samples before submitting the original source.
  A failed local check stops the submission.
- Added screenshots and a guide covering plugin setup and contest workflows.

### Changed
- Contest actions run in the background so you can keep using the editor.
  Failures are shown in an EJavdge error dialog.
- Updated the plugin and tool window icons.
- **Download Attachments** is now **Download Local Test Files**. It saves
  files linked for local testing into the selected solution's Sources Root.
  **Local Probe** and **Probed Submit** use that same working directory.
  If you added the old download action to your toolbar, add it again under
  its new name.
- Updated the EJavdge dependency to `v1.0.2`.
- The build uses the Gradle 9.8.0 wrapper and targets IntelliJ IDEA 2023.3
  (build 233) or newer.

## [1.0.0] - 2026-09-30

### Added
- Initial release
