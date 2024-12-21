[Peer_review_for_team_A15.pdf](uploads/7102606400abba6e5b1977aadc5d6fc8/Peer_review_for_team_A15.pdf)

The main points we took from the peer review and fixed are:

## Creation of installation tutorial
- We provided some step-by-step instructions in a markdown file.
- Created a setup script that automatically installs necessary dependencies.
- We decided against a docker setup and went with npm and pm2. 
- see [Installation tutorial](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/blob/master/INSTALLATION.md?ref_type=heads)

## Restructuring of repository
- We deleted any empty folders with just .gitkeep in them as they don't have a specific purpose. 
- We rearranged the backend for user account management to simplify the folder structure.
- We reorganized frontend assets.

## Bug fixes in production code
- For example, we made the terms of use page accessible from the signup page.