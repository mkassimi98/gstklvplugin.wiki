<html><head></head><body><h1>Installation</h1><p>This page describes how to build, install, configure and verify <strong>gstklvplugin v1.0.2</strong>.</p><p>The project supports several workflows depending on whether you are:</p><ul><li><p>developing the plugin;</p></li><li><p>installing it from source;</p></li><li><p>installing a released Debian package;</p></li><li><p>building the C++ examples;</p></li><li><p>deploying on Raspberry Pi or another Debian-family ARM platform.</p></li></ul><p>The recommended build system for the plugin itself is <strong>Meson</strong>.</p><hr><h1>1. Requirements</h1><p>The current project baseline requires:</p>
Component | Requirement
-- | --
GStreamer | 1.20 or newer
C compiler | C11 / GNU11 compatible
Meson | Required for the canonical build and test workflow
Ninja | Meson backend
Python | Python 3
Operating system | Linux recommended
Metadata registry | stanag4609_tags.ini

<p>They are not required simply to load the GStreamer plugin at runtime.</p><hr><h1>6. Clone the repository</h1><p>Clone the public repository:</p><pre><code class="language-bash">git clone https://github.com/mkassimi98/gstklvplugin.git
cd gstklvplugin
</code></pre><p>The stable branch is:</p><pre><code class="language-text">main
</code></pre><p>Development work should normally use:</p><pre><code class="language-text">devel
</code></pre><p>according to the repository development workflow.</p><hr><h1>7. Build a specific release</h1><p>Published versions are represented by Git tags.</p><p>For a reproducible build of the current Wiki baseline:</p><pre><code class="language-bash">git checkout v1.0.2
</code></pre><p>The current baseline documented by this Wiki is:</p><pre><code class="language-text">gstklvplugin v1.0.2
</code></pre><p>Using a release tag is recommended for deployments where reproducibility is more important than following active development.</p><hr><h1>8. Recommended Meson build</h1><p>Configure the project:</p><pre><code class="language-bash">meson setup build
</code></pre><p>Compile:</p><pre><code class="language-bash">meson compile -C build
</code></pre><p>Run the test suite:</p><pre><code class="language-bash">meson test -C build --print-errorlogs
</code></pre><p>The development workflow is:</p><pre><code class="language-mermaid">flowchart LR
    A["Source tree"] --&gt; B["meson setup build"]
    B --&gt; C["meson compile -C build"]

    C --&gt; D["gstklvplugin.so"]
    C --&gt; E["Test binaries"]

    D --&gt; F["meson devenv"]
    E --&gt; G["meson test"]
</code></pre><hr><h1>9. Reconfigure an existing build</h1><p>If the <code inline="">build</code> directory already exists, do not normally run <code inline="">meson setup build</code> again.</p><p>Reconfigure it with:</p><pre><code class="language-bash">meson setup --reconfigure build
</code></pre><p>For a completely clean rebuild:</p><pre><code class="language-bash">meson setup build --wipe
</code></pre><p>Then:</p><pre><code class="language-bash">meson compile -C build
meson test -C build --print-errorlogs
</code></pre><hr><h1>10. Development without installing</h1><p>During development, the plugin does <strong>not</strong> need to be installed system-wide.</p><p>Enter the Meson development environment:</p><pre><code class="language-bash">meson devenv -C build
</code></pre><p>The development environment configures the paths needed to run the plugin directly from the build tree.</p><p>Conceptually:</p><pre><code class="language-mermaid">flowchart LR
    A["build/src/gstklvplugin.so"] --&gt; B["Meson development environment"]
    C["data/stanag4609_tags.ini"] --&gt; B

    B --&gt; D["GStreamer"]
