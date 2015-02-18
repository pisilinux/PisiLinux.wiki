Sevgili geliştiriciler aşağıdaki kırık paketler duruma göre sürüm yükseltilecek veya yeniden inşa edilecek. 

1. Her durumda paketleri yerelde derleyin
1. Paketlerin ters bağımlılıklarını kurun
1. revdep-rebuild ile kırık paket kontrolü yapın
1. Sonrasında github'a gönderin

_Dear Developers, following broken packages will version bump or rebuild according to the condition._

1. Each case compile them on locale
1. Install rev-dep of packages
1. Check broken packages via revdep-rebuild command.
1. Finaly,commit to github.

**KIRIK PAKETLER/BROKEN PACKAGES**

1. 0ad..............._(broken by gloox)_
1. boswars........... _(broken by lua51 | lua)_
1. digikam........... _(broken by it needs libkface.so.2 from digikam-4.1.0)_
1. fatrat............ _(broken by boost-1.55.0)_
1. FusionSound....... _(broken by ffmpeg)_
1. hedgewars......... _(broken by ffmpeg,lua51 | lua)_
1. kipi-plugins...... _(broken by it needs libmediawiki.so.1 from kipi-plugins-4.1.0)_
1. licq.............. _(broken by it needs libgloox.so.12 from gloox-1.0.10)_
1. lilypond.......... _( it needs libguile.so.17, but libguile.so.17 not belongs to any installed package. kırık değil guile17 kurulu değil)_
1. megaglest......... _(broken by lua51 | lua)_
1. mixx.............. _(broken by protobuf)_
1. mumble............ _(broken by protobuf)_
1. mumble-server..... _(broken by protobuf)_
1. pokerth........... _(broken by protobuf)_
1. qbittorrent....... _(broken by boost-1.55.0, libtorrent)_(boost hatası)
1. retroshare-cli.... _(broken by protobuf)_ +
1. widelands......... _(broken by lua51 | lua)_
1. xmoto............. _(broken by lua51 | lua)_
