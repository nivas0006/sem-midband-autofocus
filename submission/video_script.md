# Video script (about 2 minutes at a steady pace)

Suggested screen for each part is in brackets. Numbers match README.md.

**[Title slide: project title, name, challenge 3.25]**
I'm Nivas. Challenge 3.25, SEM-FASTGym: bring a scanning electron microscope to best focus and
stigmation in as few images as possible.

**[figures/physics.png, and the band table from the README]**
I started with a question: what does the expert's setting actually maximise? In 38 of the 40
volumes it is exactly the setting with the most mid-frequency power in the image spectrum. A
high-over-low frequency ratio gets only 18 of 40.
Astigmatism also leaves a mark: against a defocused probe image, the spectrum shows a
cos-two-theta pattern across direction. Its sign flips with the sign of the stigmator error.

**[README section "A fair RL baseline, and a controller without RL", the two numbered steps]**
My controller takes these spectra as input. It takes two probe images, at focus plus and minus
two steps. Three small trained classifiers estimate the error on each axis, and it jumps there. Then it
climbs mid-frequency power one step at a time until no neighbour is higher.

**[figures/budget.png]**
The shipped agent was trained on all 40 volumes, so I retrained PPO on each fold, with three
seeds. On volumes neither model was trained on, from all 25,346
recorded start points, mine stops on the expert's exact setting 76.9% of the time and PPO 76.1%.
The data cannot tell them apart, and cannot rule out ten points either way. Mine needs 15.8
images per run against 23.0, 31% fewer. Within 20 images it is 69% against 46%.

**[figures/per_volume.png]**
It also fails in a clear way. On about a quarter of the volumes, mid-frequency power has local
maxima, or the label is not quite its maximum, and my controller stops in the wrong place.

**[README "Limitations"]**
The limits: with a whole acquisition date held out, the classifiers lose some accuracy, about
two and a half points on the thirty volumes where the comparison is like for like; the split is
over volumes, not specimens; and a jump costs one image in the simulator, which a real
column would not give for free.

**[Repository page]**
The code and every run are in the repository. Thank you.