</code></pre><p>This avoids repeatedly installing development builds into the system.</p><hr><h1>11. Verify the development build</h1><p>Inside:</p><pre><code class="language-bash">meson devenv -C build
</code></pre><p>run:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>The plugin should expose four GStreamer elements:</p><pre><code class="language-text">klvmetaenc
klvmetadec
klvframeinject
tspmtrewrite
</code></pre><p>Each element can also be inspected individually:</p><pre><code class="language-bash">gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
</code></pre><hr><h1>12. One-command development verification</h1><p>It is also possible to execute a command directly inside the Meson environment:</p><pre><code class="language-bash">meson devenv -C build \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This is useful for:</p><ul><li><p>scripts;</p></li><li><p>CI;</p></li><li><p>quick verification;</p></li><li><p>automated testing.</p></li></ul><hr><h1>13. Manual environment configuration</h1><p>Instead of using <code inline="">meson devenv</code>, the development environment can be configured manually from the repository root.</p><pre><code class="language-bash">export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>Then:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>The relationship is:</p><pre><code class="language-mermaid">flowchart LR
    A["gstklvplugin.so"] --&gt;|GST_PLUGIN_PATH| C["GStreamer"]
    B["stanag4609_tags.ini"] --&gt;|KLV_TAGS_INI| C

    C --&gt; D["klvmetaenc"]
    C --&gt; E["klvmetadec"]
    C --&gt; F["klvframeinject"]
    C --&gt; G["tspmtrewrite"]
</code></pre><hr><h1>14. <code inline="">GST_PLUGIN_PATH</code></h1><p><code inline="">GST_PLUGIN_PATH</code> tells GStreamer where additional plugins can be found.</p><p>For a local development build:</p><pre><code class="language-text">GST_PLUGIN_PATH
       │
       ▼
&lt;repository&gt;/build/src
       │
       ▼
gstklvplugin.so
</code></pre><p>Example:</p><pre><code class="language-bash">export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
</code></pre><p>After a correct system-wide installation, GStreamer should normally discover the plugin through its standard plugin directories without requiring this variable.</p><hr><h1>15. <code inline="">KLV_TAGS_INI</code></h1><p>The ST 0601.8 metadata registry is stored in:</p><pre><code class="language-text">data/stanag4609_tags.ini
</code></pre><p>For a source-tree build:</p><pre><code class="language-bash">export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>The current registry implements the project baseline:</p><pre><code class="language-text">MISB ST 0601.8
Tags 1–95
</code></pre><p>For an installed build, the registry is installed under the project data directory, normally:</p><pre><code class="language-text">${prefix}/share/gstklvplugin/stanag4609_tags.ini
</code></pre><hr><h1>16. <code inline="">KLV_DEBUG</code></h1><p>Additional <code inline="">klvframeinject</code> diagnostics can be enabled with:</p><pre><code class="language-bash">export KLV_DEBUG=1
</code></pre><p>This can be useful when inspecting:</p><pre><code class="language-text">generated KLV packets
metadata values
buffer PTS/DTS
KLV packet sizes
</code></pre><p><code inline="">KLV_DEBUG</code> is separate from GStreamer's own debugging system.</p><hr><h1>17. <code inline="">GST_DEBUG</code></h1><p>Normal GStreamer diagnostics can be enabled with:</p><pre><code class="language-bash">export GST_DEBUG=3
</code></pre><p>For plugin-loading problems, a more focused configuration is useful:</p><pre><code class="language-bash">GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This provides detailed information about:</p><ul><li><p>plugin discovery;</p></li><li><p>shared-library loading;</p></li><li><p>registry handling;</p></li><li><p>plugin initialization.</p></li></ul><hr><h1>18. Run the complete validation suite</h1><p>The repository provides:</p><pre><code class="language-bash">./scripts/check_all.sh
</code></pre><p>This runs the complete project validation workflow.</p><pre><code class="language-mermaid">flowchart TD
    A["./scripts/check_all.sh"] --&gt; B["Configure and compile"]
    B --&gt; C["Meson tests"]
    C --&gt; D["Formatting validation"]
    D --&gt; E["Python validation"]
    E --&gt; F["Doxygen validation"]
    F --&gt; G["Validation complete"]
