[<-- Main 'Table of content'](Home#table_of_content)
 
[<-- 'Building of QGIS 3.* versions'](Building-QGIS-3#topics)

[<-- 'Building QGIS 3.0 from scratch'](Building-QGIS-3.0-from-scratch#topics)

[<-- 'Building QT 5 from scratch'](Building-QT-5-from-scratch#topics)

[--> 'Download the source'](#download_source)

[--> 'Configuration'](#configuration)

[--> 'Build and install'](#build)

---

**Download the source**
<a name="download_source"/>

**Step 1**) create the directory where the QGIS 3.0 source should be stored:

```c
mkdir git_qgis
cd git_qgis
```

**Step 2**) Clone the git repository:
* this can take a while to compleate
```c
git clone git@github.com:qgis/QGIS.git
```

You should now have a **QGIS** directory
```c
cd QGIS
```

**Step 3**) checkout the QGIs branch needed (here master)
* with the QT git, we used `git tag`, here we must use `git branch`

**parameters**
* `-a` will show the local and remote branches
* `-r` will show only the remote branches (without `-a` or `-r` only the local branches)
* `-vv` will also show the last commit text

If you wish to see only the 'release' branches_
```c
git branch -a -vv | grep release

  remotes/origin/release-0_0_11    20bbfac This commit was manufactured by cvs2svn to create tag 'Release-0_0_11'.
  remotes/origin/release-0_0_12    137561e This commit was manufactured by cvs2svn to create tag 'Release-0_0_12'.
...
  remotes/origin/release-2_16      fd081c8 [style dock] emit widgetChanged() when raster palette labels updated
  remotes/origin/release-2_18      af74635 fix build (followup 737719e)
  remotes/origin/release-2_4       fe0a303 Merge pull request #1526 from jarl-dk/release-2_4
  remotes/origin/release-2_6       22efb06 backport e04570cc89d30f38430a5e71cfb795971c40afe0
  remotes/origin/release-2_8       44c948b [processing] add support for GDAL 2.x in raster tools (refs #14858)
```

In most cases the `master` is needed
* and is normally downloaded and activated (`checkout`) during the `clone`

```c
git branch -vv

* master 4b041d6 [origin/master] Improve docs
  origin 4b041d6 Improve docs

```

The `*` before the branch-name implies which branch has been checked-out (i.e. is active)

**Step 3**) create a build directory
* this directory will contain all the files needed to build and install the project
   * without touching the original source code

```c
mkdir build_master
cd build_master

qmake -v
QMake version 3.0
Using Qt version 5.7.1 in /home/mj10777/000_links/apps_local/libQt571/lib
```

***

**Configuration**
<a name="configuration"/>

From **inside** the build directory
With
**ccmake ..**  will be called

* `..` tells ccmake to read the `QGIS/CMakeLists.txt` file that is needed

```c
ccmake ..
```

A console dialog will opened and show **EMPTY CACHE**

Further down
* **Press [c] to configure**
   * `c` will start the configuration looking for everything it needs
      * if something cannot be found: `Errors occurred during the last pass`will be shown
         * with a corresponding error text
   * `Press [e] to exit help` 
      * will show the configuration dialog, where corrections can be made

```c
 CMake Error at cmake/FindQCA.cmake:59 (message):
   Could not find QCA
 Call Stack (most recent call first):
   CMakeLists.txt:282 (FIND_PACKAGE)
```

After pressing `e`
* a list of the parameters (left) and the values (right) will be shown
   * look for (in this case) for **QCA**

```c
 QCA_INCLUDE_DIR                 /usr/include/QtCrypto                                                                               
 QCA_LIBRARY                     *QCA_LIBRARY-NOTFOUND 
```

Here, ccmake, found the QT4 version of this library
* caused by the source installing the `include` files in **libQt571/include/Qca-qt5/QtCrypto**

Adapt the entries to the correct values:

```c
 QCA_INCLUDE_DIR                 /home/mj10777/000_links/apps_local/libQt571/include/Qca-qt5/QtCrypto                                
 QCA_LIBRARY                     /home/mj10777/000_links/apps_local/libQt571/lib/libqca-qt5.so
```

Here I noticed that for `QScintilla` 
* the correct `include` directory was found
   * but the QT 4 version of the library

```c
 QSCINTILLA_INCLUDE_DIR          /home/mj10777/000_links/apps_local/libQt571/include                                                 
 QSCINTILLA_LIBRARY              /usr/lib/x86_64-linux-gnu/libqscintilla2.so 
```

**Warning:** never mix the QT 4 and QT 5
* everything should be **QT 5**

```c
 QSCINTILLA_INCLUDE_DIR          /home/mj10777/000_links/apps_local/libQt571/include                                                 
 QSCINTILLA_LIBRARY              /home/mj10777/000_links/apps_local/libQt571/lib/libqscintilla2_qt5.so
```

Now press `c` again to continue the configuration
* now it complains that it cannot find **QWT_INCLUDE_DIR**, which was also install

```c
 QWT_INCLUDE_DIR                  /home/mj10777/000_links/apps_local/libQt571/qwt-6.1.3/include                                       
 QWT_LIBRARY                      /home/mj10777/000_links/apps_local/libQt571/lib/libqwt.so
```

Now press `c` again to continue the configuration
* now completes correctly and shows a new menue: **Press [g] to generate and exit**

Before pressing `g`, check all the entries
* that everything was correctly found
   * i.e. no QT4 libraries etc.
* `Press [t] to toggle advanced mode` will show you the complete list

```c
 WITH_ASTYLE                      OFF
```
Should be set to **ON**

After any change, `c` must again be pressed
***

Press `g` again to **complete** the configuration
* all of the needed make files, scripts will be created inside the build-directory

Here I received 8 warnings that looked like this:
```c
 WARNING: Target "qgis_core" requests linking to directory "/home/mj10777/000_links/apps_local/libQt571/lib".  Targets may link only
 to libraries.  CMake is dropping the item.
```

**Cause**: for **QWT_LIBRARY** and **QCA_LIBRARY*
*  /home/mj10777/000_links/apps_local/libQt571/lib

instead of:
* /home/mj10777/000_links/apps_local/libQt571/lib/**libqwt.so**
* /home/mj10777/000_links/apps_local/libQt571/lib/**libqca-qt5.so**

At some point, no more **errors** or **warnings** will occur
* and ccmake will close


***

**Build and install**
<a name="build"/>

```c
make
```

At some point make will compleate
* with no errors

You can the install the results with:
* **Note:** in this scenario **sudo** is not needed

```c
make install
```

---
2017-03-20: Mark Johnson, Berlin Germany

---