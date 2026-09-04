<html><head></head><body><h1>Installation</h1><p>This page describes how to build, install and verify <strong>gstklvplugin v1.0.2</strong>.</p><p>The project supports several workflows depending on whether you are:</p><ul><li><p>developing the plugin;</p></li><li><p>installing it on a workstation;</p></li><li><p>deploying it on a target system;</p></li><li><p>building C++ examples;</p></li><li><p>installing a Debian package;</p></li><li><p>running on Raspberry Pi or another Debian-family ARM platform.</p></li></ul><p>The recommended build system for the plugin itself is <strong>Meson</strong>.</p><hr><h1>1. Requirements</h1><p>The current project baseline requires:</p>
Component | Requirement
-- | --
GStreamer | 1.20 or newer
C compiler | C11 / GNU11 compatible
Meson | Required for the canonical build/test workflow
Ninja | Meson backend
Python | Python 3
Operating system | Linux recommended
Tag registry | stanag4609_tags.ini

<p>They are not required simply to load the plugin at runtime.</p><hr><h1>6. Get the source</h1><p>Clone the repository:</p><pre><code class="language-bash">git clone git@github.com:mkassimi98/gstklvplugin.git
cd gstklvplugin
</code></pre><p>By default, the stable repository branch is:</p><pre><code class="language-text">main
</code></pre><p>For development work, use:</p><pre><code class="language-text">devel
</code></pre><p>according to the project's Git workflow.</p><hr><h1>7. Build a specific release</h1><p>Released versions are represented by Git tags.</p><p>For example:</p><pre><code class="language-bash">git checkout v1.0.2
</code></pre><p>The current Wiki baseline is:</p><pre><code class="language-text">gstklvplugin v1.0.2
</code></pre><p>Using a release tag is recommended when a reproducible deployment is more important than tracking current development.</p><hr><h1>8. Recommended local build</h1><p>Configure the project:</p><pre><code class="language-bash">meson setup build
</code></pre><p>Compile:</p><pre><code class="language-bash">meson compile -C build
</code></pre><p>Run the test suite:</p><pre><code class="language-bash">meson test -C build --print-errorlogs
</code></pre><p>The resulting development workflow is:</p><pre><code class="language-mermaid">flowchart LR
    A["Source tree"] --&gt; B["meson setup build"]
    B --&gt; C["meson compile -C build"]
    C --&gt; D["gstklvplugin.so"]
    C --&gt; E["Meson test binaries"]
    D --&gt; F["meson devenv"]
    E --&gt; G["meson test"]
</code></pre><hr><h1>9. Development without installing</h1><p>You normally do <strong>not</strong> need to install the plugin system-wide while developing it.</p><p>Enter the Meson development environment:</p><pre><code class="language-bash">meson devenv -C build
</code></pre><p>Inside this environment, the repository automatically configures:</p><pre><code class="language-text">GST_PLUGIN_PATH
</code></pre><p>to reference:</p><pre><code class="language-text">&lt;repository&gt;/build/src
</code></pre><p>and:</p><pre><code class="language-text">KLV_TAGS_INI
</code></pre><p>to reference:</p><pre><code class="language-text">&lt;repository&gt;/data/stanag4609_tags.ini
</code></pre><p>This means GStreamer can load the newly compiled plugin directly from the build tree.</p><hr><h1>10. Verify the uninstalled plugin</h1><p>Inside:</p><pre><code class="language-bash">meson devenv -C build
</code></pre><p>run:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>You should see the four plugin elements:</p><pre><code class="language-text">klvmetaenc
klvmetadec
klvframeinject
tspmtrewrite
</code></pre><p>You can also inspect them independently:</p><pre><code class="language-bash">gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
</code></pre><hr><h1>11. One-command uninstalled verification</h1><p>You can also run:</p><pre><code class="language-bash">meson devenv -C build \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>without manually opening a development shell.</p><p>This is useful for scripts and CI environments.</p><hr><h1>12. Manual environment configuration</h1><p>If you do not want to use <code inline="">meson devenv</code>, configure the paths manually from the repository root:</p><pre><code class="language-bash">export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>Then:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>Conceptually:</p><pre><code class="language-mermaid">flowchart LR
    A["gstklvplugin.so"] --&gt;|"GST_PLUGIN_PATH"| C["GStreamer"]
    B["stanag4609_tags.ini"] --&gt;|"KLV_TAGS_INI"| C
    C --&gt; D["klvmetaenc"]
    C --&gt; E["klvmetadec"]
    C --&gt; F["klvframeinject"]
    C --&gt; G["tspmtrewrite"]