</code></pre><p>This workflow should normally be run before:</p><pre><code class="language-text">pull requests
releases
deployment
packaging
</code></pre><hr><h1>19. Development environment helper</h1><p>The repository also provides:</p><pre><code class="language-bash">./scripts/dev_env.sh
</code></pre><p>This helper prepares a development environment containing the project runtime configuration.</p><p>A command can also be executed directly:</p><pre><code class="language-bash">./scripts/dev_env.sh -- \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This is useful for maintaining an isolated repository-specific environment.</p><hr><h1>20. System-wide installation with Meson</h1><p>To install under <code inline="">/usr/local</code>:</p><pre><code class="language-bash">meson setup build --prefix /usr/local
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
</code></pre><p>If the build directory already exists:</p><pre><code class="language-bash">meson setup --reconfigure build --prefix /usr/local
</code></pre><p>Then:</p><pre><code class="language-bash">meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
</code></pre><hr><h1>21. Installation layout</h1><p>A normal installation contains two important runtime components:</p><pre><code class="language-mermaid">flowchart TD
    A["Meson installation"] --&gt; B["GStreamer plugin"]
    A --&gt; C["ST 0601 registry"]

    B --&gt; D["GStreamer plugin directory"]
    C --&gt; E["share/gstklvplugin/stanag4609_tags.ini"]
</code></pre><p>The installed plugin file is:</p><pre><code class="language-text">gstklvplugin.so
</code></pre><p>inside the appropriate GStreamer plugin directory for the target system.</p><p>The registry is installed as:</p><pre><code class="language-text">share/gstklvplugin/stanag4609_tags.ini
</code></pre><p>relative to the selected installation prefix.</p><hr><h1>22. Determine the GStreamer plugin directory</h1><p>Do not assume a fixed architecture-specific path.</p><p>Query GStreamer using:</p><pre><code class="language-bash">pkg-config --variable=pluginsdir gstreamer-1.0
</code></pre><p>Depending on the distribution and architecture, the result may resemble:</p><pre><code class="language-text">/usr/lib/x86_64-linux-gnu/gstreamer-1.0
</code></pre><p>or another architecture-specific directory.</p><p>Deployment scripts should avoid hard-coding:</p><pre><code class="language-text">x86_64-linux-gnu
</code></pre><p>when multiple architectures are expected.</p><hr><h1>23. Automated installation helper</h1><p>The repository contains:</p><pre><code class="language-bash">./scripts/install_plugin.sh
</code></pre><p>For a validated installation:</p><pre><code class="language-bash">sudo ./scripts/install_plugin.sh \
  --run-checks \
  --install \
  --prefix /usr/local
</code></pre><p>The helper performs the build and installation workflow defined by the project.</p><blockquote><p>[!NOTE]<br>Administrative privileges depend on the selected installation prefix. The helper itself should be invoked according to the privilege model of the target system.</p></blockquote><hr><h1>24. Staged installation</h1><p>A staged installation is useful for:</p><ul><li><p>packaging;</p></li><li><p>CI;</p></li><li><p>container images;</p></li><li><p>deployment bundles.</p></li></ul><p>Example:</p><pre><code class="language-bash">./scripts/install_plugin.sh \
  --run-checks \
  --install \
  --prefix /usr \
  --destdir /tmp/gstklvplugin-stage
</code></pre><p>Conceptually:</p><pre><code class="language-mermaid">flowchart TD
    A["Meson build"] --&gt; B["DESTDIR staging root"]

    B --&gt; C["usr/lib/.../gstreamer-1.0/gstklvplugin.so"]
    B --&gt; D["usr/share/gstklvplugin/stanag4609_tags.ini"]
