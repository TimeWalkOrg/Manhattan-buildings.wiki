# Overview
Manhattan had about 350 buildings on it in 1660.  By 2023 there were over 60,000 buildings.  
We need a low-cost way to generate accurate building models, which can then be edited and improved in UE5 (adding "aging", interiors, animations, etc.).
We need an edit-time (not real-time) building generator added to our UE5 project

Specs
* Installs new functionality into UE5 editor for this project
* Given a set of parameters {year, type, width, height, number of floors, random seed?} produce realistic 3D models of buildings
* Start with: {year=1660, type=residence, width=[5-7m](https://g.co/bard/share/b9913e173f05), depth=[15-20m](https://g.co/bard/share/b9913e173f05), 1-4 stories (3-12m high)}
* Buildings generated should be further editable in UE5 (i.e. adding aging, interiors, etc.)