Log
-----
[2019-04-20]

As per issue #1, I'm currently exploring the idea of creating DPak (still open for name suggestions!) as a seamless front-end for [0install](https://0install.net). First step in this experiment is a CLI tool to convert a dub package from code.dlang.org into a 0install package (well, really more a matter of *wrapping* a dub package inside a 0install package). I don't have this CLI tool functional yet, but as I explained in more detail in issue #1, it's looking promising so far. The eventual idea is to have a caching vibe-d server use this tool to export (theoretically) all dub packages to 0install.

Down below, I'm starting some notes on my findings about the similarities and differences between 0install and dub.

Comparison: DUB vs 0install
-----------------------------------------------
- Like any packaging system I'm aware of, dub and 0install both rely on a text-based "package configuration" file each package must maintain.
- **Awareness:** **dub:** Mostly familiar to D users and is designed specifically for D, and D alone. **0install:** Mostly unfamiliar to D users and has no features specifically related to D, but *is* specifically designed to be language- and buildsystem-agnostic, which bodes well for projects which combine D with other languages.
- **Buildsystem:** **dub:** Provides its own buildsystem which specifically caters to D, but some users have found insufficient, and has questionable support for opting-out of the built-in buildsystem. **0install:** Purely a package manager only and provides no built-in buildsystem, but is specifically designed to be buildsystem-agnostic (and, by extension, language-agnostic).
- **Centralization:** **dub:** Primarily centralized (code.dlang.org), with some ability to host locally/privately. **0install:** Completely decentralized, uses arbitrary URLs to share/publish packages. No central authority (for better or worse).
- **Config File Format:** **dub:** Choice of json vs [sdlang](https://sdlang.org), **0install:** Uses xml (eew...!)
- 0install refers to its xml-based package-configuration file as a "feed".
- **Publishing:** **dub:** Manually register your package on code.lang.org. New releases will automatically be tracked (with small possible delay). **0install** actually uses its xml config file  (ie, your package's "feed") AS publishing - just place it on an HTTP server. Anyone can download/install/run/depend-on your package just by the URL of its XML "feed" (ie, package config file). New releases require re-generating the package config file (ie, xml feed) and combining it with the metadata from all prior versions (see next item).
- This I found rather interesting: **dub:** json/sdl config file is unique to each version of the package. It's typically another regular, normal file contained in the git repository. The only unified authority for discovering all versions of a given package are code.dlang.org and the package's git repo. In theory, this would mean that obtaining all version/metadata info for all versions of a package would require separate queries for each individual version. (In practice though, code.dlang.org automatically offers a consolidated view of all versions through its web API). **0install:** the xml config file already includes sufficient information about ALL available versions of the given package. As such, it is typically a generated file, not directly under source control. But, it means that all dependencies and metadata for ALL versions of a package are typically obtainable with one, single O(1) request, without the server needing to do anything (though this comes at the cost of more work involved in generating the config/feed in the first place).
- **Consequences:** **dub:** Obtaining all metadata (such as dependencies) for all versions of a package *would* require O(n) querying of every individual version of a package, except that code.dlang.org takes on the responsibility for consolidating information for all the versions, and offers the result through its API. But, nothing else is needed from the package's author. To the author, there is zero publishing overhead for each individual version. **0install:** Just one HTTP(S) request provides ALL metadata about ALL versions of a specific package. The downside is that this involves some publishing overhead: Publishing an update requires tooling on the author's side (which is provided by 0install) that generates a new config file (ie, the xml "feed") which combines the information from all previous versions together with info from the new version. Then the author publishes that result. But author can serve it as a static XML file over HTTPS, no extra tool is required to be running on any server.

Clearly there are many pros/cons between both dub and 0install. My current approach is to design DPak as a tool that leverages (and is compatible with) 0install behind-the-scenes, but abstracts away all the downsides, thus introducing benefits similar to dub's. So far, I'm convinced this best-of-both-worlds strategy is entirely feasible via a tool that leverages 0install behind-the-scenes.

Why 0install instead of...?
--------------------

If DPak utilizes another package manager behind-the-scenes, then it would need to meet the following criteria at a very minimum:

1. Cross-platform (including being linux distro agnostic).
2. Language-agnostic and buildsystem-agnostic.
3. Can easily be used as *just* a package manager without a built-in buildsystem getting in the way.
4. Easily supports selecting a specific version of any package.
5. Easily supports multiple versions of the same package installed side-by-side.
6. Fast.
7. Overall, needs to be suitable for the needs of all D users, not just a majority.

Here are the various package managers I'm aware of, along with how they measure up to DPak's requirements (to the best of my knowledge).

- apt/yum/pacman/etc...: Fails #1 (Linux distro-specific), #4 and #5
- homebrew/macports:  Fails #1, Mac-specific (not sure about #4/#5)
- chocolatey: Fails #1, Win-specific (not sure about #4/#5)
- pip/gems/npm/etc...: Fails #2 (language-specific)
- dub: Fails #2, #3 and #6, plus various other problems which have already been discussed elsewhere.
- gradle: I'll admit I'm not especially familiar with this one, but I'm concerned about #3, and also concerned whether it might be more "supports several languages" rather than being truly language-agnostic.
- nix: Comes tantalizingly close, but fails #4, plus the required Nix expression language is a convoluted mess (I've used it and still just can't wrap my head around it).
- guix: Not sure about #4. Disallows non-free software, and AFAICT doesn't appear to support alternate package repositories where such software could be hosted, thus fails #7.
- 0install: Passes #1-#5, #6 yet to be determined but I'm optimistic, #7 looks good so far. And the config format seems both easy enough and powerful enough for DPak to work with.
- Use a combination of multiple OS-specific managers: Doesn't scale as well as just sticking with one cross-platform manager.
- Use a combination of multiple language-specific managers: Scales even worse. Not a good enough substitute for #2.