</code></pre><hr><h1>13. <code inline="">GST_PLUGIN_PATH</code></h1><p><code inline="">GST_PLUGIN_PATH</code> tells GStreamer about additional plugin directories.</p><p>For an uninstalled build:</p><pre><code class="language-text">GST_PLUGIN_PATH
      │
      ▼
&lt;repository&gt;/build/src
      │
      ▼
gstklvplugin.so
</code></pre><p>It is primarily needed when loading the plugin directly from the build directory.</p><p>After a correct system installation, GStreamer should normally find the plugin through its standard plugin search path.</p><hr><h1>14. <code inline="">KLV_TAGS_INI</code></h1><p>The ST 0601.8 metadata registry is stored in:</p><pre><code class="language-text">data/stanag4609_tags.ini
</code></pre><p>For a source-tree build:</p><pre><code class="language-bash">export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>The registry currently defines the project's:</p><pre><code class="language-text">MISB ST 0601.8
Tags 1–95
</code></pre><p>baseline.</p><p>For installed builds, the registry is installed under:</p><pre><code class="language-text">${prefix}/share/gstklvplugin/stanag4609_tags.ini
</code></pre><hr><h1>15. <code inline="">KLV_DEBUG</code></h1><p>Additional <code inline="">klvframeinject</code> diagnostics can be enabled using:</p><pre><code class="language-bash">export KLV_DEBUG=1
</code></pre><p>This is useful while investigating:</p><pre><code class="language-text">generated KLV buffers
metadata values
PTS synchronization
packet sizes
</code></pre><p>This is separate from GStreamer's own debugging system.</p><hr><h1>16. <code inline="">GST_DEBUG</code></h1><p>GStreamer debugging can be enabled with:</p><pre><code class="language-bash">export GST_DEBUG=3
</code></pre><p>For more focused plugin-loading diagnostics:</p><pre><code class="language-bash">GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This is particularly useful when GStreamer finds the shared library but fails to load it.</p><hr><h1>17. Run the complete validation suite</h1><p>The repository provides:</p><pre><code class="language-bash">./scripts/check_all.sh
</code></pre><p>This performs the project's complete local validation workflow.</p><p>It includes:</p><pre><code class="language-text">Meson build
      │
      ▼
Meson tests
      │
      ▼
clang-format validation
      │
      ▼
Python syntax / bytecode checks
      │
      ▼
strict Doxygen generation
</code></pre><p>Conceptually:</p><pre><code class="language-mermaid">flowchart TD
    A["./scripts/check_all.sh"] --&gt; B["Compile"]
    B --&gt; C["Meson tests"]
    C --&gt; D["Formatting checks"]
    D --&gt; E["Python checks"]
    E --&gt; F["Doxygen"]
    F --&gt; G["Validation complete"]
