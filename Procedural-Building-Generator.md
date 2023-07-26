## Overview
Manhattan had about 350 buildings on it in 1660.  By 2023 there were over 60,000 buildings.  
We need a low-cost way to generate accurate building models, which can then be edited and improved in UE5 (adding "aging", interiors, animations, etc.).
We need an edit-time (not real-time) building generator added to our UE5 project

Specs
* Installs new functionality into UE5 editor for this project
* Given a set of parameters {year, type, width, height, number of floors, random seed?} produce realistic 3D models of buildings
* Start with: {year=1660, type=residence, width=[5-7m](https://g.co/bard/share/b9913e173f05), depth=[15-20m](https://g.co/bard/share/b9913e173f05), 1-4 stories (3-12m high)}
* Buildings generated should be further editable in UE5 (i.e. adding aging, interiors, etc.)

### Questions from team:
* Who is going to use the generator? **A: Me! and team members who use UE5 now to make buildings manually.**
* How much of control do we need? **A: See above for parameters.  Build a list and press "Create Building".**
* Are we going for Low, Mid or High poly models?  **A: tbd **
* How is the "overtime damage and decay" done in UE?  **A: tbd **
* Is the inside of the building also needed to be generated?   **A: tbd **
* What is the preferred final file format?   **A: tbd **
* Would we do git for this project as well?  **A: tbd **