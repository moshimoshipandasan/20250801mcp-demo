# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file HTML web game called "大阪たこ焼きオセロ" (Osaka Takoyaki Othello) - a culturally-themed version of Othello/Reversi where game pieces are styled as takoyaki (octopus balls) with Osaka dialect phrases.

## Project Structure

- `index.html` - Self-contained game with embedded CSS and JavaScript
  - No external dependencies or build process required
  - Opens directly in any web browser
  - Contains complete game logic, styling, and animations

## Development Commands

Since this is a single HTML file with no build system:

- **To run**: Open `index.html` directly in a web browser
- **To test**: Open in browser and play the game manually
- **To deploy**: Copy `index.html` to any web server or open locally

## Architecture

The game is structured as a monolithic HTML file with three main sections:

1. **CSS Styling** (embedded in `<style>` tag):
   - Takoyaki piece designs with gradient backgrounds and shadows
   - Animation keyframes for piece dropping, flipping, and text popups
   - Responsive grid layout for 8x8 game board
   - Osaka-themed color scheme (red/orange gradients)

2. **HTML Structure**:
   - Game board rendered as CSS Grid
   - Score display for both players ("こんがり" and "ふわとろ")
   - Message area for turn indicators and game results
   - Reset button for new games

3. **JavaScript Game Logic**:
   - `board` - 8x8 array representing game state (0=empty, 1=player1, 2=player2)
   - `isValidMove()` - Validates moves according to Othello rules
   - `makeMove()` - Handles piece placement and flipping animations
   - `showOsakaWord()` - Displays random Osaka dialect phrases on big moves
   - Turn management and win condition checking

## Key Features to Maintain

- **Cultural Theme**: Osaka dialect messages and takoyaki visual design
- **Animations**: Smooth piece dropping and flipping animations
- **Game Rules**: Standard Othello rules with proper validation
- **Visual Feedback**: Hover effects, active player highlighting, and celebratory text

## Modification Guidelines

When modifying this game:
- Keep all code in the single HTML file to maintain portability
- Test animations in multiple browsers for compatibility
- Preserve the Osaka cultural theme in any UI changes
- Ensure game logic remains consistent with Othello rules