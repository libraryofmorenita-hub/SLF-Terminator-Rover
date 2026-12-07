# ARNOLD: the Spotted Lanternfly Terminator

ARNOLD is an autonomous rover built at Loyola University Maryland to trap and kill the spotted lanternfly (*Lycorma delicatula*), an invasive insect spreading across the eastern United States. Amelia Arabe wrote the design proposal in September 2024, and a four-person junior design team built the rover.

- **Program:** MRAF Junior Design, Loyola University Maryland Department of Engineering
- **Sponsor:** Dr. Yanko Kranov
- **Team:** Amelia Arabe, Meliah Van-Otoo, Leeona Villalobos, Jeff Blevins
- **Demonstration video:** [SLF Terminator: Combating the Spotted Lanternfly Invasion](https://youtube.com/shorts/kQ76MgFkr2k)

## Why

The spotted lanternfly feeds on grapevines, fruit trees, nursery plants and hardwoods, and its honeydew grows a sooty mold that blocks sunlight. Penn State economists estimated in 2020 that if it spread to every Pennsylvania county it would cost the state $324.9 million a year and 2,810 jobs. Loyola's Evergreen campus is a Level II accredited arboretum with more than 2,200 trees, and lanternflies were multiplying around its buildings.

## What ARNOLD does

- **Autonomous movement** along a line-tracking path, with four motion sensors, one on each side.
- **Remote control** through a front camera and a game controller.
- **Scheduled spraying:** a servo turns a custom 3D-printed probe that presses the insecticide sprayer's button during the rover's final autonomous lap of the day.
- **A bug trap:** a laser-cut plexiglass box with 3D-printed vents that let insects in but not out. A live milkweed plant sits inside in a 3D-printed holder as both bait and weapon: lanternflies are drawn to it and die after feeding on it. The team also tested peppermint oil in the vents as a possible lure.

Penn State greenhouse trials since then found common milkweed killed about 90% of adult lanternflies within 24 hours. The toxin is still unidentified, and field trials are under way.

In the final demonstration ARNOLD drove its autonomous laps and fired the sprayer on schedule.

## Power budget

| Part | Power |
| --- | --- |
| Raspberry Pi 4 | 5 W |
| Sprayer | 5 W |
| Two DC motors | 3 W |
| Camera | 2 W |
| Sensors | 0.5 W |
| **Total** | **15.5 W** |

At 12 V the rover draws 1.29 A, so four hours of running needs a 12 V battery of at least 5.16 Ah.

## What had to change

- The vent ducts were too long for the 3D printer's bed, so the team printed each at half length, set two side by side in the trap's front opening and glued them in place.
- The sprayer probe went through several shapes before one held the servo sprocket firmly enough to fire every time.

## Proposed next steps (not built)

From the proposal's future development ideas: mapping the areas where lanternflies gather so the rover returns to them, and a trap with its own camera and sensors to identify and count every insect, kill only the invasive species, and record insect populations, endangered species included.

## Files

- `files/SLF_Terminator_Design_Proposal.pdf`: the MRAF design proposal, September 20, 2024
- `files/SLF_Terminator_Poster.pdf`: the final poster
- `index.html`: the project page

## Sources

- [Scientists examine potential economic impact of spotted lanternfly in Pennsylvania (Penn State, January 15, 2020)](https://www.psu.edu/news/research/story/scientists-examine-potential-economic-impact-spotted-lanternfly-pa)
- [Loyola's arboretum recertification (Loyola University Maryland, April 22, 2025)](https://www.loyola.edu/news/2025/0422-loyola-arboretum-recertification.html)
- [Milkweed as an Eco-friendly Tactic for Spotted Lanternfly Control, SARE LNE25-494R (Penn State, 2025)](https://projects.sare.org/project-reports/lne25-494r)
- [Is milkweed the nemesis needed for spotted lanternflies? (Penn State, Great Lakes Now, September 2026)](https://www.greatlakesnow.org/2026/09/29/is-milkweed-nemesis-needed-spotted-lanternflies/)