</code></pre><p>Use this before:</p><pre><code class="language-text">pull requests
releases
deployment
packaging
</code></pre><p>whenever possible.</p><hr><h1>18. Development environment helper</h1><p>The repository also provides:</p><pre><code class="language-bash">./scripts/dev_env.sh
</code></pre><p>This helper configures/builds the development tree when required and opens an environment containing:</p><pre><code class="language-text">GST_PLUGIN_PATH
KLV_TAGS_INI
GST_REGISTRY
</code></pre><p>You can also execute a command directly:</p><pre><code class="language-bash">./scripts/dev_env.sh -- \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This provides a convenient isolated development workflow.</p><hr><h1>19. System-wide installation with Meson</h1><p>For a normal system installation:</p><pre><code class="language-bash">meson setup build --prefix /usr/local
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
</code></pre><p>If the build directory already exists with another configuration, reconfigure it instead of creating it again:</p><pre><code class="language-bash">meson setup --reconfigure build --prefix /usr/local
</code></pre><p>Then:</p><pre><code class="language-bash">meson compile -C build
sudo meson install -C build
</code></pre><hr><h1>20. Installation layout</h1><p>A normal installation contains two important runtime components:</p><pre><code class="language-mermaid">flowchart TD
    A["Meson install"] --&gt; B["GStreamer plugin"]
    A --&gt; C["ST 0601 registry"]

    B --&gt; D["libdir/gstreamer-1.0/gstklvplugin.so"]
    C --&gt; E["share/gstklvplugin/stanag4609_tags.ini"]
</code></pre><p>The exact plugin directory is platform dependent.</p><p>Query the GStreamer plugin directory using:</p><pre><code class="language-bash">pkg-config --variable=pluginsdir gstreamer-1.0
</code></pre><p>On Debian-family systems this normally resolves to the correct architecture-specific multiarch directory.</p><p>Do not hard-code:</p><pre><code class="language-text">/usr/lib/x86_64-linux-gnu
</code></pre><p>when writing deployment scripts intended to support different architectures.</p><hr><h1>21. Automated build and install</h1><p>The repository provides:</p><pre><code class="language-bash">./scripts/install_plugin.sh
</code></pre><p>For a complete validation and installation:</p><pre><code class="language-bash">sudo ./scripts/install_plugin.sh \
  --run-checks \
  --install \
  --prefix /usr/local
</code></pre><p>The helper performs the configure/build/install workflow defined by the project.</p><blockquote><p>[!NOTE]<br>The helper itself does not internally elevate privileges. If the selected prefix requires administrative permissions, invoke it using the privilege model appropriate for the system.</p></blockquote><hr><h1>22. Staged installation</h1><p>For packaging or deployment preparation, install into a staging directory:</p><pre><code class="language-bash">./scripts/install_plugin.sh \
  --run-checks \
  --install \
  --prefix /usr \
  --destdir /tmp/gstklvplugin-stage
</code></pre><p>This produces a filesystem tree similar to the final target system without modifying the live root filesystem.</p><p>Conceptually:</p><pre><code class="language-text">/tmp/gstklvplugin-stage
└── usr
    ├── lib
    │   └── &lt;multiarch&gt;
    │       └── gstreamer-1.0
    │           └── gstklvplugin.so
    │
    └── share
        └── gstklvplugin
            └── stanag4609_tags.ini