</code></pre><p>The exact <code inline="">lib</code> architecture path is determined by the target system.</p><hr><h1>25. Install using a Debian package</h1><p>Released versions may provide Debian packages for supported architectures.</p><p>Download the package corresponding to the target architecture from:</p><pre><code class="language-text">https://github.com/mkassimi98/gstklvplugin/releases
</code></pre><p>Then install it using:</p><pre><code class="language-bash">sudo apt install ./gstklvplugin_1.0.2_&lt;architecture&gt;.deb
</code></pre><p>Typical Debian architecture identifiers include:</p><pre><code class="language-text">amd64
arm64
armhf
</code></pre><p>Use the package that matches the operating system architecture.</p><hr><h1>26. Why use <code inline="">apt install</code> for local packages?</h1><p>For a local <code inline="">.deb</code>, prefer:</p><pre><code class="language-bash">sudo apt install ./package.deb
</code></pre><p>rather than only:</p><pre><code class="language-bash">sudo dpkg -i package.deb
</code></pre><p>because <code inline="">apt</code> can resolve package dependencies when necessary.</p><hr><h1>27. Verify a package installation</h1><p>After installation:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>Check every exported element:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
</code></pre><p>Successful <code inline="">--exists</code> commands return exit status:</p><pre><code class="language-text">0
</code></pre><hr><h1>28. CMake alternative</h1><p>Meson is the canonical project build and test system.</p><p>CMake is available as an alternative build path and is particularly useful for the C++ examples.</p><p>Configure:</p><pre><code class="language-bash">cmake -S . -B build-cmake
</code></pre><p>Build:</p><pre><code class="language-bash">cmake --build build-cmake
</code></pre><p>Install:</p><pre><code class="language-bash">sudo cmake --install build-cmake
</code></pre><blockquote><p>[!IMPORTANT]<br>Meson remains the canonical test and validation workflow for <code inline="">gstklvplugin</code>.</p></blockquote><hr><h1>29. Build the C++ examples</h1><p>Enable the C++ example applications:</p><pre><code class="language-bash">cmake -S . -B build-cmake \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON
</code></pre><p>Then:</p><pre><code class="language-bash">cmake --build build-cmake
</code></pre><p>The example applications cover workflows such as:</p><pre><code class="language-text">SRT sender
SRT receiver
UDP sender
UDP receiver
MPEG-TS recorder
MPEG-TS reader
</code></pre><hr><h1>30. Raspberry Pi and ARM</h1><p>Native builds can use the same Meson workflow on Debian-family ARM systems.</p><p>Examples include:</p><pre><code class="language-text">Raspberry Pi OS
Ubuntu ARM64
Debian ARM
</code></pre><p>Build natively:</p><pre><code class="language-bash">meson setup build
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
</code></pre><p>The same source tree can therefore target different architectures:</p><pre><code class="language-mermaid">flowchart LR
    A["gstklvplugin source"] --&gt; B{"Target architecture"}

    B --&gt;|x86-64| C["amd64 native build"]
    B --&gt;|64-bit ARM| D["arm64 native build"]
    B --&gt;|32-bit ARM| E["armhf native build"]

    C --&gt; F["Native GStreamer plugin directory"]
    D --&gt; F
    E --&gt; F
</code></pre><hr><h1>31. Native build vs cross-compilation</h1><p>A native build means:</p><pre><code class="language-text">Compile on target architecture
        │
        ▼
Run on the same architecture
</code></pre><p>For example:</p><pre><code class="language-text">Raspberry Pi
     │
     ├── compile
     └── run
</code></pre><p>Cross-compilation is different:</p><pre><code class="language-text">x86 development machine
        │
        ▼
compile ARM binaries
        │
        ▼
ARM target
</code></pre><p>Cross-compilation requires additional infrastructure such as:</p><ul><li><p>cross compiler;</p></li><li><p>target sysroot;</p></li><li><p>target GStreamer development libraries;</p></li><li><p>Meson cross file;</p></li><li><p>architecture-specific dependencies.</p></li></ul><p>The repository does not currently provide preconfigured Meson cross files for every target architecture.</p><hr><h1>32. Build a Debian package locally</h1><p>The repository contains:</p><pre><code class="language-text">packaging/deb/build_deb.sh
</code></pre><p>Build a package using:</p><pre><code class="language-bash">./packaging/deb/build_deb.sh
</code></pre><p>Generated packages are written under:</p><pre><code class="language-text">packaging/out/
</code></pre><p>For a validated package build:</p><pre><code class="language-bash">./packaging/deb/build_deb.sh --run-checks
</code></pre><p>The generated architecture depends on the build environment.</p><p>Examples include:</p><pre><code class="language-text">amd64
arm64
armhf
</code></pre><hr><h1>33. How GStreamer discovers the plugin</h1><p>GStreamer maintains a plugin registry.</p><p>The discovery process is conceptually:</p><pre><code class="language-mermaid">flowchart TD
    A["Search GStreamer plugin paths"] --&gt; B["Find gstklvplugin.so"]
    B --&gt; C["Load shared library"]
    C --&gt; D["Run plugin initialization"]
    D --&gt; E["Register plugin elements"]
    E --&gt; F["Update GStreamer registry"]
