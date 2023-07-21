# MinecraftTitleGenerator Font Creation Journal
This is... a much different use of GitHub's "Wiki" feature. That's because: **its literally a journal, documenting my experiences working on this project.**

## What happens with an Empty Repository?
There is literally nothing to choose from when the plugin is modified to point to any GitHub repository without the necessary file/folder structure. Here are screenshots as proof:

### Choose a Font
![image](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/d3fc537d-0fbc-4eb4-9cf1-d11ec94f11b3)
### Choose a Texture
![image](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/90c15b18-cd5b-4e0c-8777-8b778a40e648)
### Choose an Overlay
![image](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/b0a060c3-7abc-4623-84a7-9d1f6081d64d)

## The `compile.js` Script is Broken
![image](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/9d596714-2fb9-47c7-b33d-3a502a05347b)
How in the freezing hot-dogs am I supposed to create a font WITHOUT that compiler script? Well, I don't think it would easy at all without it. I tried copying modified Java block/item models without the textures in place of the original models in `characters.json`, and failed, as you can see with the image up above. As for now, we'll have to wait until Mr. Howell responds to [the issue that I opened](https://github.com/ewanhowell5195/MinecraftTitleGenerator/issues/77) on the repository with the script in it.
### Not-so-good Update
I've been waiting for 5 hours straight. Maybe they're asleep because they live in a different part of the planet, and thus, with different timezones. Its currently 7:53PM for me, and my timezone is about -5:00 from UTC (in other words, subtract 5 hours from UTC time). And if my math is correct, its around 12:53AM in UTC time.

### `10 PRINT"ROADBLOCK ";: GOTO 10`
I went on the Discord server and contacted Ewan about the problem, tried what they suggested only to be met with roadblock after roadblock. Here's one of them: [Video](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/36adbeec-1f5b-4fe6-873a-be1f0886606c)

### The wall of text that broke the ceiling
I sent the video linked above to Ewan, and they rightfully pointed out the mistake that I made in which I installed it to my user folder and not the `scripts` folder. Then I did just that and ran the compiler script, and after it said `Compressing images...`, I received a wall of text that could fit multiple 1366x768 monitors and then some. [Video 2](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/91bba075-f649-43fb-80b7-6373da568f0e)

## Can't Even Use a Local Drive
I thought to myself "Maybe modifying the plugin point to a local drive would help speed up testing?". So I did, and the results were... strange. Not only would the "generate text" button not work, it also broke the close button (as in "it doesn't work anymore").

## The Broken Text File
I had a text file named `lorem_ipsum.txt` in the `overlays` folder that was basically a "dummy file". It contained **nothing**. And yet, something as simple as an empty text document errored out the `compile.js` in a new and unexpected way.
![image](https://github.com/MCAlexisYT/MinecraftTitleGenerator/assets/78766083/57ca7e43-2286-4e83-93d1-147617ca5028)
The reason I had that file in the first place is that I wanted the `overlays` folder to exist, and empty folder can't exist on a GitHub repository for some reasons, and Ewan rightfully pointed out that the `overlays` folder isn't necessary.

As for now, this is the end of this journal.