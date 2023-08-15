# 現時点（2023/08/15）の設定値

* project [trunk](https://ci.appveyor.com/project/teraterm/trunk-vs2022)
  * slug: trunk-vs2022
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_vs2022_bat.yml?export=raw
  * Build worker image: Visual Studio 2022
* project [trunk_vs2019](https://ci.appveyor.com/project/teraterm/trunk-vs2019)
  * slug: trunk-vs2019
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_vs2019_bat.yml?export=raw
  * Build worker image: Visual Studio 2019
* project [release](https://ci.appveyor.com/project/teraterm/release)
  * slug: release
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_release_bat.yml?export=raw
  * Build worker image: Visual Studio 2022
  * 本当にリリースするときには repository, .yml を "trunk" から "tags/teraterm-5.0" に変更する



# 2023/08/11 の設定値

* project [trunk](https://ci.appveyor.com/project/teraterm/trunk-4t915)
  * slug: trunk-4t915
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://raw.githubusercontent.com/TeraTermProject/teraterm-mirror-gitsvn/trunk/ci_scripts/appveyor_vs2022_bat.yml
  * Build worker image: Visual Studio 2019
* project [trunk_vs2019](https://ci.appveyor.com/project/teraterm/trunk-w6yw6)
  * slug: trunk-w6yw6
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_vs2019_bat.yml?export=raw
  * Build worker image: Visual Studio 2019

### メモ
* trunk の Build worker image が Visual Studio 2019 だけど大丈夫？
  * yml の image は AppVeyor の Setting の "Build worker image" より強い？
* daily で nightly build をつくるなら（もしくは commit をトリガーに自動ビルドするなら）slug を trunk にしたい
* リリース専用 project を作る？リリースごとに project をつくる？それとも今ある project を使い回す？
