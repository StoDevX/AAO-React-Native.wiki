When AAO and CARLS both break, and we get messages like

```
[22:35:37]: Certificate 'W9Z8388YTG' (stored in your git repo) is not available on the Developer Portal
[22:35:37]: for the user hawkrives@gmail.com
[22:35:37]: Make sure to use the same user and team every time you run 'match' for this
[22:35:37]: Git repository. This might be caused by revoking the certificate on the Dev Portal

[!] To reset the certificates of your Apple account, you can use the `fastlane match nuke` feature, more information on https://docs.fastlane.tools/actions/match/
```

When that happens, it's usually because one app or the other ran `fastlane match nuke`.

Because each app has its own repo, and each app has its own provisioning profiles, and because `match nuke` clears _all_ profiles from iTC, when one app nukes it wipes out the other's profiles too — _but_ the other `match` doesn't know that, so the above error comes from (eg) CARLS looking for `W9Z8388YTG` when AAO's `nuke` wiped it out.

The solution to this, I have found, is to clone the appropriate `keys` repo and _manually_ erase the `profiles/` and `certs/` folders from the HEAD. (They can stay in the history.)

Once you do that, the next run of `fastlane match appstore` will correctly generate new profiles for the problematic app.