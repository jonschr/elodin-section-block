## 1.7.7

-   Fix the mobile overlap reset allowing background layers to cover earlier sections and hide hero images. Keep sections relatively positioned so background images and videos remain contained.
-   Update the asset version so browsers load the corrected overlap script.

## 1.7.6

-   Updating bundled ACF to 6.2.7

## 1.7.5

-   Fixing a php notice in php 8.2 (needle/haystack order)

## 1.7.4

-   Updating bundled ACF to 6.0.3

## 1.7.3

-   Updating bundled ACF

## 1.6.3

-   Improvements to background color matching: changing colors to uppercase before comparing them. This results in more consistent application of background color classes to sections.

## 1.6.2

-   Took javascript vars for overlap sections back out of the global namespace

## 1.6.1

-   Bugfix: Accidentally enabled editing of the section custom fields. Fixed that.

## 1.6.0

-   Improved handling for padding on nested sections (preserve it if there's a background, don't if not)
-   Addition of automatic handling for negative margin sections when another section precedes it

## 1.5.1

-   Adding capabilities for negative margins and for javascript-based overlaps

## 1.5.0

-   Adding new capability for when padding top or bottom is 0 while alignment is also set to top and bottom. In those specific cases the default padding on mobile should be ignored.

## 1.4.2

-   Bugfix on mobile for blurry background images when something is background-position: fixed and background-position:cover on mobile (removing fixed positioning for mobile)

## 1.4.1

-   Preventing ACF from loading twice (turns out they don't already do that automatically!)

## 1.4.0

-   Bugfix: refixing the naming bug from 1.3.1, which was accidentally reverted

## 1.3.2

-   Fixing a php notice if there was no image fallback set with a background video

## 1.3.1

-   Bugfix: accidental naming convention error fixed (function redeclared)

## 1.3.0

-   Improving the logic for padding a bit to try to not output bad CSS but to also consistently work even with 0 values
-   Looking through the code for other zero-value issues
-   Adding in code to allow for better synching of ACF fields
-   Fixing the muting on the video on the backend of sites
-   Adding Vimeo video capabilities

## 1.2.0

-   Adding the fields for syncing

## 1.1.4

-   Zero value was being treated as empty for mobile min height, allowing junk code to output temporarily (duct tape solution)

## 1.1.3

-   Bugfix: whoops, was outputting test code

### 1.1.2

-   Bugfix: some useless css was outputting because a check was finding that variables were set, even through they were empty. We now check for empty variables instead

### 1.1.1

-   Bugfix: moving the order that things are loaded so that ACF is available whether installed or not

### 1.1.0

-   Adding ACF to the plugin

### 1.0.9

-   Adding min-height property for mobile only
-   Adding background texture capability

### 1.0.8

-   BUGFIX: pushing a fix for when values are zero (whoops)!

### 1.0.7

-   BUGFIX: pushing a fix for some sites which were getting an accidentally grayscaled background when an update was pushed after the site was already set up.

### 1.0.6

-   Add background saturation setting

### 1.0.5

-   Fixing php notice for an undefined variable, already present but not being used in the current release

### 1.0.4

-   Adding dashed lines on the backend to add clarity as blocks are being moved/edited

### 1.0.3

-   BUGFIX: bail on getting the colors if the theme doesn't declare any

### 1.0.1

-   Updating how we load fields to remove the json sync (seems easy to run into conflicts), just loading from php instead.
-   Minor fixes to a few fields with bad defaults.

### 1.0

-   Initial commit