</code></pre><p>This is useful for:</p><pre><code class="language-text">Debian packages
container images
deployment bundles
CI packaging
</code></pre><hr><h1>23. Install using the Debian package</h1><p>Official releases may include a Debian package for supported architectures.</p><p>For <code inline="">v1.0.2</code>, download the <code inline="">.deb</code> matching your platform from the project's GitHub Releases page.</p><p>Then install it using:</p><pre><code class="language-bash">sudo apt install ./gstklvplugin_1.0.2_&lt;architecture&gt;.deb
</code></pre><p>For example, an x86-64 build typically uses:</p><pre><code class="language-text">amd64
</code></pre><p>while ARM systems may use:</p><pre><code class="language-text">arm64
</code></pre><p>or:</p><pre><code class="language-text">armhf
</code></pre><p>depending on the operating system.</p><p>Using:</p><pre><code class="language-bash">apt install ./package.deb
</code></pre><p>is generally preferable to a bare <code inline="">dpkg -i</code> because <code inline="">apt</code> can resolve package dependencies.</p><hr><h1>24. Verify a package installation</h1><p>After installation:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>Then check every exported element:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
</code></pre><p>A successful command exits with status:</p><pre><code class="language-text">0
</code></pre><hr><h1>25. CMake alternative</h1><p>Meson is the canonical build and test workflow.</p><p>CMake remains available, primarily when the C++ examples are required.</p><p>Configure:</p><pre><code class="language-bash">cmake -S . -B build-cmake
</code></pre><p>Build:</p><pre><code class="language-bash">cmake --build build-cmake
</code></pre><p>Install:</p><pre><code class="language-bash">sudo cmake --install build-cmake
</code></pre><hr><h1>26. Build the C++ examples</h1><p>Enable the example applications with:</p><pre><code class="language-bash">cmake -S . -B build-cmake \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON
</code></pre><p>Then:</p><pre><code class="language-bash">cmake --build build-cmake
</code></pre><p>This builds applications such as the:</p><pre><code class="language-text">SRT sender / receiver
UDP sender / receiver
MPEG-TS recorder / reader
</code></pre><p>examples.</p><blockquote><p>[!IMPORTANT]<br>Meson remains the supported test runner for the project.</p><p>CMake is an alternative build path and is used for the C++ example executables.</p></blockquote><hr><h1>27. Raspberry Pi and ARM</h1><p>Native builds are supported on Debian-family ARM platforms such as:</p><pre><code class="language-text">Raspberry Pi OS
Ubuntu ARM
other Debian-derived ARM systems
</code></pre><p>The normal native Meson workflow can be used:</p><pre><code class="language-bash">meson setup build
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
</code></pre><p>Meson installs the plugin using the platform's native:</p><pre><code class="language-text">libdir
</code></pre><p>so Debian multiarch layouts are handled automatically.</p><p>Conceptually:</p><pre><code class="language-mermaid">flowchart LR
    A["Same source tree"] --&gt; B{"Target architecture"}
    B --&gt;|"x86-64"| C["amd64 build"]
    B --&gt;|"ARM64"| D["arm64 build"]
    B --&gt;|"32-bit ARM"| E["armhf build"]

    C --&gt; F["Native GStreamer plugin directory"]
    D --&gt; F
    E --&gt; F
</code></pre><hr><h1>28. Native build vs cross-compilation</h1><p>There is an important distinction:</p><h3>Native build</h3><pre><code class="language-text">Compile on Raspberry Pi
        │
        ▼
Run on the same Raspberry Pi architecture
</code></pre><p>This is directly supported by the normal project configuration.</p><h3>Cross-compilation</h3><pre><code class="language-text">Compile on x86
      │
      ▼
Run on ARM
</code></pre><p>This requires additional infrastructure such as:</p><pre><code class="language-text">target sysroot
Meson cross file
cross compiler
target GStreamer development libraries
</code></pre><p>The repository does not currently ship preconfigured Meson cross files.</p><hr><h1>29. Build a <code inline="">.deb</code> locally</h1><p>The repository contains:</p><pre><code class="language-text">packaging/deb/build_deb.sh
</code></pre><p>Build the package with:</p><pre><code class="language-bash">./packaging/deb/build_deb.sh
</code></pre><p>The generated package is written under:</p><pre><code class="language-text">packaging/out/
</code></pre><p>For a validated package build:</p><pre><code class="language-bash">./packaging/deb/build_deb.sh --run-checks
</code></pre><p>The package helper determines the Debian architecture of the build system.</p><p>Therefore a native build may generate:</p><pre><code class="language-text">amd64
arm64
armhf
</code></pre><p>depending on the machine.</p><hr><h1>30. Plugin discovery</h1><p>GStreamer maintains a plugin registry.</p><p>When:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>is executed, GStreamer:</p><pre><code class="language-mermaid">flowchart TD
    A["Search plugin paths"] --&gt; B["Find gstklvplugin.so"]
    B --&gt; C["Load shared library"]
    C --&gt; D["Run plugin initialization"]
    D --&gt; E["Register elements"]
    E --&gt; F["Update registry cache"]
