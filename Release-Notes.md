> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-shotgun-launchpublish/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.7.1
**2024-Nov-18**

The import for `urllib` has changed, removing the dependency on six and Python 2.

# v0.7.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v0.6.0
**2024-Mar-11**

* Add launch handling for Alias and VRED files
* Drop Python 2.6 support
* Update developer docs

# v0.5.1
**2021-Dec-1**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v0.5.0
**2021-Jun-10**

Rebranded to ShotGrid

# v0.4.1
**2020-Dec-8**

Switches from using the support email alias to pointing to the support site


# v0.4.0
**2020-Jul-15**

Now supports Python 3.

# v0.3.2
**2019-Dec-12**

Adds support for launching Photoshop `.psb` files.

# v0.3.1
**2019-Nov-26**

Adds support for launching files for the following engines: tk-3dsmaxplus, tk-houdini, tk-photoshopcc, and tk-aftereffects.


# v0.3.0
**2017-Nov-09**

Adds support for url-style paths used in zero-config-style publishes from the publish2 app.

# v0.2.1
**2017-Sep-18**

Bug fix for non-Software launchers introduced in the previous release.

# v0.2.0
**2017-Sep-01**

Adds support for Software entity launchers.

# v0.1.16
Added support for multi launch app syntax, needed by the default config.

# v0.1.15
Added hook to allow custom resolution of the published file path

# v0.1.14
Fixed an issue preventing new style publishes to be opened from versions.

# v0.1.13
Fixed an issue with detecting hiero file extensions.

# v0.1.12
Renames and support for the new name Sgtk.

# v0.1.11
Renames and support for the new name Sgtk.

# v0.1.10
Updated to use the configured Published File Entity type.

# v0.1.9
Improved transfer of the context state when launching publishes.

*Details:*
* Now creates a task based context if possible
* Uses new method interfaces in multi-launchapp, falls back to old ones if needed
* Improved hook structure.

# v0.1.8
The default launch hook now stops the launch and errors if a launch app isn't installed for a known file extension.

# v0.1.7
Preparations for Core v0.13

# v0.1.6
Now runs the tank folder creation prior to engine launch.

# v0.1.5
Added support for additional file formats in default hook. Added support for launching apps from a version record.

*Details:*
* Extended the default hook to support fbx (motionbuilder), max (3dsmax) and hrx(hiero) files.
* Added support for versions. A right click menu now also appears on version records. If these records have an associated tank publish, this publish is opened in its associated application.

# v0.1.4
Added photoshop support to the default hook.

*Details:*
psd files will now launch photoshop within the photoshop engine if the photoshop launcher is available.

# v0.1.3
Minor modifications to manifest constraints.

# v0.1.2
Minor changes to work nicely with core v0.12.5

# v0.1.1
Tweaks to the configuration.

# v0.1.0
First Release with the new Tank API.

# v0.0.1
Initial release to the App Store.



