</code></pre><p>A <code inline="">.so</code> file existing on disk does <strong>not</strong> necessarily mean that GStreamer loaded it successfully.</p><p>Always verify with:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><hr><h1>34. Verify individual elements</h1><p>For example:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetaenc \
  &amp;&amp; echo "klvmetaenc is available"
</code></pre><p>The same can be done for:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
</code></pre><p>This is particularly useful in:</p><pre><code class="language-text">CI
deployment scripts
container health checks
installation tests
</code></pre><hr><h1>35. Plugin blacklisting</h1><p>GStreamer can blacklist a plugin if loading failed.</p><p>List blacklisted plugins:</p><pre><code class="language-bash">gst-inspect-1.0 -b
</code></pre><p>Search specifically for this project:</p><pre><code class="language-bash">gst-inspect-1.0 -b \
  | grep -Ei 'gstklvplugin|klvplugin|gstklv'
</code></pre><p>Possible causes include:</p><ul><li><p>missing shared-library dependencies;</p></li><li><p>incompatible GStreamer installation;</p></li><li><p>plugin initialization failure;</p></li><li><p>stale registry information;</p></li><li><p>a previously broken plugin build.</p></li></ul><hr><h1>36. Clear the GStreamer registry cache</h1><p>If the underlying loading problem has already been fixed but GStreamer continues to use stale registry information:</p><pre><code class="language-bash">rm -f \
  "${XDG_CACHE_HOME:-$HOME/.cache}/gstreamer-1.0"/registry.*.bin
</code></pre><p>Then run:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>GStreamer will rebuild its plugin registry.</p><hr><h1>37. Use an isolated registry for debugging</h1><p>Instead of modifying the normal user registry, use a temporary registry:</p><pre><code class="language-bash">GST_REGISTRY=/tmp/gst-registry-clean.bin \
GST_PLUGIN_PATH="$PWD/build/src" \
KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini" \
gst-inspect-1.0 --plugin klvplugin
</code></pre><p>This is particularly useful during plugin development.</p><p>If the plugin loads correctly using the temporary registry but fails using the normal registry, stale cached state is a likely cause.</p><hr><h1>38. Diagnose plugin-loading failures</h1><p>Enable detailed plugin-loader diagnostics:</p><pre><code class="language-bash">GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin
</code></pre><p>Inspect shared-library dependencies:</p><pre><code class="language-bash">ldd build/src/gstklvplugin.so
</code></pre><p>Look for:</p><pre><code class="language-text">not found
</code></pre><p>A useful troubleshooting flow is:</p><pre><code class="language-mermaid">flowchart TD
    A["Plugin not visible"] --&gt; B["Check GStreamer blacklist"]

    B --&gt; C{"Plugin blacklisted?"}

    C --&gt;|Yes| D["Use a clean registry"]
    C --&gt;|No| E["Check GST_PLUGIN_PATH"]

    D --&gt; F["Enable plugin-loading debug"]
    E --&gt; F

    F --&gt; G["Inspect dependencies with ldd"]
    G --&gt; H["Fix the actual loading problem"]
    H --&gt; I["Run gst-inspect again"]
</code></pre><hr><h1>39. Verify the ST 0601.8 registry</h1><p>A plugin can load successfully while the metadata registry is incorrectly configured.</p><p>For a source-tree build:</p><pre><code class="language-bash">echo "$KLV_TAGS_INI"
</code></pre><p>It should point to:</p><pre><code class="language-text">&lt;repository&gt;/data/stanag4609_tags.ini
</code></pre><p>The current project registry represents:</p><pre><code class="language-text">MISB ST 0601.8
Tags 1–95
</code></pre><hr><h1>40. Verify an ST 0601 round trip</h1><p>After building:</p><pre><code class="language-bash">export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>run the repository round-trip example:</p><pre><code class="language-bash">python3 examples/test_95_tags.py
</code></pre><p>The workflow is:</p><pre><code class="language-mermaid">flowchart LR
    A["ST 0601 JSON"] --&gt; B["klvmetaenc"]
    B --&gt; C["MISB ST 0601 KLV"]
    C --&gt; D["klvmetadec"]
    D --&gt; E["Decoded JSON"]
