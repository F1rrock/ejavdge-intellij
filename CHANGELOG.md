# Changelog

## [1.1.1-https-preview.1] - 2026-12-15

### Added
- Experimental HTTPS support for ejudge servers on port `443` through the
  EJavdge dependency update to `v1.0.3-https-preview.1`. Connections to other
  ports use HTTP.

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
