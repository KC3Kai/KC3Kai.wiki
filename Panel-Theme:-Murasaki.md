# KC3Kai theme Murasaki
Hello and welcome to the CSS guide of Murasaki KC3Kai theme.  
The theme itself is designed to be heavily responsive (changing according to the size of the screen), but there are few things that you can do with the theme to customize it further. Let's go through them one by one.

##### An example of a detached Murasaki window (examples will use smaller size to keep the guide legible)
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/7b4067e4-6335-4317-b2cf-57ededbd435c" />

## Basic panel settings
You can change the whole panel in several ways. The most basic thing is changing the background colour and image. If you dislike the purple colour and / or Fubuki image, you can simply use `#ddeeff` instead of `#def` in Settings => Panel => Background color and you will revert to the usual blue colour without background image

### Maximum width
You can limit the width of the content by using CSS  
`.width-wrapper {max-width: 800px;}` (replace 800 by your desired maximum width)  
You can also use an exact value, if you have a perfect preferred size of the panel and don't want to lose it however much you resize the window:  
`.width-wrapper {width: 800px;}` (replace 800 by your desired width)  
Remember that if you limit the width too much, some boxes may become too narrow and break. The theme has been tested down to 250px wide, but personally I don't recommend anything below ~320px.

##### Limiting the panel size to width / maximum-width of 800px
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/436838f2-fa4c-455a-b51a-343ae07d0ddc" />

### Spacing
You can add spacing around the panel (so it doesn't touch the edges of the window by using CSS  
`.width-wrapper {margin: 20px 20px 20px 20px;}` (replace values by your desired spacing, the order is `top right bottom left`)  
Again, this takes away from the width of the panel, so be careful if your window is tiny.  
If you combine spacing with maximum width above, you might prefer to use  
`.width-wrapper {margin: 20px auto 20px auto;}` (replace numeric values for the top and bottom spacing, leave `auto` in)  
which will make your panel centered.

##### Using a spacing of 20 pixels around the panel
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/ed9041eb-4d0b-43dd-8381-4dfe095e9742" />

### Minimum height
You might wish for your window to not jump when its content changes all the time. For that I recommend using the CSS of  
`.width-wrapper .wrapper {min-height: 800px;}` (replace 800 by your desired minimum height)  
If you wish for your panel to always cover the whole window, you can use:  
`.width-wrapper .wrapper {min-height: 100vh;}`  
Unlike the width, I don't recommend setting up a fixed height, since it's harder to style than the width and it can cause issues with content overflowing in several ways. If the panel content is taller than your window, it should show scrollbar in the default settings (using `min-height`).

##### Setting the panel to use the whole window height
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/9325e751-6343-47ba-b7d1-c63d5eaa04a5" />

### Combining the basic settings
You can combine all three approaches, if you make a mistake, you can always save your Custom CSS aside, reset it and start anew!  
If you want to play with this a bit more, I recommend reading up on CSS `calc()` function that lets you do more interesting layouts.

##### An example combining all approaches, width is limited to 800px, we use spacing of `20px auto 20px auto` and we use minimum height of `calc(100% - 40px)` - calculation to accomodate for spacing:
```
.width-wrapper {max-width: 800px; margin: 20px auto 20px auto;}
.width-wrapper .wrapper {min-height: calc(100% - 40px);}
```
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/f64a29de-9c23-4b8d-a84a-3178d0d14ff8" />

## Panel modules
The panel consists of several "modules" that cannot be separated within this guide. We will be working with them, so let's list them here, in the order that they are placed on the most narrow version of the theme:

- Admiral info - name, XP and other data (class `.module.admiral`)
- Activity panel - everything that is within the panel with tabs (class `.module.activity`)
- Controls panel - switching tabs and other controls (class `.module.controls`)
- Summary panel - shows the summary data about the fleet (class `.module.summary`)
- Fleet panel - shows the fleet ships or LBAS (class `.module.fleet`)
- Status panel - shows the status data about the fleet (class `.module.status`)
- Quest panel - shows the active quests (class `.module.quests`)

### Module spacing
All modules have a spacing of 5 pixels. You can increase or decrease it using the CSS of  
`.module {margin: 5px;}` (replace 5 by your desired value)  
Be aware that if the value is too low, the boxes will be basically touching, if not even overlapping; if it's too large, it will leave less space for the boxes' contents. In my opinion, value of 5 - 10 pixels is usually optimal, though if your panel is very big, you can use more.

##### Modules having a spacing of 15px
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/70d79ff8-2d1b-4909-8d0c-e3b932a2935c" />

