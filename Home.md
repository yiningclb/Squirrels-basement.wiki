**# Welcome to the Squirrels-basement wiki! **

***

Our team has three members:
Sun Yi Ning
Melissa Wong Yuen Ying
Joan Mooi Jing Wen

***

** # Flappy Bird Game **

Welcome to the wiki for the Flappy Bird game project developed using Pygame. This project aims to recreate the classic Flappy Bird game with some custom features and enhancements.

## Overview
The Flappy Bird game developed with Pygame is a reimagining of the popular mobile game where players control a bird that must navigate through obstacles. This wiki provides detailed documentation on the project, including its background, usage instructions, examples, limitations, and more.

## Background
### Project Inspiration
Flappy Bird is a highly addictive game that gained fame for its simple yet challenging gameplay. This project replicates the core mechanics of Flappy Bird using the Pygame library, which is a set of Python modules designed for writing video games.

It's a game that many people have cherished since childhood, making it one of the most treasured memories from that time. So, we decided to create our own Flappy Bird game as a way to bring back those cherished memories!

###Pygame
Pygame is an open-source library that enables Python developers to create games and multimedia applications. It provides functionalities for handling graphics, sound, and user input.

## Installation Instructions
### Prerequisites
* Python ( version 3.12.5)
* Pygame ( install via avaconda)
### Steps to install
1. Clone the Respiratory
git clone <repository-url>
2. Navigate to the Project Directory
3. Install Dependencies: Install Pygame using avaconda:
4. Download and Place Assets: Ensure that all necessary assets (images, sounds, fonts) are placed in the correct directories as outlined in the file structure section.
5. Run the Game: Start the game by running:
python game.py

## Usage Instructions
### Controls
* Any Keys: To start the game
* Spacebar: To make the bird flap and rise
*ESC: Exits the game

### Gameplay
Objective: Navigate the bird through gaps between pipes to achieve the highest score.
Scoring: Each time the bird successfully passes through a pair of pipes, the score increases by one.
Game Over: The game ends if the bird collides with a pipe or falls off the screen. Press the Spacebar to restart after a game over.

##Examples


## Customization
* Background Music: You can change the background music by replacing Flappy Bird Theme Song.mp3 with your own audio file.
* Bird Animation: Update bird1.png and bird2.png with your own bird sprites to customize the bird's appearance.

## File Structure
*game.py: Main script for running the game.
*assets/: Contains game assets:
*images/: Bird sprites, pipe images, and background images.
*: Background music and sound effects.
*fonts/: Custom fonts used in the game.
*high_score.json: Stores the high score.
*README.md: Project documentation.

## Notes on Limitations
*Difficulty: The game difficulty is static. Implementing dynamic difficulty adjustments could enhance gameplay.
*Graphics and Sound: Limited to the provided assets. Adding more assets or customizing existing ones can improve the game's appearance and audio experience.
*Performance: The game is designed for standard desktops. Performance may vary on different hardware configurations.

## Troubleshooting
*Font Not Found Error: Ensure pixel_font.ttf is present in the fonts/ directory. If not, download it from [source] or use an alternative font.
*Image Not Found Error: Verify that all image paths are correct and that images are in the specified directories.
*Game Crashes: Check for missing dependencies or incorrect file paths. Ensure all required files are in place.

## Contribution

## Credits and Acknowledgements
*Pygame Community: For the tools and support.
*Font Providers: [Include sources for fonts used].
*Music and Sound Effects: [Include sources or acknowledgements for music and sound effects].

For more information, visit the Pygame documentation or join the [Pygame community](https://www.pygame.org/contribute.html).








