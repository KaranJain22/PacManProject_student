Report:

Pranav Khatri
- Created report.md file
- Renamed player to pacman using the following commands:

  grep -rIl "player" . | xargs sed -i '' 's/player/pacman/g'
  
  grep -rIl "Player" . | xargs sed -i '' 's/Player/Pacman/g'

  Used grep and sed commands. We have two commands because
  one of them is for lowercase "player" while the other command
  is for uppercase "Player".

Akhilesh Puranam

- Added the CI file
- Reformatted some files to match Black
- Issues with test_player.py and test_pacman.py, resolved so only one exists

Kamran Mair

Rahul Anantuni
