# tecladooo



\## Project Name - tecladooo:



is a diy-ish project to create our very own mechanical keyboard. Custom keyboard layout + custom PCB + custom firmware. Largely based on different projects we saw on youtube. We used several open source projects and tools to achieve this many of them that we'd like to highlight that help hobbyists like us to create our very own designs: KiCad, Ergogen, ZMK firmware, ScottoKeebs libraries, many more.





\## Getting Started:



1\. Clone the repo

2\. Open the project in KiCad -- version 10.0.8



\## Dependencies:



Symbol + Footprint libraries owned by @joe-scotto.

Kicad PATH should be setup to include these. You will need to add them to your local copy of this repo by doing:



git clone --filter=blob:none --no-checkout --depth 1 https://github.com/joe-scotto/scottokeebs.git

cd scottokeebs

git sparse-checkout set Extras/ScottoKicad

git checkout



\## How to setup Kicad version used (KiCad EDA 10.0.8) PATHS correctly:



1. Preferences -> Configure Paths -> choose FOLDER ScottoKeebs/Extras/ScottoKicad
2. Preferences -> Manage Symbol libraries -> choose FILE ScottoKeebs/Extras/ScottoKicad/symbols/.symb
3. Preferences -> Manage Footprints libraries -> choose FILE ScottoKeebs/Extras/ScottoKicad/symbols/.symb

