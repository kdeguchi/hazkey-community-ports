# hazkey-community ports for FreeBSD

hazkey-community (https://github.com/presire/hazkey-community) ports for FreeBSD.

I can guarantee that Fcitx5 which I use regularly will work, but I can't guarantee that the others will work, only that poudriere will build everything.

# ports overlay method

Add in your `/etc/make.conf` as follows:

`OVERLAYS+=/your/download/directory/hazkey-community-ports`

If you use poudriere, you may need to add to `/etc/make.conf` as follows:

    .ifndef POUDRIERE_BUILD_TYPE
    OVERLAYS+=/your/download/directory/hazkey-community-ports
    .endif
