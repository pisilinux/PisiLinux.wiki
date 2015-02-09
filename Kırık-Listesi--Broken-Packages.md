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

1. boswars _(broken by lua51 | lua)_
1. celestia _(broken by lua51 | lua)_ **source en son 2011-06-06 de yayınlanmış, en son 2013-04-25 de commit edilmiş**
1. clementine _(broken by protobuf)_
1. fatrat _(broken by boost-1.55.0)_
1. flightgear _(broken by OpenSceneGraph)_
1. FusionSound _(broken by ffmpeg)_
1. hedgewars _(broken by ffmpeg,lua51 | lua)_
1. libtorrent _(it needs libtorrent-rasterbar.so.7 from libtorrent-0.16.19)_
1. lilypond _(it needs libguile.so.17, but libguile.so.17 not belongs to any installed package.)_
1. lyx _(broken by boost-1.55.0)_ **texlive-2014'ün hazır olması beklenecek**
1. megaglest _(broken by lua51 | lua)_
1. mixxx _(broken by protobuf)_
1. mumble-server _(broken by protobuf)_
1. netcdf _(broken by hdf5)_
1. pingus _(broken by boost-1.55.0)_ +
1. pokerth _(broken by protobuf)_ +
1. python-pytables _(broken by hdf5)_
1. qbittorrent _(broken by boost-1.55.0, libtorrent)_(boost hatası)
1. retroshare-cli _(broken by protobuf)_ +
1. scientificpython _(broken by libhdf5)_ 
1. simgear _(broken by OpenSceneGraph)_
1. smc _(broken by boost-1.55.0)_
1. widelands _(broken by lua51 | lua)_
1. xmoto _(broken by lua51 | lua)_