</code></pre><p>A plugin file existing on disk does not automatically mean that GStreamer loaded it successfully.</p><p>Always verify discovery using <code inline="">gst-inspect-1.0</code>.</p><hr><h1>31. Verify a single element</h1><p>For example:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetaenc \
  &amp;&amp; echo "klvmetaenc is available"
</code></pre><p>Repeat for:</p><pre><code class="language-text">klvmetadec
klvframeinject
tspmtrewrite
</code></pre><p>This is useful in deployment scripts because <code inline="">--exists</code> can be checked through the process exit status.</p><hr><h1>32. Check for plugin blacklisting</h1><p>GStreamer can blacklist a plugin that failed to load.</p><p>List blacklisted plugins:</p><pre><code class="language-bash">gst-inspect-1.0 -b
</code></pre><p>Search specifically for <code inline="">gstklvplugin</code>:</p><pre><code class="language-bash">gst-inspect-1.0 -b \
  | grep -Ei 'gstklvplugin|klvplugin|gstklv'
</code></pre><p>Typical reasons include:</p><pre><code class="language-text">missing shared-library dependency
GStreamer ABI mismatch
plugin initialization failure
stale registry cache
plugin replaced after a previous failure
</code></pre><hr><h1>33. Clear the GStreamer registry cache</h1><p>If the plugin was previously blacklisted and the underlying problem has already been fixed, remove the cached GStreamer registry:</p><pre><code class="language-bash">rm -f \
  "${XDG_CACHE_HOME:-$HOME/.cache}/gstreamer-1.0"/registry.*.bin
</code></pre><p>Then:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>GStreamer will rebuild the registry.</p><hr><h1>34. Test using a clean registry</h1><p>Instead of deleting the user's normal cache, a clean temporary registry can be used:</p><pre><code class="language-bash">GST_REGISTRY=/tmp/gst-registry-clean.bin \
GST_PLUGIN_PATH="$PWD/build/src" \
KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini" \
gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This is particularly useful while debugging plugin discovery.</p><p>If the plugin loads correctly with the temporary registry but not with the normal registry, the issue is likely stale registry state.</p><hr><h1>35. Diagnose loading failures</h1><p>Enable detailed loader diagnostics:</p><pre><code class="language-bash">GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>If the shared object has unresolved dependencies, also inspect it using:</p><pre><code class="language-bash">ldd build/src/gstklvplugin.so
</code></pre><p>Look for entries containing:</p><pre><code class="language-text">not found
</code></pre><p>A typical troubleshooting path is:</p><pre><code class="language-mermaid">flowchart TD
    A["Plugin not visible"] --&gt; B["gst-inspect -b"]

    B --&gt; C{"Blacklisted?"}

    C --&gt;|"Yes"| D["Clear/test registry"]
    C --&gt;|"No"| E["Check GST_PLUGIN_PATH"]

    D --&gt; F["Run GST_PLUGIN_LOADING debug"]
    E --&gt; F

    F --&gt; G["Check shared libraries with ldd"]
    G --&gt; H["Fix actual loading error"]
    H --&gt; I["gst-inspect again"]