</code></pre><p>This verifies more than plugin discovery.</p><p>It exercises the actual:</p><pre><code class="language-text">JSON encoding
ST 0601 registry
KLV generation
KLV decoding
JSON output
</code></pre><p>path.</p><hr><h1>41. Minimum post-install verification</h1><p>At minimum:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>Then:</p><pre><code class="language-bash">gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
</code></pre><p>For a source build also run:</p><pre><code class="language-bash">meson test -C build --print-errorlogs
</code></pre><p>and:</p><pre><code class="language-bash">python3 examples/test_95_tags.py
</code></pre><p>A healthy installation should therefore satisfy:</p><pre><code class="language-text">Plugin discovered          ✓
klvmetaenc loaded          ✓
klvmetadec loaded          ✓
klvframeinject loaded      ✓
tspmtrewrite loaded        ✓
ST 0601 registry available ✓
Tests passing              ✓
KLV round trip working     ✓
</code></pre><hr><h1>42. Recommended development workflow</h1><p>For normal development:</p><pre><code class="language-bash">git checkout devel

meson setup build
meson compile -C build
meson test -C build --print-errorlogs

meson devenv -C build
</code></pre><p>Inside the development environment:</p><pre><code class="language-bash">gst-inspect-1.0 --plugin klvplugin
</code></pre><p>After modifying the source:</p><pre><code class="language-bash">meson compile -C build
meson test -C build --print-errorlogs
</code></pre><p>This keeps development builds isolated from the system GStreamer installation.</p><hr><h1>43. Recommended deployment workflow</h1><p>For production or reproducible deployments:</p><pre><code class="language-mermaid">flowchart LR
    A["Choose a release tag"] --&gt; B["Build or obtain package"]
    B --&gt; C["Run validation"]
    C --&gt; D["Install on target"]
    D --&gt; E["Verify with gst-inspect"]
    E --&gt; F["Run application smoke test"]
</code></pre><p>Prefer a published release such as:</p><pre><code class="language-text">v1.0.2
</code></pre><p>instead of deploying an arbitrary development commit.</p><hr><h1>44. Installation checklist</h1><p>Before considering the installation complete:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> GStreamer 1.20 or newer is available.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The plugin builds successfully.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">gstklvplugin.so</code> is available to GStreamer.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">stanag4609_tags.ini</code> is available.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">gst-inspect-1.0 --plugin klvplugin</code> succeeds.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">klvmetaenc</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">klvmetadec</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">klvframeinject</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">tspmtrewrite</code> is visible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The plugin is not blacklisted.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Meson tests pass for a source build.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The ST 0601.8 round-trip example succeeds.</p></li></ul><hr><h1>45. Next steps</h1><p>Once installation has been verified:</p><p>➡️ <strong>[[Quick Start]]</strong></p><p>Run the first JSON → KLV → JSON workflow.</p><p>➡️ <strong>[[Pipeline Architecture]]</strong></p><p>Understand how the four plugin elements fit together.</p><p>➡️ <strong>[[klvmetaenc]]</strong></p><p>Encode application JSON into ST 0601 KLV.</p><p>➡️ <strong>[[klvmetadec]]</strong></p><p>Decode ST 0601 KLV into application JSON.</p><p>➡️ <strong>[[klvframeinject]]</strong></p><p>Generate synchronized KLV alongside encoded video.</p><p>➡️ <strong>[[tspmtrewrite]]</strong></p><p>Add the project's MPEG-TS KLV metadata signalling.</p><p>➡️ <strong>[[SRT Streaming]]</strong></p><p>Build a complete live network pipeline.</p><p>➡️ <strong>[[Troubleshooting]]</strong></p><p>Diagnose plugin loading, pipeline and metadata problems.</p></body></html>

## Mermaid test

```mermaid
flowchart LR
    A["gstklvplugin"] --> B["GStreamer"]
    B --> C["MPEG-TS"]
    C --> D["SRT"]
```