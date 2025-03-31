# Project Pipeline Documentation

## Roles

### Developers  
- **Lead Developer**: Boi  
- **Scrummaster**: Sil  
- **Product Owner**: Sil  
- **Notulist Back-Up**: Sil  
- **Product Owner Back-Up voor the Back-up**: Teo  
  
### Artists  
- **Notulist**: Sienne/ back up:Noa  
- **notulist Back-up voor the back up voor the Back-up: Allisa
- **notulist Back-up voor the back up voor the Back-up voor the Back-up : Clyde
- **notulist Back-up voor the back up voor the Back-up voor the Back-up voor the Back-up : Zharir
- **Scrum Master Back-Up**: Clyde  
- **Sound**: Zhahir  
- **Art lead**: Allisa
- **Art lead Back-Up**: Noa
- **Concept art**: Noa/Sienne  
- **Concept art Back-Up**: Alle artists  

---

## Folder Structure
```
Assets
├── Scripts
│ ├── Feature
│ └── Feature 2
├── Scenes
│ └── Final Game
├── Prefabs
├── Meshes (Imported models from Blender)
├── Textures (Abeldo maps, normal maps, etc.)
├── 2D
└── Materials
```

---

## Workflow

### Artists
1. Sketching  
2. Blockout  
3. Push blockout to Unity  
4. Work on model  
5. UV Unwrapping  
6. Create textures  
7. Lead checks the work  
8. Implement in their own Unity scene  
9. Push to the artist branch  
10. Communicate with the developer for implementation  

### Developers
1. Create feature  
2. Test feature
3. Lead reviews it in a pull request  
4. Merge to the `develop` branch  

**Note**: When exporting a mesh from Blender, ensure the pivot point is centered or at the bottom of the model.

---

## General Rules

- **Breaks**:  
  - Mandatory break from 12:00 to 13:00.  
  - Optional: Take 2x 15-minute breaks at any time, but ensure a 30-minute break is taken from 12:00 to 12:30.  

---

## Technical Agreements

- Unity game view is set to **1920x1080**.  
- Everyone works in their own Unity scene for each feature or fix.  
- Features or fixes must be implemented in the development environment (branch/scene) before merging.  
- Unity canvas scalers are set to **Scale With Screen Size** with a reference resolution of **1920x1080**.  
- Artists implement their own work in Unity and GitHub.  
- All folder and file names must be in **English** with no whitespaces. Use capital letters or underscores (`_`).  
- Keep file names clean and descriptive. Example: `CreatureModel_Teeth` (Good) vs. `first_tryout_01_finished.png.png` (Bad).  

---

## Workflow Details

- Artists should implement assets (e.g., slider bars) into their own Unity scenes, ensuring materials, textures, and other assets are organized and ready for use.  
- Art assets (e.g., PNGs, backgrounds) should be converted into sprites in Unity.  
- Daily **Stand-up** at 9:15 and **Stand-down** at 15:40 to discuss progress and tasks.  
- **Sprint Review** every Friday at 10:00 AM (online or at school). Work for 3-4 hours or until all points are discussed and resolved.  
- At the end of the sprint review, create a build of the current game for review.  
- New tasks not in Trello should be added to the **EXTRA** section and discussed after the sprint review.  

---

## Git & Branching

- Developers must create new branches for each feature.  
- Artists work in the same branch but should create separate Unity scenes named after themselves.  
- **Pull Requests** must be reviewed by the Lead Developer before merging into the `Master` branch.
- **Pull Requests** must be reviewed by another person before merging into the `Development` branch.

---

## Trello Guidelines

Link to [`AgilePlanning`](https://github.com/Masenkyo/Examen/wiki/Agile-Planning "Agile Planning")

Trello must contain the following sections:  
- **Product Backlog**: All tasks.  
- **Sprint Backlog**: Tasks for the current sprint.  
- **Sprint 1/2/3/4**:  
  - To Do  
  - Doing  
  - Review (must be checked by Scrum Master and Lead Developer if it involves code)  
  - Done  
  - Extra (for tasks to discuss later)  

---

## Tools & Software Standards

### Version Control
- **Git**: For collaboration and asset management. Follow Git conventions.  

### Art & Modeling
- **Blender**: For 3D modeling.  
- **Substance Painter**: For texturing.  

### Engine & Implementation
- **Unity**: Game development engine. `6000.0.37f1` 2D game

### Project Management & Communication
- **Trello**: For task management and planning.  
- **Miro**: For mood boards and brainstorming.  
- **WhatsApp / Microsoft Teams**: For quick communication.  

---

## Communication Guidelines

- Communicate progress verbally or via message.  
- Notify the developer responsible for implementing your art when pushing to GitHub.  
- Keep in mind the submission criteria for both developers and artists.  

---

## Useful Links
- [Burrow Pipeline](https://github.com/LeonBoussen/Burrow/wiki/Pipeline)  
- [Derailed Deliveries Pipeline](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Pipeline)  