</code></pre><hr><h1>36. Verify the ST 0601 registry</h1><p>A plugin may load correctly while its metadata registry configuration is wrong.</p><p>For an uninstalled build:</p><pre><code class="language-bash">echo "$KLV_TAGS_INI"
</code></pre><p>should point to:</p><pre><code class="language-text">&lt;repository&gt;/data/stanag4609_tags.ini
</code></pre><p>The current registry contains the:</p><pre><code class="language-text">MISB ST 0601.8
Tags 1–95
</code></pre><p>baseline used by <code inline="">v1.0.2</code>.</p><hr><h1>37. Verify the complete tag round trip</h1><p>After building the plugin:</p><pre><code class="language-bash">export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>run:</p><pre><code class="language-bash">python3 examples/test_95_tags.py
</code></pre><p>This provides a useful functional check beyond simple plugin discovery.</p><p>Conceptually:</p><pre><code class="language-mermaid">flowchart LR
    A["ST 0601 JSON"] --&gt; B["klvmetaenc"]
    B --&gt; C["KLV"]
    C --&gt; D["klvmetadec"]
    D --&gt; E["Decoded JSON"]
</code></pre><p>If this succeeds, both:</p><pre><code class="language-text">plugin discovery
</code></pre><p>and a significant part of:</p><pre><code class="language-text">ST 0601 encode/decode
</code></pre><p>are working.</p><hr><h1>38. Minimum post-install verification</h1><p>At minimum, perform:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>then:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
</code></pre><p>For a source build, also run:</p><pre><code class="language-bash">meson test -C build --print-errorlogs
</code></pre><p>and:</p><pre><code class="language-bash">python3 examples/test_95_tags.py
</code></pre><p>A good installation should therefore satisfy:</p><pre><code class="language-text">Plugin discovered     ✓
Four elements loaded  ✓
Tag registry found    ✓
Tests passing         ✓
KLV round trip works  ✓
</code></pre><hr><h1>39. Recommended developer workflow</h1><p>For normal development:</p><pre><code class="language-bash">git checkout devel

meson setup build
meson compile -C build
meson test -C build --print-errorlogs

meson devenv -C build
</code></pre><p>Inside the development shell:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>Then make changes and repeat:</p><pre><code class="language-bash">meson compile -C build
meson test -C build --print-errorlogs
</code></pre><p>This avoids repeatedly installing development builds into the system GStreamer plugin directory.</p><hr><h1>40. Recommended deployment workflow</h1><p>For a target system:</p><pre><code class="language-mermaid">flowchart LR
    A["Choose release tag"] --&gt; B["Build / package"]
    B --&gt; C["Run validation"]
    C --&gt; D["Install"]
    D --&gt; E["gst-inspect"]
    E --&gt; F["Application smoke test"]
</code></pre><p>For production deployments, prefer a specific tagged release such as:</p><pre><code class="language-text">v1.0.2
</code></pre><p>instead of deploying an arbitrary development commit.</p><hr><h1>41. Installation checklist</h1><p>Before considering installation complete:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> GStreamer 1.20 or newer is available.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">gstklvplugin.so</code> builds successfully.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">stanag4609_tags.ini</code> is available.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">gst-inspect-1.0 --plugin klvplugin</code> succeeds.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">klvmetaenc</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">klvmetadec</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">klvframeinject</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">tspmtrewrite</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Plugin is not blacklisted.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Meson tests pass for a source build.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The ST 0601.8 round-trip example succeeds.</p></li></ul><hr><h1>42. Next steps</h1><p>Once the plugin is installed and visible to GStreamer:</p><p>➡️ <strong>[[Quick Start]]</strong></p><p>Run the first JSON → KLV → JSON workflow.</p><p>➡️ <strong>[[Pipeline Architecture]]</strong></p><p>Understand how the plugin elements fit together.</p><p>➡️ <strong>[[klvmetaenc]]</strong></p><p>Encode application JSON into ST 0601 KLV.</p><p>➡️ <strong>[[klvframeinject]]</strong></p><p>Generate synchronized per-frame video metadata.</p><p>➡️ <strong>[[SRT Streaming]]</strong></p><p>Build a complete live network pipeline.</p><p>➡️ <strong>[[Troubleshooting]]</strong></p><p>Diagnose plugin loading, pipeline and metadata problems.</p></body></html>