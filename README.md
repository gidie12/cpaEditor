# CPA Editor

> **This project moved.** The CPA Editor is now the **CPA Architect Editor**: free to use, with Pro features for a
> license key. Download new versions from [gidie12/cpa-architect-releases](https://github.com/gidie12/cpa-architect-releases/releases/latest).
> Release v2.0.0 of this repository is that editor, so the update check of older versions finds it; after that, updates
> come from the new location. This repository keeps the Python version for reference and gets no new releases.

Desktop application (Tkinter) for viewing and editing ebXML CPA files (Collaboration Protocol Agreement, `cpp-cpa-2_0.xsd`).

![CPA Editor with the Certificates tab open](docs/images/certificates.png)

## Setup

Python 3.11 is used for development and for the Windows and macOS builds.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

Use **Load CPA** to open a CPA file and **Save CPA** to write the edited CPA to a file. The CPA is saved as UTF-8 with an XML declaration; the extension `.xml` is added when none is given. The CPAId is proposed as file name. When the CPAId has not been changed since the CPA was loaded, a popup asks whether to save anyway; **No** stops the save, so you can change the CPAId on the **General** tab first.

**Show Changes** opens a window with the differences between the loaded CPA and the CPA as it is now: removed lines in red, added lines in green, with the changed words darker. Long lines are wrapped and unchanged lines around a change are grey. The CPA as it was loaded stays the base, also after saving.

**Save CPA** first shows the same changes in a window with **Save...** and **Cancel**; the file name is asked only after **Save...**. Without changes the window is skipped.

A step-by-step guide is available in English (`docs/how-to-use.en.md`) and Dutch (`docs/how-to-use.nl.md`). Inside the application the guides and this readme are in the **Help** menu.

## Tabs

- **General**: CPA id, status, party names, party ids, start date and end date
- **Collaboration Role (experimental)**: per partner the services with their Send and Receive actions (action, channel, package, OtherPartyActionBinding); wrong references are marked red. Add, change and delete Service actions (with the mirrored action at the other partner) and Collaboration Roles
- **Transport**: transport elements of both partners
- **Comment**: comments in the CPA
- **XML editor**: the complete CPA as an editable tree
- **Certificates**: certificates and KeyInfo of both partners, details of each certificate (common name, expiry date, issuer), unused certificates in grey, upload of a new certificate chain, download of a certificate chain as PEM file
- **CPA Validation**: validates the CPA against the schema

Every partner has the same colour on all tabs: the first partner of the CPA (partner A) light blue and the second (partner B) light red, on the partner rows of the Collaboration Role, Transport and Certificates tabs.

Loading another CPA replaces the content of all tabs, including the validation result and any selected item.

## Screenshots

The screenshots show the test CPA `application/tests/resources/cpas/full_test_cpa.xml`.

**General**

![General tab](docs/images/general.png)

**Collaboration Role**

![Collaboration Role tab](docs/images/collaboration_role.png)

![Add Service action dialog](docs/images/service_action_dialog.png)

**Transport**

![Transport tab](docs/images/transport.png)

**Comment**

![Comment tab](docs/images/comment.png)

**XML editor**

![XML editor tab](docs/images/xml_editor.png)

**Certificates**

![Certificates tab](docs/images/certificates.png)

**CPA Validation**

![CPA Validation tab](docs/images/validation.png)

In the application the README and the guides are shown without images.

## Zulu time and local time

Dates in a CPA are normally written in Zulu time (UTC), recognisable by the `Z` at the end. On the **General** tab the start date and end date are shown below their fields in both notations: in Zulu time and in the timezone set on the computer, for example `Zulu: 2026-10-09T10:44:32Z    Local: 2026-10-09 12:44:32 CEST (UTC+02:00)`. Both are the same moment. A message is shown instead when the date is not valid or has no timezone.

## Set start date to now

On the **General** tab, the button **Set to now** below the start date sets the start date of the CPA to the current date and time in UTC, written as `YYYY-MM-DDTHH:MM:SSZ`.

## Set end date from certificates

On the **General** tab, the button **Set from certificates** below the end date sets the end date of the CPA to the expiry date of the certificate that expires first.

- Every certificate in the CPA counts: both partners and the whole chain (leaf, intermediate and root).
- The end date is written as `YYYY-MM-DDTHH:MM:SSZ` (UTC), in the field and in the `End` element of the CPA.
- The log shows which certificate determined the date: type, subject and certId.
- A warning is logged when that certificate has already expired, because the end date is then in the past.
- Without certificates in the CPA an error is logged and the end date is left unchanged.

A certificate without the CA flag is a leaf, a CA certificate issued by itself is a root, and any other CA certificate is an intermediate.

## Certificate details

On the **Certificates** tab, open a **CertId** row to see a **Certificate** row for every certificate of its KeyInfo, leaf first, for example `Certificate (leaf)` with `partner.example.com - expires 2027-03-01T12:00:00Z`.

- Open the **Certificate** row for the common name, subject, issuer, serial number (hexadecimal) and the dates **Valid from** and **Valid until** in Zulu time.
- An expired certificate is marked with `(EXPIRED)` behind its expiry date.
- The details are updated after **Upload Certificate**.

## Which certificates are used

On the **Certificates** tab, a certificate that no element of the CPA refers to is shown in grey. Certificates in the normal text colour are in use.

- Every element with a `certId` counts as a reference: `ClientCertificateRef`, `ServerCertificateRef`, `SigningCertificateRef`, `EncryptionCertificateRef`, `ApplicationCertificateRef` and `AnchorCertificateRef`.

## Download a certificate

On the **Certificates** tab, right-click a **KeyInfo** row and choose **Download Certificate** to save its certificates as a PEM file. The file contains every certificate of that certId in the order of the CPA (leaf first) and can be uploaded again with **Upload Certificate**. The default file name is the certId.

## Log

The log below the tabs shows what the application did. Drag the line between the tabs and the log up or down to make the log larger or smaller; the log keeps that height when the window is resized.

## Debug messages

The checkbox **Show debug messages** below the log, next to the Save, Load and Show Changes buttons, switches debug messages in the log on and off. It is off by default and is not remembered after closing the application. Info, warning and error messages are always shown.

With debug messages on, **Set from certificates** also lists every certificate with its common name and end date, ordered from first to last to expire:

```
DEBUG - Certificate 1/3: partner.example.com expires 2027-03-01T12:00:00Z (leaf, certId PartnerA_ServerCert)
DEBUG - Certificate 2/3: Example Intermediate CA expires 2031-06-15T00:00:00Z (intermediate, certId PartnerA_ServerCert)
DEBUG - Certificate 3/3: Example Root CA expires 2040-01-01T00:00:00Z (root, certId PartnerA_ServerCert)
INFO - End date set to 2027-03-01T12:00:00Z: expiry of leaf certificate 'CN=partner.example.com' (certId PartnerA_ServerCert)
```

A certificate that is used under more than one certId is listed once per certId.

## Check for updates

Every time the application starts, it compares the running version with the latest release on GitHub (`gidie12/cpaEditor`). When a newer version exists, a popup shows both versions with the buttons **Download** and **Skip**.

- **Download** opens the download in the browser: on Windows the executable of the latest release (for example `CpaEditor-1.2.0.exe`), on other systems the release page, which also has the macOS application. The application itself does not download, install or run anything.
- **Skip** closes the popup. It is shown again at the next start as long as a newer version exists.
- At startup nothing is shown when the version is up to date or when the check fails (no network); with debug messages on, the outcome is in the log.
- **Help > Check for updates** runs the same check on request and always shows the result in the log.
- Prereleases (release candidates and the nightly build) are never offered: GitHub does not return them as the latest release. A release candidate such as `1.1.0-rc.1` is offered release `1.1.0`; a nightly build such as `1.0.5+nightly.20261029.abc1234` is offered the next release, `1.0.6` or later.
- The check runs in the background and is one request for the public release information; nothing about the CPA or the user is sent.
- The server certificate is verified with the certificates trusted by the operating system.
- Without network access an error is logged and nothing else happens. `[Errno 11001] getaddrinfo failed` (Windows) means `api.github.com` could not be found: there is no internet connection, or the network only reaches the internet through a proxy. On Windows the check is then repeated with the internet settings of Windows (WinINet), which handle a proxy the way the browser does: an automatic configuration script (PAC), automatic detection and a login with the Windows account. On other systems set the `HTTPS_PROXY` environment variable. When both attempts fail, the log shows both errors and points to the release page.

The running version is shown in the title bar, for example `CPA Editor v1.0.2`, and is defined in `application/version.py`. It is the release the code belongs to: the same number as the release tag on GitHub. A release build takes the version from its tag: the workflow overwrites `application/version.py` for `v*` tags, so tag `v1.2.3` produces version `v1.2.3` and tag `v1.2.3-rc.1` version `v1.2.3-rc.1`. A nightly build is numbered after the latest release, for example `v1.0.5+nightly.20261029.abc1234`. For running from source, update the file by hand when a release is made.

The Windows build puts this version in the name of the executable, for example `CpaEditor-1.0.2.exe`, and writes it into the file (**Properties > Details** in Windows Explorer): **File version** and **Product version** show the full version text, and the numeric file version leaves out the prerelease or nightly label (`1.0.5+nightly.20261029.abc1234` becomes `1.0.5.0`).

## Report a bug

**Help > Report a bug** opens a new bug report on GitHub (`gidie12/cpaEditor`) in the browser, with the version and the operating system already filled in. The form asks what you did, what you expected, what happened instead and for the lines of the log. A GitHub account is needed to send it. The application sends nothing itself; do not attach the CPA, it holds data of your partners. The form is defined in `.github/ISSUE_TEMPLATE/bug_report.yml`.

## Tests

```bash
python -m unittest discover -s application/tests -p "Test*.py"
```

## Build the Windows executable

```bash
pip install -r requirements-build.txt
pyinstaller --noconfirm cpaEditor.spec
```

The executable is written to `dist/`, named after the version in `application/version.py`, for example `dist/CpaEditor-1.0.2.exe`. The GitHub workflow `Build executables` runs the same build for pull requests and for `v*` tags.

On macOS the same command writes `dist/CpaEditor.app`. The workflow zips it to `CpaEditor-<version>-macos.zip`, also part of every release. It is built for Apple silicon and is not signed with an Apple Developer ID, so macOS blocks it at the first start: right-click the application and choose **Open**, or choose **Open Anyway** in **System Settings > Privacy & Security**.

### Releases, prereleases and nightly builds

- **Release**: push a tag such as `v1.2.3`. The workflow publishes a release with `CpaEditor-1.2.3.exe`; it becomes the latest release and is offered as an update.
- **Prerelease**: push a tag with a label, such as `v1.2.3-rc.1`. The release is marked as prerelease and is not offered as an update.
- **Nightly build**: every night the default branch is built and published as the prerelease `nightly` (tag `nightly`), replacing the previous one. Nothing is built when the branch did not change. To build another branch, run the workflow by hand (**Actions > Build executables > Run workflow**) with **Publish this build as the nightly prerelease** checked, or:

```bash
gh workflow run build-windows.yml --ref <branch> -f nightly=true
```

The nightly build is at https://github.com/gidie12/cpaEditor/releases/tag/nightly and is not offered as an update.
